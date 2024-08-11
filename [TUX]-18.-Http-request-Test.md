Machbase는 그라파나와 연동되지 않아서 Machbase자체 모니터링 서비스를 이용해야한다.
참고 : https://www.machbase.com/post/blog-metric-monitoring

- `agent_core.py`
```
import argparse
import logging
import os
import platform
import psutil
import requests
import socket
import sys
import time
import json

prev_network_traffic = (-1, -1)

def get_ip_address(prefix):
    for interface, addrs in psutil.net_if_addrs().items():
        for addr in addrs:
            if addr.family == socket.AF_INET and addr.address.startswith(prefix):
                return addr.address
    return None

def get_total_disk_usage():
    total_size = 0
    total_used = 0
    partitions = psutil.disk_partitions()
    for partition in partitions:
        try:
            usage = psutil.disk_usage(partition.mountpoint)
            total_size += usage.total
            total_used += usage.used
        except PermissionError:
            continue

    return [total_used, total_size]

def get_net_io_counters(interface=None):
    # 인터페이스가 지정되지 않은 경우, 모든 네트워크 인터페이스의 통계를 합산합니다.
    counters = psutil.net_io_counters(pernic=True)
    if interface and interface in counters:
        return counters[interface]
    else:
        # 모든 인터페이스 통계 합산
        total_bytes_sent = sum(counter.bytes_sent for counter in counters.values())
        total_bytes_recv = sum(counter.bytes_recv for counter in counters.values())
        return total_bytes_sent, total_bytes_recv

def collect_system_stats(ip_prefix):
    global prev_network_traffic;

    if prev_network_traffic == (-1, -1): # initial call
        prev_network_traffic = get_net_io_counters();

    curr_network_traffic = get_net_io_counters();

    stats = {
        'cpu': psutil.cpu_percent(interval=1),
        'disk': get_total_disk_usage(),
        'net_out' : (curr_network_traffic[0] - prev_network_traffic[0]),
        'net_in'  : (curr_network_traffic[1] - prev_network_traffic[1]),
        'os': platform.system(),
        'ip_address': get_ip_address(ip_prefix),
    }
    prev_network_traffic = curr_network_traffic;
    return stats

def get_system_stats_json(ip_address, servername):

    if servername != '':
        server_name = servername;
    else:
        if ip_address == "":
            ip_address = "192."  # Default IP prefix for filtering if none specified
        hostname = socket.gethostname()
        server_name = f"{collect_system_stats(ip_address)['ip_address']}-{platform.system()}-{hostname}"

    json_data = {
        "data": {
            "columns": ["name", "time", "value"],
            "rows": []
        }
    }
    stats = collect_system_stats(ip_address)
    current_epoch_time = int(time.time())

    # CPU usage data
    row = [f"CPU-{server_name}", current_epoch_time, stats['cpu']]
    json_data["data"]["rows"].append(row)

    # Disk usage data
    row = [f"DU-{server_name}", current_epoch_time, stats['disk'][0]]
    json_data["data"]["rows"].append(row)

    # Total disk space data
    row = [f"DT-{server_name}", current_epoch_time, stats['disk'][1]]
    json_data["data"]["rows"].append(row)

    # Free disk space data
    row = [f"DR-{server_name}", current_epoch_time, stats['disk'][1] - stats['disk'][0]]
    json_data["data"]["rows"].append(row)


    # Network-In
    row = [f"NI-{server_name}", current_epoch_time, stats['net_in']]
    json_data["data"]["rows"].append(row)

    # Network-In
    row = [f"NO-{server_name}", current_epoch_time, stats['net_out']]
    json_data["data"]["rows"].append(row)

    return json_data;
```
- `run-agent-json.py`
```
import argparse
import logging
import requests
import time
import agent_core

# 로깅 설정
logging.basicConfig(level=logging.INFO, format='%(asctime)s %(levelname)s:%(message)s')

def main(url, tablename, ip_address, interval, servername, debug):
    while True:
        headers = {'Content-Type': 'application/json'}
        json_data = agent_core.get_system_stats_json(ip_address, servername);
        print(json_data)
        if debug != 'no':
            print(json_data)
        # Send data to server
        response = requests.post(f"{url}/db/write/{tablename}?timeformat=s&method=append", json=json_data, headers=headers)
        result = response.json()
        print(result)
        time.sleep(interval)

if __name__ == '__main__':
    parser = argparse.ArgumentParser(description='System Statistics Collector')
    parser.add_argument('url', type=str, help='NEO-URL (e.g., http://host:port)')
    parser.add_argument('tablename', type=str, help='Table name for data storage')
    parser.add_argument('--ip_address', type=str, default='', help='IP Address prefix to filter (default: "")')
    parser.add_argument('--interval', type=int, default=3, help='Interval between posts in seconds (default: 3)')
    parser.add_argument('--servername', type=str, default='', help='servername')
    parser.add_argument('--debug', type=str, default='no', help='debugging')
    args = parser.parse_args()

    main(args.url, args.tablename, args.ip_address, args.interval, args.servername, args.debug)
```

```
python3 run-agent-json.py http://192.168.1.40:5654 DHTDATA --servername linux
```
![image](https://github.com/user-attachments/assets/af7fd004-3599-4b61-b3a7-6856742431eb)
![image](https://github.com/user-attachments/assets/ef71a244-8c03-478b-9618-4ff96c3df3fc)
- 모든 리소스에 대해 한번에 확인하기 위해선 machbase에 깃허브를 연동해야하는데, 현재 서버에 인증서가 없어서 깃허브 복제가 안된다.

![image](https://github.com/user-attachments/assets/e65ede05-3070-4081-9c43-6722002f3b68)
