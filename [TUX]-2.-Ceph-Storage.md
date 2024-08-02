# Ceph 스토리지와 Rook

Ceph의 기능

- 블록 스토리지: 파드 하나가 사용할 블록 스토리지를 생성 (RWO)
- 파일 스토리지: 여러 파드가 공유하여 사용할 수 있는 파일시스템 생성 (RWX)
- 객체 스토리지: S3 엔드포인트 또는 쿠버네티스 외부에서 접근할 수 있는 객체를 노출

Rook은 쿠버네티스 클러스터 내에서 스토리지 시스템을 관리하기 위한 오픈소스 솔루션이다

Ceph는 분산형 스토리지 시스템으로, 블록 스토리지, 객체 스토리지, 파일 스토리지의 기능을 모두 제공한다
Rook을 사용하면 Ceph 클러스터를 쿠버네티스 클러스터 내에서 손쉽게 배포하고 관리할 수 있다

Rook은 분산 스토리지 시스템을 self-managing, self-scaling, self-healing storage service로 전환하며 스토리지 관리자의 작업을 자동화한다

# Ceph 스토리지 설정하기


**주의! 설정하기에 앞서 Ceph에 사용할 디스크를 미리 각 노드에 추가해주어야 한다**

![image](https://github.com/user-attachments/assets/9fd20040-419d-4046-b716-8fe9cc38f167)
- sdb처럼 파일 시스템도 없는 빈 하드디스크가 있어야 한다.

다음의 설정은 마스터 노드에서만 실행한다

```
git clone --single-branch --branch v1.14.8 https://github.com/rook/rook.git

cd rook/deploy/examples
kubectl create -f crds.yaml -f common.yaml -f operator.yaml

kubectl create -f cluster.yaml (모든 작업이 완료되기까지 소요시간이 존재)

kubectl get all -n rook-ceph
```
git clone으로 가져오는 파일 설명(/deploy/examples)

- cluster.yaml:
이 파일은 Rook 클러스터의 기본 설정을 정의합니다. 스토리지 노드, 리소스 요구사항, 네트워크 설정 등을 포함합니다.
주의! 노드가 3개 이상 필요함

- operator.yaml:
Rook 오퍼레이터를 배포하기 위한 YAML 파일입니다. 오퍼레이터는 Rook 클러스터의 라이프사이클을 관리합니다.

- common.yaml:
공통 리소스(예: CRDs, RBAC 규칙)를 정의하는 파일입니다.

- toolbox.yaml:
Rook 클러스터를 디버깅하고 관리하기 위한 툴박스 파드를 배포하는 파일입니다.

- ceph-cluster.yaml:
Ceph 스토리지 클러스터를 설정하기 위한 예제 파일입니다. Ceph은 Rook이 지원하는 주요 스토리지 백엔드 중 하나입니다.

- ceph-filesystem.yaml, ceph-block-pool.yaml:
각각 Ceph 파일시스템, 블록 스토리지를 설정하기 위한 예제 파일들입니다.

- storageclass.yaml:
쿠버네티스 StorageClass를 정의하는 파일로, 동적 프로비저닝을 가능하게 합니다.

### 오퍼레이터가 제대로 작동하는지 확인 (running)
```
kubectl -n rook-ceph get pod
```
![image](https://github.com/user-attachments/assets/4b393a1c-83ba-4008-8d99-24bca0c4cdc2)

각 노드에 OSD가 제대로 생성되었는지 확인해야 한다

OSD 파드는 Running 상태여야 하고 OSD-prepare 파드는 Completed 상태여야 한다
OSD-prepare 파드는 3개가 있는데 OSD 파드가 부족하다면 오퍼레이터에 의해 skip된 것이다

![image](https://github.com/user-attachments/assets/f92f6bb9-de35-48d2-b5ba-fd2a47f63f26)
![image](https://github.com/user-attachments/assets/74f57baa-62b4-4eb7-9116-9aef656ff147)
- 모든 파드가 활성화 된 모습
### 디버깅용 툴박스 파드 생성

```
kubectl create -f toolbox.yaml
```

## 스토리지 클래스 생성

### 블록 스토리지 사용하는 경우

- Ceph Block Pool 생성

```
apiVersion: ceph.rook.io/v1
kind: CephBlockPool
metadata:
  name: replicapool
  namespace: rook-ceph
spec:
  failureDomain: host
  replicated:
    size: 3
---
```

```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
   name: rook-ceph-block
# Change "rook-ceph" provisioner prefix to match the operator namespace if needed
provisioner: rook-ceph.rbd.csi.ceph.com
parameters:
    # clusterID is the namespace where the rook cluster is running
    clusterID: rook-ceph
    # Ceph pool into which the RBD image shall be created
    pool: replicapool

    # (optional) mapOptions is a comma-separated list of map options.
    # For krbd options refer
    # https://docs.ceph.com/docs/master/man/8/rbd/#kernel-rbd-krbd-options
    # For nbd options refer
    # https://docs.ceph.com/docs/master/man/8/rbd-nbd/#options
    # mapOptions: lock_on_read,queue_depth=1024

    # (optional) unmapOptions is a comma-separated list of unmap options.
    # For krbd options refer
    # https://docs.ceph.com/docs/master/man/8/rbd/#kernel-rbd-krbd-options
    # For nbd options refer
    # https://docs.ceph.com/docs/master/man/8/rbd-nbd/#options
    # unmapOptions: force

    # RBD image format. Defaults to "2".
    imageFormat: "2"

    # RBD image features. Available for imageFormat: "2". CSI RBD currently supports only `layering` feature.
    imageFeatures: layering

    # The secrets contain Ceph admin credentials.
    csi.storage.k8s.io/provisioner-secret-name: rook-csi-rbd-provisioner
    csi.storage.k8s.io/provisioner-secret-namespace: rook-ceph
    csi.storage.k8s.io/controller-expand-secret-name: rook-csi-rbd-provisioner
    csi.storage.k8s.io/controller-expand-secret-namespace: rook-ceph
    csi.storage.k8s.io/node-stage-secret-name: rook-csi-rbd-node
    csi.storage.k8s.io/node-stage-secret-namespace: rook-ceph

    # Specify the filesystem type of the volume. If not specified, csi-provisioner
    # will set default as `ext4`. Note that `xfs` is not recommended due to potential deadlock
    # in hyperconverged settings where the volume is mounted on the same node as the osds.
    csi.storage.k8s.io/fstype: ext4

# Delete the rbd volume when a PVC is deleted
reclaimPolicy: Delete

```


### 파일 스토리지 사용하는 경우

- Ceph 파일 시스템 기반 동적 프로비저닝

```
# Ceph 파일 시스템 정의

apiVersion: ceph.rook.io/v1
kind: CephFilesystem
metadata:
  name: myfs
  namespace: rook-ceph
spec:
  metadataPool:
    replicated:
      size: 3
  dataPools:
    - replicated:
        size: 3
  preserveFilesystemOnDelete: true
  metadataServer:
    activeCount: 1
    activeStandby: true
```

```
# 스토리지클래스 생성

apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: rook-cephfs
# Change "rook-ceph" provisioner prefix to match the operator namespace if needed
provisioner: rook-ceph.cephfs.csi.ceph.com
parameters:
  # clusterID is the namespace where operator is deployed.
  clusterID: rook-ceph

  # CephFS filesystem name into which the volume shall be created
  fsName: myfs

  # Ceph pool into which the volume shall be created
  # Required for provisionVolume: "true"
  pool: myfs-data0

  # The secrets contain Ceph admin credentials. These are generated automatically by the operator
  # in the same namespace as the cluster.
  csi.storage.k8s.io/provisioner-secret-name: rook-csi-cephfs-provisioner
  csi.storage.k8s.io/provisioner-secret-namespace: rook-ceph
  csi.storage.k8s.io/controller-expand-secret-name: rook-csi-cephfs-provisioner
  csi.storage.k8s.io/controller-expand-secret-namespace: rook-ceph
  csi.storage.k8s.io/node-stage-secret-name: rook-csi-cephfs-node
  csi.storage.k8s.io/node-stage-secret-namespace: rook-ceph

reclaimPolicy: Delete

```
### Yona Guide에 따른 스토리지 클래스 생성
```
kubectl apply -f ~/rook/deploy/examples/csi/rbd/storageclass.yaml

kubectl get storageclasses.storage.k8s.io
```
![image](https://github.com/user-attachments/assets/2d626a24-a9b8-4557-9e94-ac2e69ad5dfb)

---------------

### Pod에서 Ceph 스토리지에 접근(공통)

- PVC 생성

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-cephfs-pvc
spec:
  accessModes:
    - ReadWriteMany # 블록 스토리지를 사용하면 ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: rook-ceph-filesystem # 생성한 스토리지 클래스에 따라 변경

```
- 파드와 PVC 연결

```
apiVersion: v1
kind: Pod
metadata:
  name: my-cephfs-pod
spec:
  containers:
  - name: my-container
    image: nginx
    volumeMounts:
    - mountPath: "/data"
      name: cephfs-storage
  volumes:
  - name: cephfs-storage
    persistentVolumeClaim:
      claimName: my-cephfs-pvc

```


(선택) default StorageClass 설정

```
kubectl patch storageclasses.storage.k8s.io rook-ceph-block -p '{"metadata": {"annotations": {"storageclass.kubernetes.io/is-default-class": "true"}}}'
```

# Ceph 모니터링

- Rook은 Ceph 대시보드를 활성화하여 클러스터의 상태를 웹에서 확인 할 수 있도록 한다.

```
# rook-ceph 서비스의 설정을 수정해야 한다

kubectl edit CephCluster rook-ceph -n rook-ceph

dashboard:
    enabled: true
    ssl: true  # http로 사용하려면 false로 수정

```

노드 포트 추가
(로드밸런서를 사용하려면 metallb 설치한 다음 설정)

```
apiVersion: v1
kind: Service
metadata:
  name: rook-ceph-mgr-dashboard-external-https
  namespace: rook-ceph
  labels:
    app: rook-ceph-mgr
    rook_cluster: rook-ceph
spec:
  ports:
  - name: dashboard
    port: 7000
    protocol: TCP
    targetPort: 7000
  selector:
    app: rook-ceph-mgr
    rook_cluster: rook-ceph
  sessionAffinity: None
  type: NodePort
```
설정이 완료되면 노드 포트를 통해 대시보드에 접속할 수 있다

계정: admin
비밀번호: 아래 명령어로 확인

```
kubectl get secret rook-ceph-dashboard-password -n rook-ceph -o yaml | grep "password:" | awk '{print $2}' | base64 --decode
```
![image](https://github.com/user-attachments/assets/843001e9-65e8-4dd0-8391-0e0feb820446)


### Yona guide에 따른 대시보드 접속(로드 밸런서 접속)
```
# 대시보드 접속 서비스 생성
kubectl apply -f dashboard-loadbalancer.yaml

# 대시보드 비밀번호 확인
kubectl -n rook-ceph get secret rook-ceph-dashboard-password -o yaml | grep "password:" | awk '{print $2}' | base64 --decode

kubectl get service -n rook-ceph

```
![image](https://github.com/user-attachments/assets/cebd6e53-1b49-40e7-93ad-4a3e65ac0b2e)


- https:// :<8443에 대응하는 포트>로 접속
- ex) https://192.168.1.192:8443/
- ID : admin
- P/W : 확인한 비밀번호

![image](https://github.com/user-attachments/assets/3a49f3a5-2654-461f-b81b-aadb8a74200f)


# 주의) 필요 없더라도 rook-ceph 네임스페이스를 삭제하지 말 것

삭제하면 terminating 상태에서 멈추고 아주 귀찮은 작업이 발생