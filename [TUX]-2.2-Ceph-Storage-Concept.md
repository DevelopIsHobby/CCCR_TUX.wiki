Ceph는 단일 분산 클러스터 상에 구축되는 Object-based 분산 스토리지 시스템(distributed stroage system)으로, file-level, object-level, block-level 모든 레벨의 인터페이스를 제공한다.

## Ceph Overview
![image](https://github.com/user-attachments/assets/32bcc801-36da-4b59-8228-42eaeed10c9a)
- 출처 : https://computing-jhson.tistory.com/112
- 그림의 오른쪽에 붙은 명칭들은 공식적인 용어가 아님

- 사용자 application은 Ceph의 인터페이스를 이용하여 Ceph에 데이터를 쓰거나 읽는 프로그램이다.
- Ceph는 하나의 스토리지 시스템이지만 block-level, object-level, file-level 인터페이스를 모두 제공한다.
- 하지만 Ceph 내부는 Object-Storage로 구성되어 있어, 다른 인터페이스를 사용하더라도 ojbect형식으로 바뀌어 저장된다.
- Ceph는 여러 컴퓨터들의 단일 클러스터 위에 구축이 된다. 이 컴퓨터들은 MOM(Monitor), MDS(Metadata), OSD(Object Storage Daemon), MNG(Manager) 역활 중 하나를 수행한다.
    - OSD들은 실제로 데이터 Object가 저장되는 노드이며, 나머지 MON, MDS, MNG는 데이터가 저장되는 저장소 역활이 아닌 Ceph를 안정적으로 운영하기 위해 필요한 노드이다.

## Object Storage
![image](https://github.com/user-attachments/assets/0352ae32-91da-434e-be64-3343ac298746)
- 출처 : https://computing-jhson.tistory.com/112

- 그림은 Obect Storage에서 데이터가 저장되는 방식을 보여준다.
- Binary Data는 저장하고자 하는 데이터, Metadata는 이 오브젝트와 관련된 정보(Owner, 생성시간, 최종 변경시간 등), ID는 이 오브젝트를 구별하는 유일한 값을 의미한다.
- Object Storage는 실제 데이터에 metadata + ID를 추가하고 하나의 Object로 만들어서 저장한다.

## Ceph의 파일 저장 예시
![image](https://github.com/user-attachments/assets/da2f2bed-8512-4382-b1c0-02b5a11cf67b)
- 출처 : https://computing-jhson.tistory.com/112

- Ceph에서 파일 시스템 인터페이스를 사용할 경우, 파일을 여러 Object로 나누어서 저장한다. 
- 각각 나누어진 Object는 OSD에 저장된다.
- 나누어서 저장하는 이유는, 하나의 큰 파일을 저장하는 것보다 작게 쪼갠 후 병렬로 저장하는 것이 더 빠르기 때문인다.
- Object가 OSD에 저장되기 이전에, PG(Placement Group)라는 단위로 묶인다. 같은 PG에 속한 Object들은 같은 OSD 그룹에 저장된다. 이 때 Object는 여러개(3개)의 OSD에 중복되어 저장된다. 이는 안전한 데이터 보관을 위한 것으로, RAID1과 같은 원리이다. 하나의 OSD가 고장나더라도 다른 OSD가 살아있기 때문에 계속 데이터를 유지할 수 있다.
