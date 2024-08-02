## Ceph-operator Error
![image](https://github.com/user-attachments/assets/d4352390-d51a-4166-b943-5846c1525fc0)
![image](https://github.com/user-attachments/assets/df5b5a17-fadc-4ffa-b2a9-acb69e29ded4)

- 만약 이처럼 operator 파드에 CrashLoopBackoff가 발생하고, log를 살펴봤을 때 `Get "https://10.96.0.1:443/api/v1/namespaces/rook-ceph/configmaps/rook-ceph-csi-detect-version": dial tcp 10.96.0.1:443: i/o timeout` 같이 `10.96.0.1`에 접근하지 못한다는 메세지가 있으면, 이는 파드와 API Server간에 통신이 되지 않는 상태이다.
- 해결방법은 찾지 못했으며, 다음날 컴퓨터를 다시 켜보니 통신이 잘 이루어졌다...

![image](https://github.com/user-attachments/assets/0dc2258f-68f3-4ff5-a1ab-e6dbff6bf3d4)
- 그러나 `kubectl create -f cluster.yaml` 명령 실행 후 OSD 파드가 생성되지 않음

![image](https://github.com/user-attachments/assets/3925213a-5f5f-4c94-a7fc-14ab04e24b63)
- `kubectl -n rook-ceph logs -l app=rook-ceph-operator -f`을 살펴보면 `detecting the ceph csi image version for image "quay.io/cephcsi/cephcsi:v3.11.0"` 이미지를 못찾는 것 같다.(저기서 로그가 더 진행되지 않음)

![image](https://github.com/user-attachments/assets/edbb7436-986e-42d0-9110-7dd626a3fa9f)
- 파드들을 모두 삭제하고 다시 opeator부터 실행하자, 어제와 동일한 에러가 발생
- vagrant로 가상머신을 만들고 Kubespary로 쿠버네티스 클러스터를 구성하면 정상적으로 생성되므로, 가상머신 생성부터 문제가 있는 것 같음(vagrant로 만든 가상머신에서 kubeadm으로 쿠버네티스 설치하면 클러스터 구성 중 에러발생)
- VM -> VMware workstation pro로 옮겨서 가상머신 생성부터 다시 진행할 예정

![image](https://github.com/user-attachments/assets/3b006726-0878-4b68-84aa-5c4526bcf84f)
- VMware에서 브릿지 네트워크를 이용해 만드니 rock-ceph-operator가 잘 만들어졌다. 역시 가상머신 네트워크 설정이 잘못되었던 듯
- VMware workstation pro를 사용하면서 노트북이 너무 버벅거려 다시 Oracle VM으로 변경
- 기존에 NAT 네트워크를 이용해서 노드끼리 통신이 안됬던 것 같아 NAT Network로 변경해서 진행해봄

![image](https://github.com/user-attachments/assets/eab5d961-9c25-4084-b0b5-379e59c11b33)
![image](https://github.com/user-attachments/assets/a985da07-d2ac-4af2-933a-9be34b2d0def)
- 가상머신을 NAT로 만들어서 가상머신끼리 통신이 안되었던 것이 문제가 맞았다.
- NAT Network로 변경 후, rook-ceph-operator까지 바로 형성되었다.

![image](https://github.com/user-attachments/assets/74f57baa-62b4-4eb7-9116-9aef656ff147)
- OSD가 생성된 것을 통해 Ceph Stroage가 잘 구축된 것을 확인할 수 있었다.