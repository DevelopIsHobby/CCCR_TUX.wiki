# Ceph 스토리지와 Rook

Ceph의 기능

- 블록 스토리지: 파드 하나가 사용할 블록 스토리지를 생성 (RWO)
- 파일 스토리지: 여러 파드가 공유하여 사용할 수 있는 파일시스템 생성 (RWX)
- 객체 스토리지: S3 엔드포인트 또는 쿠버네티스 외부에서 접근할 수 있는 객체를 노출

Rook은 쿠버네티스 클러스터 내에서 스토리지 시스템을 관리하기 위한 오픈소스 솔루션이다. Ceph는 분산형 스토리지 시스템으로, 블록 스토리지, 객체 스토리지, 파일 스토리지의 기능을 모두 제공한다. Rook을 사용하면 Ceph 클러스터를 쿠버네티스 클러스터 내에서 손쉽게 배포하고 관리할 수 있다.
Rook은 분산 스토리지 시스템을 self-managing, self-scaling, self-healing storage service로 전환하며 스토리지 관리자의 작업을 자동화한다

# Ceph 스토리지 설정하기

다음의 설정은 마스터 노드에서만 실행한다

```
git clone --single-branch --branch release-1.6 https://github.com/rook/rook
cd rook/cluster/examples/kubernetes/ceph/
kubectl create -f crds.yaml -f common.yaml -f operator.yaml
kubectl create -f cluster.yaml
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

- ceph-filesystem.yaml, ceph-block-pool.yaml, ceph-object-store.yaml:
각각 Ceph 파일시스템, 블록 스토리지, 오브젝트 스토리지를 설정하기 위한 예제 파일들입니다.

- storageclass.yaml:
쿠버네티스 StorageClass를 정의하는 파일로, 동적 프로비저닝을 가능하게 합니다.

### 오퍼레이터가 제대로 작동하는지 확인 (running)
```
kubectl -n rook-ceph get pod
```
![image](https://github.com/user-attachments/assets/4b393a1c-83ba-4008-8d99-24bca0c4cdc2)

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
  name: my-block-pool
  namespace: rook-ceph
spec:
  replication:
    size: 3
```

- 스토리지 클래스 생성

```
kubectl create -f ~/rook/cluster/examples/kubernetes/ceph/csi/rbd/storageclass.yaml
```


### 파일 스토리지 사용하는 경우

- Ceph 파일 시스템 기반 동적 프로비저닝

```
# Ceph 파일 시스템 정의
kubectl create -f ~/rook/cluster/examples/kubernetes/ceph/filesystem.yaml
# 스토리지클래스 생성
kubectl create -f ~/rook/cluster/examples/kubernetes/ceph/csi/cephfs/storageclass.yaml
```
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
    - ReadWriteMany
  resources:
    requests:
      storage: 5Gi
  storageClassName: rook-ceph-filesystem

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
kubectl port-forward -n rook-ceph svc/rook-ceph-mgr-dashboard 8443:8443

```

