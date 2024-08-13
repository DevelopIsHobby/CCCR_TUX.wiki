```
! #1: IPSec Proposal Configuration
!
! An IPsec proposal defines the IPsec parameters for encryption, authentication, Diffie-Hellman, and lifetime.
! Please note, these sample configurations are for the minimum requirement of AES128, SHA1, and DH Group 2.
! Category "VPN" connections in the GovCloud region have a minimum requirement of AES128, SHA2, and DH Group 14.
! You will need to modify these sample configuration files to take advantage of AES256, SHA256,  or other DH
! groups like 2, 14-18, 22, 23, and 24.
! Higher parameters are only available for VPNs of category "VPN," and not for "VPN-Classic".

Go to IP Tab --> IPsec --> Proposals

      a. Click on "+" button
      b. Name: ipsec-vpn-09d6338b9b4e54dbb-0
      c. Auth. Algorithms: sha1
      d. Encr. Algorithms: aes-128-cbc
      e. Lifetime: 01:00:00
      f. PFS Group: modp1024
      g. Select Apply and Ok
```

![image](https://github.com/user-attachments/assets/8166f9ae-2f0a-4f0b-8542-355b619c77b6)

```
Go to IP Tab --> IPsec --> Profile

6) Click on "+" button
      a. Profile name: profile-vpn-09d6338b9b4e54dbb-0
      b. Hash Algorith: sha1
      c. Encryption Algorithm: aes-128
      d. DH Group: modp1024
      e. Lifetime: 08:00:00
      f. DPD Interval: 10
      g. DPD Maximum Failures: 3
      h. Select Apply and Ok

Go to IP Tab --> IPsec --> Peer

      a. Address: 3.34.167.127
      b. Local Address: 112.216.14.252
      c. Profile: profile-vpn-09d6338b9b4e54dbb-0
      d. Exchange Mode: IKE2
      e. Select Apply and Ok

Go to IP Tab --> IPsec --> Identities

      a. Auth Method: Pre-Shared key
      b. Secret: ww3f6MTY9qwCpJ5mBiTKdUZC2K7J4jX_
      c. Select Apply and Ok
```


![image](https://github.com/user-attachments/assets/e080e87e-bb4b-461a-a294-2596c7d0e999)

![image](https://github.com/user-attachments/assets/88e5aa02-4a37-4fad-9bb2-cdf74b2cf5e0)
profile default 말고 생성한 것


![image](https://github.com/user-attachments/assets/ea5e1c36-867f-43cb-816e-de8479d49dd6)

peer 생성한 것으로 변경


active peer 탭 눌러서 확인


```
! ----------------------------------------------------------------------------
! #3: Tunnel Interface Configuration
!
! A tunnel interface is configured to be the logical interface associated
! with the tunnel. All traffic routed to the tunnel interface will be
! encrypted and transmitted to the VPC. Similarly, traffic from the VPC
! will be logically received on this interface.
! The address of the interface is configured with the setup for your
! Customer Gateway. If the address changes, the Customer Gateway and VPN
! Connection must be recreated with Amazon VPC.

Go to IP Tab --> Addresses

      a. Click on "+" button
      b. Address: 169.254.98.50/30
      b. Interface: Select the WAN/Outside interface
      c. Select Apply and Ok
```

![image](https://github.com/user-attachments/assets/3c0f8a39-70cf-4714-8e98-35fbc0739bf6)



```
Go to IP Tab --> IPsec --> Policies

1) Click on "+" button and select the General Tab
      a. Src. Address: 0.0.0.0/0
      b. Dst. Address: 0.0.0.0/0

2) Click on Action Tab
      a. Select Tunnel
      b. SA Src. Address: 112.216.14.252
      c. SA Dst. Address: 3.34.167.127
      d. Proposal: ipsec-vpn-09d6338b9b4e54dbb-0
      e. Select Apply and Ok


Customer gateway inside IP Address: 169.254.98.50
Virtual Private gateway inside Address: 169.254.98.49


! However, in MikroTik router IPSec operates even below the routing table and hence, creating IKE policy with
! any (0.0.0.0/0) to any (0.0.0.0/0) causes internal routing issues. To overcome this create a second IPsec policy
! exempting local networks from encryption and move this policy to top with high priority:

Go to IP Tab --> IPsec --> Policies

3) Click on "+" button and select the General Tab
      a. Src. Address: 0.0.0.0/0
      b. Dst. Address: local subnet/mask
      c. Protocol all

4) Click on Action Tab

      a. Action: none
      b. Level: require
      c. IPsec Protocols: esp
      d. Select Tunnel
      e. SA Src. Address: 0.0.0.0
      f. SA Dst. Address: 0.0.0.0
      g. Proposal: default
      h. Select Apply and Ok
```

![image](https://github.com/user-attachments/assets/74bb9f53-ea52-4700-8930-cdaacd206484)

peer: 만든 것, address list 보고 참조 위의 address 추가한 것 근거로 함 proposal은 생성한 것으로 변경

![image](https://github.com/user-attachments/assets/babeb01f-90df-4206-924a-932634f273f7)

peer: 만든 것, src: 온프레미스 네트워크 dst: AWS VPC CIDR proposal은 default


```
! ----------------------------------------------------------------------------
! #4: Border Gateway Protocol (BGP) Configuration
!
! BGP is used within the tunnel to exchange prefixes between the
! Virtual Private Gateway and your Customer Gateway. The Virtual Private Gateway
! will announce the prefix corresponding to your VPC.
!
! The local BGP Autonomous System Number (ASN): 65000
! is configured as part of your Customer Gateway. If the ASN must
! be changed, the Customer Gateway and VPN Connection will need to be recreated with AWS.

Go to Configure Routing --> BGP --> Instances
      a. Apply correct local AS
      b. Select APPLY

Go to Routing Tab --> BGP --> Peer

      a. Click on "+" button and select the General Tab
      b. Name: BGP-vpn-09d6338b9b4e54dbb-0
      c. Remote Address: 169.254.98.49
      d. Remote AS: 64512
      d. Hold Time: 30
      e. Keepalive Time: 10
      f. Select Apply and Ok

! Your Customer Gateway needs to advertise the local prefixes to AWS. An example for a local prefix with a subnet/mask of 10.0.0.0/16 is provided below:

Go to Routing Tab --> BGP --> Networks

      a. Click on "+" button
      b. Network: 10.0.0.0/16
      c. Select Apply and Ok
```


![image](https://github.com/user-attachments/assets/2e3ab913-6c0b-4a10-bb6e-250dc1b591be)

![image](https://github.com/user-attachments/assets/6894ad36-e388-425b-b1c2-3104fc8e5af7)

![image](https://github.com/user-attachments/assets/eb9ac2f7-f15a-495c-a84d-1ab286b2dff4)

```
! ----------------------------------------------------------------------------
! #5: NAT Exemption
!
! If you are performing NAT on your Customer Gateway, you may have to add a nat exemption rule to permit traffic from your local subnet to the VPC subnet and vice versa.
! This example rule permits all traffic from the local subnet to the VPC subnet.

Go to IP Tab --> Firewall --> NAT

1) Click on "+" button and select the General Tab
      a. Chain: srcnat
      b. Src. Address: local subnet/mask
      c. Dst. Address: AWS VPC subnet/mask

2) Click on Action Tab
      a. Action = accept
      b. Select Apply and Ok

! Similarly, create a firewall rule permitting traffic from the Inside IP associated with your Customer Gateway to the  IP associated with the Virtual Private Gateway.

3) Click on "+" button and select the General Tab
      a. Chain: srcnat
      b. Src. Address: 169.254.98.50
      c. Dst. Address: 169.254.98.49

4) Click on Action Tab
      a. Action = accept
      b. Select Apply and Ok


```
![image](https://github.com/user-attachments/assets/ebc9630f-bc85-4975-b2c5-5f5fabe334ea)
![image](https://github.com/user-attachments/assets/a881f23b-7929-45ef-82e5-f33d7ad92024)

action= accept


![image](https://github.com/user-attachments/assets/93e498fc-267c-4fa7-bba1-fe06eebaaa70)
address list 등록




여기까지 하면 연결 상태가 되어야 한다



