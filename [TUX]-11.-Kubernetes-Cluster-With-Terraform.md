기존 컨트롤 플레인에는 이미 쿠버네티스 클러스터가 존재하기 때문에 새로운 컨트롤 플레인을 생성해야한다.
ssh 접속은 10절에 써놓은 엑세스키 생성부분을 참고해서 진행하자
```
# 테라폼 설치
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
```
![image](https://github.com/user-attachments/assets/9b79d5fd-fa04-448e-be50-5d8abebab4c5)

```
vim main.tf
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
  availability_zone = "ap-northeast-2d"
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
  name   = "eks-sg-node"
  vpc_id = aws_vpc.terraform_vpc.id

  ingress {
    from_port   = 0
    to_port     = 65535
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }

  ingress {
    from_port   = -1
    to_port     = -1
    protocol    = "icmp"
    cidr_blocks = ["10.0.0.0/16"]
  }

  # SSH 트래픽 허용
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  # HTTP 트래픽 허용
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # HTTPS 트래픽 허용
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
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
  ami                         = "ami-056a29f2eddc40520" 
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

# Update syst성em and install httpd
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
  ami                         = "ami-056a29f2eddc40520"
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
  ami                         = "ami-056a29f2eddc40520"
  instance_type               = "t2.medium"
  key_name                    = aws_key_pair.mini_bastion_public_key.key_name
  subnet_id                   = aws_subnet.subnet_ec2_node1.id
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

# EBS 볼륨 생성
resource "aws_ebs_volume" "mini_bastion1_vol1" {
  availability_zone = aws_instance.mini_bastion1.availability_zone
  size              = 30
  tags = {
    Name = "mini_bastion1_vol1"
  }
}

resource "aws_ebs_volume" "mini_bastion1_vol2" {
  availability_zone = aws_instance.mini_bastion1.availability_zone
  size              = 30
  tags = {
    Name = "mini_bastion1_vol2"
  }
}

resource "aws_ebs_volume" "mini_bastion2_vol1" {
  availability_zone = aws_instance.mini_bastion2.availability_zone
  size              = 30
  tags = {
    Name = "mini_bastion2_vol1"
  }
}

resource "aws_ebs_volume" "mini_bastion2_vol2" {
  availability_zone = aws_instance.mini_bastion2.availability_zone
  size              = 30
  tags = {
    Name = "mini_bastion2_vol2"
  }
}

resource "aws_ebs_volume" "mini_bastion3_vol1" {
  availability_zone = aws_instance.mini_bastion3.availability_zone
  size              = 30
  tags = {
    Name = "mini_bastion3_vol1"
  }
}

resource "aws_ebs_volume" "mini_bastion3_vol2" {
  availability_zone = aws_instance.mini_bastion3.availability_zone
  size              = 30
  tags = {
    Name = "mini_bastion3_vol2"
  }
}

# 볼륨을 인스턴스에 연결
resource "aws_volume_attachment" "mini_bastion1_vol1_attachment" {
  device_name = "/dev/xvdh"
  volume_id   = aws_ebs_volume.mini_bastion1_vol1.id
  instance_id = aws_instance.mini_bastion1.id
}

resource "aws_volume_attachment" "mini_bastion1_vol2_attachment" {
  device_name = "/dev/xvdi"
  volume_id   = aws_ebs_volume.mini_bastion1_vol2.id
  instance_id = aws_instance.mini_bastion1.id
}

resource "aws_volume_attachment" "mini_bastion2_vol1_attachment" {
  device_name = "/dev/xvdh"
  volume_id   = aws_ebs_volume.mini_bastion2_vol1.id
  instance_id = aws_instance.mini_bastion2.id
}

resource "aws_volume_attachment" "mini_bastion2_vol2_attachment" {
  device_name = "/dev/xvdi"
  volume_id   = aws_ebs_volume.mini_bastion2_vol2.id
  instance_id = aws_instance.mini_bastion2.id
}

resource "aws_volume_attachment" "mini_bastion3_vol1_attachment" {
  device_name = "/dev/xvdh"
  volume_id   = aws_ebs_volume.mini_bastion3_vol1.id
  instance_id = aws_instance.mini_bastion3.id
}

resource "aws_volume_attachment" "mini_bastion3_vol2_attachment" {
  device_name = "/dev/xvdi"
  volume_id   = aws_ebs_volume.mini_bastion3_vol2.id
  instance_id = aws_instance.mini_bastion3.id
}


```

```
terraform init
terraform plan
terraform apply
```
![image](https://github.com/user-attachments/assets/ea7c7c44-0cf6-4373-85e7-bcd1e5148b2b)
- 개인키 생성 확인

![image](https://github.com/user-attachments/assets/d6892d3c-8438-40a6-9378-56840d152a32)

```
chmod 400 "eks-node-public-key.pem"
ssh -i "eks-node-public-key.pem" ec2-user@43.201.97.85
```

![image](https://github.com/user-attachments/assets/3892ce8a-7f6f-41dc-a906-a21a42900bce)
- 이제 각 노드에 쿠버네티스 클러스터 설치 진행

- 스펙
    - OS : Ubuntu 22.04 LTS(20.04에서 변경)
    - CPU : 2
    - Memory : 4GiB
    - Storage : 30GiB + 30GiB

![image](https://github.com/user-attachments/assets/1d3a26e9-af38-4cb6-bd17-d5952004c7ad)
- AWS에서 Ubutu 20.04 LTS를 설치하면, SQL 서버도 함께 설치되는데 SQL 서버설치가 안된다고 나오므로 22.04로 변경한다.