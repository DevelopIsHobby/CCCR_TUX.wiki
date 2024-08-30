### 개요

VPN을 구성하여 온프레미스 네트워크와 퍼블릭 클라우드(여기에서는 AWS)를 연결

AWS에서 생성한 EC2 인스턴스를 worker node로 사용할 수 있도록 하는 것이 목적

AWS site-to-site VPN을 이용하기 위해서는 IKE VPN을 사용해야 하는데

라우터가 지원하지 않는 경우 strongswan을 사용하여 라우터 역할을 할 서버를 하나 만들어주도록 한다


### AWS 설정 - VPC


![image](https://github.com/user-attachments/assets/2edf9e6b-774f-4bed-a30e-038923388453)

![image](https://github.com/user-attachments/assets/44ac2fc6-d1a3-406e-bdc0-9b11c25a8c39)

![image](https://github.com/user-attachments/assets/ebd6ed4a-cc77-4299-a59a-d4d64a636b3d)

![image](https://github.com/user-attachments/assets/3ac662f7-0eee-4cf0-b6fe-98dfa0d2fe74)


### AWS 설정 - VPN

![image](https://github.com/user-attachments/assets/8eb8ff0a-2314-49f7-99c2-7ec79eb49393)


![image](https://github.com/user-attachments/assets/24f318bb-eb9b-4cbe-bb43-458c8ade86f3)


![image](https://github.com/user-attachments/assets/b55c0b08-4545-4225-a01d-427916d08edb)


구성 다운로드를 선택

![image](https://github.com/user-attachments/assets/2fb6b289-12fe-499d-8198-d2392ca539ac)

일단 필요한 정보는 이것 뿐이다

![image](https://github.com/user-attachments/assets/5e89abba-7075-4c9b-96ca-fea8115f3103)



### 온프레미스 strongswan 구성


```
sudo apt update
sudo apt install strongswan
```


/etc/sysctl.conf 내용 추가

```
net.ipv4.ip_forward = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
```

적용

sudo sysctl -p


/etc/ipsec.config 내용 추가

```
conn Tunnel1
      authby=secret
      auto=start
      left=%defaultroute
      leftid=구성파일 customer gateway의 ip (온프레미스)
      right=구성파일 virtual private gateway의 ip (AWS)
      type=tunnel
      ikelifetime=8h
      keylife=1h
      esp=aes128-sha1-modp1024
      ike=aes128-sha1-modp1024
      keyingtries=%forever
      keyexchange=ike
      leftsubnet=192.168.0.0/16 온프레미스 서브넷 CIDR
      rightsubnet=10.100.0.0/16 AWS VPC CIDR
      dpddelay=10
      dpdtimeout=30
```

/etc/ipsec.secrets 내용 작성

![image](https://github.com/user-attachments/assets/eb3609a8-4a44-409b-b06d-15d5f8b9e41d)

pre-shared key 참조하여 작성

<온프레미스 public ip> <AWS public ip> : PSK "<pre-shared key>"

예시)

![image](https://github.com/user-attachments/assets/91fad98e-e150-4315-bbae-09655f215bee)

ipsec 구성 재시작

sudo ipsec restart

ipsec 상태 확인

sudo ipsec statusall


### VPN 연결 확인

![image](https://github.com/user-attachments/assets/5ef1842e-3055-4bcb-b440-0e1264434ec9)

Tunnel 1의 상태가 UP이 되는 것을 확인 (약간의 시간이 소요)

이제 AWS EC2 인스턴스에서 온프레미스 서버에 접속할 수 있게 되었다

worker-node로 사용하고 싶다면 kubeadm join으로 추가할 수 있다