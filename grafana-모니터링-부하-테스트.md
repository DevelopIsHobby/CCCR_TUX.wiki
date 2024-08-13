![image](https://github.com/user-attachments/assets/94059068-6f44-44a6-9e34-bedf5695108e)


![image](https://github.com/user-attachments/assets/cbd97de7-a9ca-40ad-b3bb-8ee5aab60423)


부하테스트 실행 방법

가상유저 20000으로 설정

웹 서버 각 파드의 cpu 리소스 제한 "4"

cronjob으로 1분에 한 번 파드를 3개 생성해서

weather loadbalancer (192.168.1.45)에 http post 요청을 보냄

요청에는 sql query가 실행되는 json 문자열이 포함되어 있음

(SELECT * FROM DHTDATA LIMIT 10)

따라서 서버는 post 요청을 받아 쿼리 결과를 반환해야 한다

weather loadbalancer는 웹 서버 파드 3개에 요청을 분배함

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: k6-scripts
data:
  machbase-test.js: |
    import { check, sleep, group } from "k6";
    import http from "k6/http";
    export let options = {
        vus: 20000, 
        duration: '30s', 
        batchPerHost: 5, 
        insecureSkipTLSVerify: true,
        thresholds: {
          'http_req_duration{kind:sql}': ['avg<=250', 'p(95)<500'],
        }
    };
    export default function () {
        group("SQL Query", function () {
            const payload = JSON.stringify({
                query: "SELECT * FROM DHTDATA LIMIT 10" 
            });
            const params = {
                headers: {
                    "Content-Type": "application/json",
                },
            };
            check(http.post('http://192.168.1.45/index', payload, params), {
                "status is 200": (res) => res.status === 200, 
            });
        });
        sleep(1);
    }
---
apiVersion: batch/v1
kind: CronJob
metadata:
  name: k6-machbase-test
spec:
  schedule: "*/1 * * * *" 
  jobTemplate:
    spec:
      completions: 3 # 최대 파드 생성 수 
      parallelism: 3 # 최대 생성된 파드가 배치되는 노드 수 
      template:
        metadata:
          labels:
            app: k6-test
        spec:
          affinity: # 파드가 같은 노드에 겹치게 생성되지 않게 파드 어피니티 적용
            podAntiAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                - labelSelector:
                    matchExpressions:
                      - key: app
                        operator: In
                        values:
                          - k6-test # k6-test라는 App 라벨을 가진 파드는 같은 노드에 곂처서 생성되지 않음
                  topologyKey: "kubernetes.io/hostname"
          containers:
            - name: k6
              image: grafana/k6:latest 
              args:
                - run
                - /scripts/machbase-test.js
              volumeMounts:
                - name: scripts-vol
                  mountPath: /scripts 
          restartPolicy: Never
          volumes:
            - name: scripts-vol
              configMap:
                name: k6-scripts
```