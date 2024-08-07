## IAM 
- 사용자 생성
- CSV 파일 다운로드(엑세스ID/엑세스키)

![image](https://github.com/user-attachments/assets/4168f87f-fe77-466b-93fc-89cffa5ec8f6)
- 사용자 그룹 생성(관리자 권한 부여)

![image](https://github.com/user-attachments/assets/ad05f240-6006-47f9-98c3-3f3aaabe86dc)
![image](https://github.com/user-attachments/assets/c7ccd509-54cd-4978-8ab3-2df861cf5512)

![image](https://github.com/user-attachments/assets/379de0f9-ced2-4475-b64b-08ca8eab5eae)
- 계정 설정 -> 편집 -> 사용자지정 -> 기본값 -> 변경사항 저장

- 사용자로 로그인

![image](https://github.com/user-attachments/assets/dce764cd-1fcb-4e0a-9eaf-a21e31acf8f4)
- 엑세스키 만들기 클릭

![image](https://github.com/user-attachments/assets/651e0704-1707-4c70-bff3-76fe47f3893a)
![image](https://github.com/user-attachments/assets/95e31041-34ba-4742-befe-6652c07b3bef)
- .csv 파일 다운로드 
```
scp eks-manager_accessKeys.csv  user@192.168.56.41:/home/user/terraform/
vim eks-manager_accessKeys.csv
```
```
Access key ID,Secret access key
AKIAYVAKEC6D2IEIDMFY,jz4XIO5aBNr1aCvr1MP/Yr5W/oLdvBpLgbFsQloz
```
```
export AWS_ACCESS_KEY=AKIAYVAKEC6D2IEIDMFY
export AWS_SECRET_ACCESS_KEY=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
```
## 테라폼 구성
1. VPC 생성
```
vpc.tf
```
```
provider "aws" {
  region = "ap-northeast-2"
}

# VPC 생성
resource "aws_vpc" "terraform-vpc" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "mini-vpc"
  }
}

# 서브넷 생성
resource "aws_subnet" "subnet-ec2-node1" {
  vpc_id = aws_vpc.terraform-vpc.id

  availability_zone = "ap-northeast-2a"
  cidr_block = "10.0.0.0/20"

  tags = {
    Name = "subnet-ec2-node1"
  }
}

resource "aws_subnet" "subnet-ec2-node2" {
  vpc_id = aws_vpc.terraform-vpc.id

  availability_zone = "ap-northeast-2b"
  cidr_block = "10.0.0.0/20"

  tags = {
    Name = "subnet-ec2-node2"
  }
}
resource "aws_subnet" "subnet-ec2-node3" {
  vpc_id = aws_vpc.terraform-vpc.id

  availability_zone = "ap-northeast-2c"
  cidr_block = "10.0.0.0/20"

  tags = {
    Name = "subnet-ec2-node3"
  }
}

# 인터넷 게이트웨이 생성
resource "aws_internet_gateway" "terraform-igw" {
  vpc_id = aws_vpc.terraform-vpc.id
 
  tags = {
    Name = "eks-igw"
  }
}

# 탄력적 IP 주소 생성
# 기존의 탄력적 IP를 지우고 새롭게 생성
resource "aws_eip" "terraform-eip01" {
  domain = "vpc"
  lifecycle {
    create_before_destroy = true
  }

}

resource "aws_eip" "terraform-eip02" {
  domain = "vpc"
  lifecycle {
  create_before_destroy = true
  }
}

resource "aws_eip" "terraform-eip03" {
  domain = "vpc"
  lifecycle {
  create_before_destroy = true
  }
}

# NAT 게이트웨이 생성(퍼블릭 서브넷 용 - 탄력적 ip 부여)
resource "aws_nat_gateway" "terraform-ngw01" {
  allocation_id = aws_eip.terraform-eip01.id
  
  subnet_id = aws_subnet.subnet-ec2-node1.id

  tags = {
    Name = "eks-ngw01"
  }
}

resource "aws_nat_gateway" "terraform-ngw02" {
  allocation_id = aws_eip.terraform-eip02.id
  
  subnet_id = aws_subnet.subnet-ec2-node2.id

  tags = {
    Name = "eks-ngw02"
  }
}

resource "aws_nat_gateway" "terraform-ngw03" {
  allocation_id = aws_eip.terraform-eip02.id
  
  subnet_id = aws_subnet.subnet-ec2-node2.id

  tags = {
    Name = "eks-ngw03"
  }
}

# 퍼블릭 서브넷용  라우팅 테이블 생성(인터넷 게이트웨이와 연결)
resource "aws_route_table" "terraform-rt-public" {
  vpc_id = aws_vpc.terraform-vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    
    gateway_id = aws_internet_gateway.terraform-igw.id
  }
  
  tags = {
    Name = "eks-rt-public"
  }
}


# 퍼블릭 서브넷을 라우팅 테이블에 등록(인터넷게이트웨이와 퍼블릭 서브넷 연결)
resource "aws_route_table_association" "terraform-aws-route-table-association-public01" {
  subnet_id = aws_subnet.subnet-ec2-node1.id
  route_table_id = aws_route_table.terraform-rt-public.id
}

resource "aws_route_table_association" "terraform-aws-route-table-association-public02" {
  subnet_id = aws_subnet.subnet-ec2-node2.id
  route_table_id = aws_route_table.terraform-rt-public.id
}

resource "aws_route_table_association" "terraform-aws-route-table-association-public03" {
  subnet_id = aws_subnet.subnet-ec2-node3.id
  route_table_id = aws_route_table.terraform-rt-public.id
}

# 보안 그룹 설정 - node 
resource "aws_security_group" "terraform-sg-bastion" {
  name = "eks-sg-node"
  vpc_id = aws_vpc.terraform-vpc.id

  ingress {
    from_port = 22
    to_port = 22                // from, to가 같으면 포트 개방을 의미
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  // blocks는 배열이기 때문에 [] 추가
    ipv6_cidr_blocks = ["::/0"]
  }
  ingress {
    from_port = 80
    to_port = 80
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }
  ingress {
    from_port = 443
    to_port = 443
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }
  egress {
    from_port = 0     // 모든 포트 개방
    to_port = 0
    protocol = "-1"
    cidr_blocks = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }
}

# 보안 그룹 설정 - 로드 밸런서
resource "aws_security_group" "terraform-sg-elb" {
  name = "eks-elb"
  vpc_id = aws_vpc.terraform-vpc.id

  ingress {
    from_port = 22
    to_port = 22
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }
  ingress {
    from_port = 80
    to_port = 80
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }
  ingress {
    from_port = 443
    to_port = 443
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }
  egress {
    from_port = 0
    to_port = 0
    protocol = "-1"
    cidr_blocks = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }
}
```



```
terraform init
terraform plan
terraform apply
```