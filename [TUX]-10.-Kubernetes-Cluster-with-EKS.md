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
aws configure
```
![image](https://github.com/user-attachments/assets/1737d3a0-cdfa-4035-9eb1-3f2564bff21c)


## 테라폼 구성
1. VPC 생성
```
sudo apt  install awscli
vpc.tf
```
```
provider "aws" {
  region = "ap-northeast-2"
}

# VPC 생성
resource "aws_vpc" "terraform_vpc" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "eks-vpc"
  }
}

# 서브넷 생성
resource "aws_subnet" "subnet_ec2_node1" {
  vpc_id = aws_vpc.terraform_vpc.id
  availability_zone = "ap-northeast-2a"
  cidr_block = "10.0.0.0/24"
  tags = {
    Name = "subnet-ec2-node1"
  }
}

resource "aws_subnet" "subnet_ec2_node2" {
  vpc_id = aws_vpc.terraform_vpc.id
  availability_zone = "ap-northeast-2b"
  cidr_block = "10.0.16.0/24"
  tags = {
    Name = "subnet-ec2-node2"
  }
}

resource "aws_subnet" "subnet_ec2_node3" {
  vpc_id = aws_vpc.terraform_vpc.id
  availability_zone = "ap-northeast-2c"
  cidr_block = "10.0.32.0/24"
  tags = {
    Name = "subnet-ec2-node3"
  }
}

# 인터넷 게이트웨이 생성
resource "aws_internet_gateway" "terraform_igw" {
  vpc_id = aws_vpc.terraform_vpc.id
  tags = {
    Name = "eks-igw"
  }
}

# 탄력적 IP 주소 생성
resource "aws_eip" "terraform_eip01" {
  domain = "vpc"
  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_eip" "terraform_eip02" {
  domain = "vpc"
  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_eip" "terraform_eip03" {
  domain = "vpc"
  lifecycle {
    create_before_destroy = true
  }
}

# NAT 게이트웨이 생성
resource "aws_nat_gateway" "terraform_ngw01" {
  allocation_id = aws_eip.terraform_eip01.id
  subnet_id = aws_subnet.subnet_ec2_node1.id
  tags = {
    Name = "eks-ngw01"
  }
}

resource "aws_nat_gateway" "terraform_ngw02" {
  allocation_id = aws_eip.terraform_eip02.id
  subnet_id = aws_subnet.subnet_ec2_node2.id
  tags = {
    Name = "eks-ngw02"
  }
}

resource "aws_nat_gateway" "terraform_ngw03" {
  allocation_id = aws_eip.terraform_eip03.id
  subnet_id = aws_subnet.subnet_ec2_node3.id
  tags = {
    Name = "eks-ngw03"
  }
}

# 퍼블릭 서브넷용 라우팅 테이블 생성
resource "aws_route_table" "terraform_rt_public" {
  vpc_id = aws_vpc.terraform_vpc.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.terraform_igw.id
  }
  tags = {
    Name = "eks-rt-public"
  }
}

# 퍼블릭 서브넷을 라우팅 테이블에 등록
resource "aws_route_table_association" "terraform_aws_route_table_association_public01" {
  subnet_id = aws_subnet.subnet_ec2_node1.id
  route_table_id = aws_route_table.terraform_rt_public.id
}

resource "aws_route_table_association" "terraform_aws_route_table_association_public02" {
  subnet_id = aws_subnet.subnet_ec2_node2.id
  route_table_id = aws_route_table.terraform_rt_public.id
}

resource "aws_route_table_association" "terraform_aws_route_table_association_public03" {
  subnet_id = aws_subnet.subnet_ec2_node3.id
  route_table_id = aws_route_table.terraform_rt_public.id
}

# 보안 그룹 설정 - node
resource "aws_security_group" "terraform_sg_bastion" {
  name = "eks-sg-node"
  vpc_id = aws_vpc.terraform_vpc.id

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

# 보안 그룹 설정 - 로드 밸런서
resource "aws_security_group" "terraform_sg_elb" {
  name = "eks-elb"
  vpc_id = aws_vpc.terraform_vpc.id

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

# 키 알고리즘 생성
resource "tls_private_key" "mini_key_algorithm_bastion" {
  algorithm = "RSA"
  rsa_bits = 4096
}

# 공개키 생성
resource "aws_key_pair" "mini_bastion_public_key" {
  key_name   = "eks-node-public-key"
  public_key = tls_private_key.mini_key_algorithm_bastion.public_key_openssh
}

# 개인키 생성(bastion, tf 파일 있는 곳에 pem파일 생성)
resource "local_file" "mini_bastion_private_key" {
  filename = "eks-node-public-key.pem"
  content  = tls_private_key.mini_key_algorithm_bastion.private_key_pem
}

# 인스턴스 생성
resource "aws_instance" "mini_bastion1" {
  ami                         = "ami-0c2acfcb2ac4d02a0"
  instance_type               = "t2.medium"
  key_name                    = aws_key_pair.mini_bastion_public_key.key_name
  subnet_id                   = aws_subnet.subnet_ec2_node1.id
  vpc_security_group_ids      = [aws_security_group.terraform_sg_bastion.id]
  associate_public_ip_address = true

  tags = {
    Name = "eks-node1"
  }

  user_data = <<EOF
#!/bin/bash
# Redirect output and errors to /var/log/user-data.log
exec > /var/log/user-data.log 2>&1
set -x

# Update system and install httpd
yum update -y
yum install -y httpd

# Start and enable httpd service
systemctl start httpd
systemctl enable httpd

# Create index.html with desired content
cat <<EOT > /var/www/html/index.html
<html>
<head>
</head>
<body>
    Hello bastion1
</body>
</html>
EOT
EOF
}

resource "aws_instance" "mini_bastion2" {
  ami                         = "ami-0c2acfcb2ac4d02a0"
  instance_type               = "t2.medium"
  key_name                    = aws_key_pair.mini_bastion_public_key.key_name
  subnet_id                   = aws_subnet.subnet_ec2_node1.id
  vpc_security_group_ids      = [aws_security_group.terraform_sg_bastion.id]
  associate_public_ip_address = true

  tags = {
    Name = "eks-node2"
  }

  user_data = <<EOF
#!/bin/bash
# Redirect output and errors to /var/log/user-data.log
exec > /var/log/user-data.log 2>&1
set -x

# Update system and install httpd
yum update -y
yum install -y httpd

# Start and enable httpd service
systemctl start httpd
systemctl enable httpd

# Create index.html with desired content
cat <<EOT > /var/www/html/index.html
<html>
<head>
</head>
<body>
    Hello bastion2
</body>
</html>
EOT
EOF
}

resource "aws_instance" "mini_bastion3" {
  ami                         = "ami-0c2acfcb2ac4d02a0"
  instance_type               = "t2.medium"
  key_name                    = aws_key_pair.mini_bastion_public_key.key_name
  subnet_id                   = aws_subnet.subnet_ec2_node3.id
  vpc_security_group_ids      = [aws_security_group.terraform_sg_bastion.id]
  associate_public_ip_address = true

  tags = {
    Name = "eks-node3"
  }

  user_data = <<EOF
#!/bin/bash
# Redirect output and errors to /var/log/user-data.log
exec > /var/log/user-data.log 2>&1
set -x

# Update system and install httpd
yum update -y
yum install -y httpd

# Start and enable httpd service
systemctl start httpd
systemctl enable httpd

# Create index.html with desired content
cat <<EOT > /var/www/html/index.html
<html>
<head>
</head>
<body>
    Hello bastion3
</body>
</html>
EOT
EOF
}

```

```
terraform init
terraform plan
terraform apply
```

![image](https://github.com/user-attachments/assets/2e4b4fca-c1a6-4ad7-86bf-4fd64cda6d2f)
- 가용영역 b는 현재 사용할 수 없는 상태

![image](https://github.com/user-attachments/assets/b886fa52-dabd-4f06-adc0-ab9e0bcc9dde)
- EC2에 접속할 수 있는 키가 현재 테라폼 디렉토리에 생성됨

![image](https://github.com/user-attachments/assets/9c129499-6732-494a-9412-f83e33533dad)
![image](https://github.com/user-attachments/assets/877965c9-d1a0-45d5-b493-16d950025475)

```
chmod 0400 eks-node-public-key.pem
ssh -i "eks-node-public-key.pem" ec2-user@43.203.244.29
```
![image](https://github.com/user-attachments/assets/737afea8-c91d-45e1-aa9d-8df3a7759ec4)
- 이제 각 EC2에 접속해서 쿠버네티스 클러스터 생성