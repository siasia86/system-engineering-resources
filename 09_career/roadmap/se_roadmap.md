# System Engineer (SE) 커리어 로드맵

> 대상: SE 지망생, Junior SE

## 목차

| 섹션                                                                                                                                                                       |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [전체 로드맵](#1-전체-로드맵) / [Junior SE (0-2년)](#2-junior-se-0-2년) / [Mid-level SE (2-5년)](#3-mid-level-se-2-5년)                                                    |
| [Senior SE (5-8년)](#4-senior-se-5-8년) / [Lead SE / Architect (8년+)](#5-lead-se--architect-8년) / [자격증 가이드](#6-자격증-가이드)                                      |
| [기술 스택 체크리스트](#7-기술-스택-체크리스트) / [학습 자료](#8-학습-자료) / [연봉 가이드](#9-연봉-가이드)                                                                |
| [커리어 전환 옵션](#10-커리어-전환-옵션) / [실무 프로젝트 아이디어](#11-실무-프로젝트-아이디어) / [성공을 위한 팁](#12-성공을-위한-팁) / [문서 변경 이력](#문서-변경-이력) |


---

## 1. 전체 로드맵

```
Junior SE (0-2년)
    v
    Linux 기초 + 네트워킹 + 스크립팅
    
Mid-level SE (2-5년)
    v
    고급 시스템 관리 + 클라우드 + 자동화
    
Senior SE (5-8년)
    v
    아키텍처 설계 + 멘토링 + 전문화
    
Lead SE / Architect (8년+)
    v
    전략 수립 + 팀 관리 + 기술 리더십
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. Junior SE (0-2년)

### 1단계: 기초 다지기 (0-6개월)

#### Linux 기본

**필수 명령어**
```bash
# 파일 시스템
ls, cd, pwd, cp, mv, rm, mkdir, touch
cat, less, head, tail, grep, find

# 권한 관리
chmod 755 file.sh
chown user:group file.txt
ls -la

# 프로세스 관리
ps aux
top, htop
kill, pkill
systemctl start/stop/restart service
```

**파일 시스템 구조**
```
/           # 루트
/etc        # 설정 파일
/var        # 가변 데이터 (로그)
/home       # 사용자 홈
/usr        # 프로그램
/tmp        # 임시 파일
/opt        # 추가 소프트웨어
```

**실습 과제:**
1. Linux 서버 설치 (Ubuntu 24.04 LTS 이상)
2. SSH 접속 설정
3. 사용자 계정 생성 및 sudo 권한 부여
4. 기본 명령어 100번씩 연습

#### 네트워킹 기초

**핵심 개념**
```
IP 주소: 192.168.1.100
서브넷 마스크: 255.255.255.0 (/24)
게이트웨이: 192.168.1.1
DNS: 8.8.8.8, 1.1.1.1
포트: 22(SSH), 80(HTTP), 443(HTTPS), 3306(MySQL)
```

**필수 명령어**
```bash
# 네트워크 확인
ip addr show
ip route show
ping google.com
traceroute google.com
nslookup google.com

# 연결 확인
netstat -tuln
ss -tuln
lsof -i :80

# 방화벽
iptables -L
firewall-cmd --list-all
ufw status
```

**실습 과제:**
1. 고정 IP 설정
2. DNS 서버 변경
3. 방화벽 규칙 추가 (포트 80, 443 허용)
4. 네트워크 문제 진단 연습

#### 웹 서버 기초

**Apache**
```bash
# 설치
sudo apt-get install apache2

# 관리
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2

# 설정
/etc/apache2/apache2.conf
/etc/apache2/sites-available/
/var/www/html/
```

**Nginx**
```bash
# 설치
sudo apt-get install nginx

# 관리
sudo systemctl start nginx
sudo systemctl enable nginx

# 설정
/etc/nginx/nginx.conf
/etc/nginx/sites-available/
/var/www/html/            # Ubuntu 패키지 기본 문서 루트 (nginx.org 패키지·RHEL 계열은 /usr/share/nginx/html)
```

**실습 과제:**
1. Apache 설치 및 기본 페이지 확인
2. Nginx 설치 및 설정 (Apache와 같은 서버면 80번 포트가 겹치므로 Apache를 중지하거나 포트 변경)
3. 가상 호스트 설정
4. SSL 인증서 설정 (Let's Encrypt)

### 2단계: 실무 기초 (6-12개월)

#### 사용자 및 권한 관리

```bash
# 사용자 관리
useradd -m -s /bin/bash username
passwd username
usermod -aG sudo username
userdel -r username

# 그룹 관리
groupadd developers
usermod -aG developers username
groups username

# sudo 설정
visudo
# username ALL=(ALL:ALL) ALL
```

#### 패키지 관리

**Ubuntu/Debian (apt)**
```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install package
sudo apt-get remove package
sudo apt-cache search keyword
```

**RHEL/Rocky Linux/AlmaLinux (dnf)**
```bash
sudo dnf upgrade
sudo dnf install package
sudo dnf remove package
sudo dnf search keyword
```

- RHEL 8 이후의 `yum`은 `dnf`를 가리키는 별칭이라 같은 결과를 냅니다. CentOS Linux는 2024-06-30에 지원이 끝났으므로 새 서버는 RHEL 호환 배포판(Rocky Linux, AlmaLinux)이나 CentOS Stream을 씁니다.

#### 로그 관리

```bash
# 주요 로그 위치
/var/log/syslog          # 시스템 로그 (Ubuntu)
/var/log/messages        # 시스템 로그 (RHEL 계열)
/var/log/auth.log        # 인증 로그 (Ubuntu, RHEL 계열은 /var/log/secure)
/var/log/apache2/        # Apache 로그
/var/log/nginx/          # Nginx 로그

# 로그 확인
tail -f /var/log/syslog
journalctl -f
journalctl -u nginx.service

# 로그 로테이션
/etc/logrotate.conf
/etc/logrotate.d/
```

#### 백업 및 복구

**tar 백업**
```bash
# 압축 백업
tar -czf backup_$(date +%Y%m%d).tar.gz /data

# 압축 해제
tar -xzf backup.tar.gz

# 증분 백업
# 회차마다 다른 파일명 사용 (같은 이름이면 전체 백업이 증분분으로 덮어써짐)
tar -czf backup_$(date +%Y%m%d_%H%M%S).tar.gz --listed-incremental=snapshot.file /data
```

**rsync 백업**
```bash
# 로컬 백업
rsync -av /source/ /backup/

# 원격 백업
rsync -av /source/ user@remote:/backup/

# 삭제된 파일도 동기화 (원본에 없는 파일은 백업에서도 삭제됨. 먼저 -n 옵션으로 확인)
rsync -av --delete /source/ /backup/
```

**자동 백업 스크립트**
```bash
#!/bin/bash
# /usr/local/bin/backup.sh

BACKUP_DIR="/backup"
DATE=$(date +%Y%m%d_%H%M%S)
SOURCE="/var/www"

# 백업 실행
# 백업이 실패하면 중단 (오래된 백업까지 지워지지 않게 함)
tar -czf $BACKUP_DIR/backup_$DATE.tar.gz $SOURCE || { echo "Backup failed: $DATE" >> /var/log/backup.log; exit 1; }

# 7일 이상 된 백업 삭제
find $BACKUP_DIR -name "backup_*.tar.gz" -mtime +7 -delete

# 로그
echo "Backup completed: $DATE" >> /var/log/backup.log
```

**cron 설정**
```bash
# 스크립트 실행 권한과 백업 폴더 준비, root crontab 편집 (/backup·/var/log에 쓰려면 root 필요)
sudo chmod +x /usr/local/bin/backup.sh
sudo mkdir -p /backup
sudo crontab -e

# 아래 줄을 편집기에 추가 (매일 새벽 2시 백업)
0 2 * * * /usr/local/bin/backup.sh
```

### 3단계: 심화 학습 (12-24개월)

#### Bash 스크립팅

**기본 문법**
```bash
#!/bin/bash

# 변수
NAME="Server01"
COUNT=10

# 조건문
if [ $COUNT -gt 5 ]; then
    echo "Count is greater than 5"
fi

# 반복문
for i in {1..5}; do
    echo "Number: $i"
done

# 함수
check_service() {
    systemctl is-active $1 > /dev/null 2>&1
    if [ $? -eq 0 ]; then
        echo "$1 is running"
    else
        echo "$1 is not running"
    fi
}

check_service nginx
```

**실용 스크립트 예제**
```bash
#!/bin/bash
# 서버 헬스 체크

# CPU 사용률 (top의 us 값 = 사용자 영역만, sy·wa 등 제외)
CPU=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)

# 메모리 사용률
MEM=$(free | grep Mem | awk '{printf("%.0f", $3/$2 * 100)}')

# 디스크 사용률
DISK=$(df -h / | tail -1 | awk '{print $5}' | sed 's/%//')

# 알림
if [ $(echo "$CPU > 80" | bc) -eq 1 ]; then
    echo "High CPU: $CPU%" | mail -s "Alert" admin@example.com
fi

if [ $MEM -gt 80 ]; then
    echo "High Memory: $MEM%" | mail -s "Alert" admin@example.com
fi

if [ $DISK -gt 80 ]; then
    echo "High Disk: $DISK%" | mail -s "Alert" admin@example.com
fi
```

#### 가상화

**VMware ESXi**
```
- vSphere Client 사용
- VM 생성 및 관리
- 스냅샷 관리
- 리소스 할당
- 네트워크 설정
```

**KVM/QEMU**
```bash
# 설치
sudo apt-get install qemu-kvm libvirt-daemon-system virtinst   # virt-install 명령은 virtinst 패키지

# VM 생성
virt-install --name vm01 \
  --ram 2048 \
  --disk path=/var/lib/libvirt/images/vm01.qcow2,size=20 \
  --vcpus 2 \
  --osinfo detect=on,require=off \
  --network bridge=virbr0 \
  --cdrom /path/to/ubuntu.iso

# 관리
virsh list --all
virsh start vm01
virsh shutdown vm01
```

#### 스토리지 관리

**LVM** (Logical Volume Manager)
```bash
# 물리 볼륨 생성 (/dev/sdb의 기존 데이터는 잃는다고 보고, lsblk로 장치 확인)
pvcreate /dev/sdb

# 볼륨 그룹 생성
vgcreate vg_data /dev/sdb

# 논리 볼륨 생성
lvcreate -L 50G -n lv_data vg_data

# 파일시스템 생성
mkfs.ext4 /dev/vg_data/lv_data

# 마운트
mkdir -p /data
mount /dev/vg_data/lv_data /data

# 용량 확장
lvextend -L +10G /dev/vg_data/lv_data
resize2fs /dev/vg_data/lv_data
```

**RAID**
```bash
# RAID 1 생성 (/dev/sdb·/dev/sdc의 기존 데이터가 지워짐. 위 LVM 예시와 같은 디스크를 함께 쓰지 않음)
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc

# 상태 확인
cat /proc/mdstat
mdadm --detail /dev/md0

# 설정 저장
mdadm --detail --scan >> /etc/mdadm/mdadm.conf
```

**NFS 서버**
```bash
# 설치
sudo apt-get install nfs-kernel-server

# 공유 설정
echo "/data 192.168.1.0/24(rw,sync,no_subtree_check)" >> /etc/exports

# 적용
exportfs -a
systemctl restart nfs-kernel-server

# 클라이언트 마운트
mkdir -p /mnt/data
mount -t nfs server:/data /mnt/data
```


[⬆ 목차로 돌아가기](#목차)

---

## 3. Mid-level SE (2-5년)

### 고급 시스템 관리

#### 성능 튜닝

**커널 파라미터**
```bash
# 현재 설정 확인
sysctl -a

# 설정 변경
sysctl -w net.ipv4.tcp_max_syn_backlog=4096

# 영구 설정 (Debian 13 등은 부팅 때 /etc/sysctl.conf를 읽지 않으므로 sysctl.d에 둠)
echo "net.ipv4.tcp_max_syn_backlog = 4096" >> /etc/sysctl.d/99-tuning.conf
sysctl --system
```

**주요 튜닝 파라미터**
```bash
# 네트워크
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 8192
# 기본값은 32768 60999. 1024부터 넓히면 서비스 수신 포트와 겹칠 수 있으므로
# 서비스 포트를 ip_local_reserved_ports로 자동 할당에서 제외(포트는 환경에 맞게 지정)
net.ipv4.ip_local_port_range = 1024 65535
net.ipv4.ip_local_reserved_ports = 3306,6379,8080

# 파일 디스크립터
fs.file-max = 2097152

# 메모리
vm.swappiness = 10
vm.dirty_ratio = 15
```

#### 고가용성 (HA)

**Keepalived (VRRP)**
```bash
# /etc/keepalived/keepalived.conf
vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100
    
    virtual_ipaddress {
        192.168.1.100
    }
}
```

**HAProxy 로드 밸런싱**
```bash
# /etc/haproxy/haproxy.cfg
frontend http_front
    bind *:80
    default_backend http_back

backend http_back
    balance roundrobin
    server web1 192.168.1.10:80 check
    server web2 192.168.1.11:80 check
```

#### 보안 강화

**방화벽 (iptables)**
```bash
# 주의: 원격 접속 중이면 허용 규칙을 먼저 넣고 마지막에 기본 정책을 DROP으로 바꿉니다
# 루프백·기존 연결 응답 허용 (없으면 서버가 시작한 연결의 응답도 막힘)
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# SSH 허용
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# HTTP/HTTPS 허용
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# 기본 정책 (허용 규칙을 넣은 뒤에 변경)
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# 저장 (Debian·Ubuntu는 iptables-persistent 패키지가 이 파일을 부팅 때 읽음)
iptables-save > /etc/iptables/rules.v4
```

**SSH 보안**
```bash
# /etc/ssh/sshd_config
Port 2222                    # 기본 포트 변경 (위 방화벽 22번 규칙·SELinux 포트도 함께 변경)
PermitRootLogin no           # root 로그인 금지
PasswordAuthentication no    # 패스워드 인증 금지
PubkeyAuthentication yes     # 키 인증만 허용
# 적용 전 sshd -t 검사, 실제 값은 sshd -T로 확인(sshd_config.d/ 파일이 우선할 수 있음)
# Ubuntu 24.04는 포트 변경 후 systemctl daemon-reload && systemctl restart ssh.socket
# 새 접속이 되는 것을 확인하기 전에는 기존 접속을 닫지 않음
```

**fail2ban**
```bash
# 설치
sudo apt-get install fail2ban

# 설정
# /etc/fail2ban/jail.local
[sshd]
enabled = true
port = 2222
maxretry = 3
bantime = 3600
```

#### 클라우드 (AWS 기초)

**EC2 관리**
```bash
# AWS CLI v2 설치 (x86_64, AWS 공식 설치 프로그램)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# 설정
aws configure

# 인스턴스 목록
aws ec2 describe-instances

# 인스턴스 시작/중지
aws ec2 start-instances --instance-ids i-1234567890abcdef0
aws ec2 stop-instances --instance-ids i-1234567890abcdef0
```

**S3 백업**
```bash
# 파일 업로드
aws s3 cp backup.tar.gz s3://my-bucket/

# 동기화
aws s3 sync /data s3://my-bucket/data/

# 다운로드
aws s3 cp s3://my-bucket/backup.tar.gz ./
```

**VPC 기본**
```
- VPC 생성
- 서브넷 구성 (Public/Private)
- 인터넷 게이트웨이
- 라우팅 테이블
- 보안 그룹
- NACL
```

### 모니터링 & 알림

**Zabbix**
```bash
# 서버 설치
sudo apt-get install zabbix-server-mysql zabbix-frontend-php

# 에이전트 설치
sudo apt-get install zabbix-agent

# 설정
# /etc/zabbix/zabbix_agentd.conf
Server=zabbix-server-ip
ServerActive=zabbix-server-ip
Hostname=web01
```

**Prometheus + Grafana**
```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
```

### 자동화 기초

**Ansible**
```ini
# inventory
[webservers]
web01 ansible_host=192.168.1.10
web02 ansible_host=192.168.1.11
```

```yaml
# playbook.yml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
    
    - name: Start nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

**실행**
```bash
ansible-playbook -i inventory playbook.yml
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. Senior SE (5-8년)

### 아키텍처 설계

**3-Tier 아키텍처**
```
[Load Balancer]
    v
[Web Servers] (Apache/Nginx)
    v
[Application Servers] (Tomcat/Node.js)
    v
[Database Servers] (MySQL/PostgreSQL)
```

**고가용성 설계**
```
Region: ap-northeast-2
├─ AZ-A               
│  ├─ Web Server 1    
│  ├─ App Server 1    
│  └─ DB Master       
└─ AZ-C               
   ├─ Web Server 2    
   ├─ App Server 2    
   └─ DB Slave        
```

### 용량 계획

**리소스 모니터링**
```bash
# CPU 트렌드
sar -u 1 10

# 메모리 트렌드
sar -r 1 10

# 디스크 I/O
sar -d 1 10

# 네트워크
sar -n DEV 1 10
```

**예측 및 계획**
```
현재 사용량 분석
    v
성장률 계산
    v
3-6개월 후 예측
    v
용량 증설 계획
```

### 데이터베이스 관리

**MySQL 복제**
```ini
# Master 설정
[mysqld]
server-id = 1
log-bin = mysql-bin
binlog-do-db = mydb   # mydb 변경만 binlog에 남음. 다른 DB는 binlog 증분 복구 불가

# Slave 설정
[mysqld]
server-id = 2
relay-log = mysql-relay-bin
```

**백업 전략**
```bash
# Full 백업
mysqldump --all-databases --single-transaction --source-data=2 > full_backup.sql   # 증분 적용 시작 위치 기록(InnoDB 기준)

# 증분 백업 (바이너리 로그)
mysqlbinlog mysql-bin.000001 > incremental.sql

# 자동화
0 2 * * * /usr/local/bin/mysql_backup.sh
```

### 재해 복구 (DR)

**DR 계획**
```
1. RPO (Recovery Point Objective)
   - 데이터 손실 허용 시간: 1시간

2. RTO (Recovery Time Objective)
   - 복구 목표 시간: 4시간

3. 백업 전략
   - 일일 전체 백업
   - 시간별 증분 백업
   - 원격지 백업

4. 복구 절차
   - 백업 확인
   - 서버 복구
   - 데이터 복구
   - 서비스 재개
```

### 컨테이너 기초

**Docker**
```bash
# 이미지 빌드
docker build -t myapp:1.0 .

# 컨테이너 실행
docker run -d -p 80:80 --name web myapp:1.0

# 관리
docker ps
docker logs web
docker exec -it web bash
```

**Docker Compose**
```yaml
services:
  web:
    image: nginx
    ports:
      - "80:80"
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: password
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. Lead SE / Architect (8년+)

### 기술 리더십

**팀 관리**
```
- 주니어 멘토링
- 기술 표준 수립
- 코드 리뷰
- 아키텍처 리뷰
- 기술 문서화
```

**프로세스 개선**
```
- 장애 대응 프로세스
- 변경 관리 프로세스
- 백업/복구 절차
- 보안 체크리스트
```

### 전략 수립

**인프라 로드맵**
```
현재 상태 분석
    v
문제점 파악
    v
개선 방안 수립
    v
우선순위 결정
    v
실행 계획
```

**비용 최적화**
```
- 리소스 사용률 분석
- 불필요한 리소스 제거
- 예약 인스턴스 활용
- 스팟 인스턴스 활용
- 자동 스케일링
```

### 고급 기술

**Kubernetes 기초**
```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

**Terraform**
```hcl
# main.tf
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.medium"
  
  tags = {
    Name = "web-server"
  }
}
```


[⬆ 목차로 돌아가기](#목차)

---

## 6. 자격증 가이드

🟡 아래 응시료는 공식 가격 페이지와 대조하지 않은 값이며 지역·시점에 따라 다릅니다. CompTIA·Red Hat은 교육업체가 더 높은 값을 안내하므로 신청 전에 발급 기관에서 확인합니다.

### Junior → Mid Level

**Linux+** (CompTIA)
- 난이도: 2/5
- 비용: $300
- 유효기간: 3년
- 추천: Linux 기초 확인용

**LPIC-1** (Linux Professional Institute)
- 난이도: 2/5
- 비용: $200 × 2 (101, 102)
- 유효기간: 5년(갱신·상위 인증 취득 시 연장 가능)
- 추천: 실무 기초 검증

**CompTIA Network+**
- 난이도: 2/5
- 비용: $300
- 유효기간: 3년
- 추천: 네트워킹 기초

### Mid → Senior Level

**RHCSA** (Red Hat Certified System Administrator)
- 난이도: 3/5
- 비용: $400
- 유효기간: 3년
- 추천: 실무 능력 증명

**RHCE** (Red Hat Certified Engineer)
- 난이도: 4/5
- 비용: $400
- 유효기간: 3년
- 추천: 고급 기술 증명

**AWS Solutions Architect Associate**
- 난이도: 3/5
- 비용: $150
- 유효기간: 3년
- 추천: 클라우드 필수

**LPIC-2**
- 난이도: 3/5
- 비용: $200 × 2 (201, 202)
- 유효기간: 5년(갱신·상위 인증 취득 시 연장 가능)
- 추천: Linux 고급

### Senior → Lead Level

**AWS Solutions Architect Professional**
- 난이도: 5/5
- 비용: $300
- 유효기간: 3년
- 추천: 클라우드 전문가

**RHCA** (Red Hat Certified Architect)
- 난이도: 5/5
- 비용: $2,000+
- 유효기간: 3년
- 추천: 전문성 증명

**CCIE** (Cisco Certified Internetwork Expert)
- 난이도: 5/5
- 비용: $1,600 (Lab)
- 유효기간: 3년
- 추천: 네트워크 전문가

[⬆ 목차로 돌아가기](#목차)

---

## 7. 기술 스택 체크리스트

### 필수 (Must Have)

**운영체제**
- [ ] Ubuntu/Debian
- [ ] RHEL 계열(RHEL, Rocky Linux, AlmaLinux)
- [ ] Linux 커널 기초

**네트워킹**
- [ ] TCP/IP
- [ ] DNS
- [ ] 방화벽 (iptables, firewalld)
- [ ] 로드 밸런싱

**서버**
- [ ] Apache
- [ ] Nginx
- [ ] Tomcat (선택)

**데이터베이스**
- [ ] MySQL/MariaDB
- [ ] PostgreSQL (선택)

**스크립팅**
- [ ] Bash
- [ ] Python (기초)

**가상화**
- [ ] VMware ESXi
- [ ] KVM/QEMU

**모니터링**
- [ ] Zabbix 또는 Nagios
- [ ] 로그 분석

**백업**
- [ ] tar, rsync
- [ ] 백업 전략

### 권장 (Should Have)

**클라우드**
- [ ] AWS (EC2, S3, VPC)
- [ ] Azure 또는 GCP (선택)

**자동화**
- [ ] Ansible
- [ ] Shell 스크립팅 고급

**컨테이너**
- [ ] Docker 기초
- [ ] Docker Compose

**보안**
- [ ] SSL/TLS
- [ ] VPN
- [ ] 보안 강화

**고가용성**
- [ ] Keepalived
- [ ] HAProxy
- [ ] 클러스터링

### 선택 (Nice to Have)

**고급 기술**
- [ ] Kubernetes
- [ ] Terraform
- [ ] CI/CD (Jenkins)
- [ ] Python 고급
- [ ] Go (선택)

**전문 분야**
- [ ] 네트워크 전문 (CCNA/CCNP)
- [ ] 보안 전문 (Security+)
- [ ] 클라우드 전문 (AWS Pro)

[⬆ 목차로 돌아가기](#목차)

---

## 8. 학습 자료

### 온라인 강의

**무료**
- Linux Journey (linuxjourney.com)
- YouTube - LearnLinuxTV
- YouTube - NetworkChuck
- AWS Free Tier 실습

**유료**
- Pluralsight (Linux Academy·A Cloud Guru 강의 통합, A Cloud Guru 요금제는 2025-05까지 Pluralsight로 전환)
- Udemy - Linux Administration
- Coursera - System Administration

### 책

**초급**
- "Linux Bible" - Christopher Negus
- "UNIX and Linux System Administration Handbook"

**중급**
- "The Practice of System and Network Administration"
- "Site Reliability Engineering" (Google)

**고급**
- "Systems Performance" - Brendan Gregg
- "TCP/IP Illustrated"

### 실습 환경

**로컬**
```
VirtualBox + Ubuntu VM (무료)
VMware Workstation (라이선스 정책 확인 필요)
```

**클라우드**
```
AWS Free Tier (계정 플랜·서비스별 조건 확인 필요; Free Plan은 최대 6개월, 신규 고객 최대 $200 크레딧)
DigitalOcean ($5/month)
Linode ($5/month)
```

**홈랩**
```
중고 서버 구매 (Dell R720 등)
라즈베리 파이 클러스터
미니 PC (Intel NUC)
```

### 커뮤니티

**한국**
- KLDP (kldp.org)
- 생활코딩
- 44BITS
- AWS 한국 사용자 모임

**글로벌**
- Reddit - r/sysadmin, r/linuxadmin
- Server Fault (serverfault.com)
- Linux Questions (linuxquestions.org)

[⬆ 목차로 돌아가기](#목차)

---

## 9. 연봉 가이드

### 한국 (서울 기준, 2026년)

🟡 검증 불가 — 출처 필요: 아래 연봉 범위는 공식 통계 출처가 없는 예시이므로 실제 시장 기준으로 사용하지 않습니다.

| 레벨         | 경력  | 연봉 범위              |
|--------------|-------|------------------------|
| Junior SE    | 0-2년 | 3,000만 - 4,500만원    |
| Mid-level SE | 2-5년 | 4,500만 - 6,500만원    |
| Senior SE    | 5-8년 | 6,500만 - 9,000만원    |
| Lead SE      | 8년+  | 9,000만 - 1억 2천만원+ |

**변수:**
- 회사 규모 (스타트업 vs 대기업)
- 기술 스택 (클라우드, 자동화)
- 자격증
- 영어 능력

### 글로벌 (미국 기준)

| 레벨         | 경력  | 연봉 범위 (USD) |
|--------------|-------|-----------------|
| Junior SE    | 0-2년 | $60k - $80k     |
| Mid-level SE | 2-5년 | $80k - $120k    |
| Senior SE    | 5-8년 | $120k - $160k   |
| Lead SE      | 8년+  | $160k - $220k+  |

[⬆ 목차로 돌아가기](#목차)

---

## 10. 커리어 전환 옵션

### SE에서 다른 역할로

```
SE → DevOps Engineer
    - 자동화 관심
    - 개발 능력 추가
    - CI/CD 경험

SE → Cloud Engineer
    - AWS/Azure/GCP 전문
    - 클라우드 아키텍처
    - 비용 최적화

SE → Security Engineer
    - 보안 전문화
    - 침투 테스트
    - 보안 감사

SE → Network Engineer
    - 네트워킹 전문화
    - CCNA/CCNP
    - SDN, NFV

SE → SRE
    - 개발 능력 강화
    - 자동화 고도화
    - SLA 관리

SE → IT Manager
    - 팀 관리
    - 프로젝트 관리
    - 예산 관리
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. 실무 프로젝트 아이디어

### Junior Level

1. **홈랩 구축**
   - VirtualBox에 3대 서버 구성
   - 웹 서버, DB 서버, 백업 서버
   - 네트워크 설정 및 방화벽

2. **자동 백업 시스템**
   - Bash 스크립트 작성
   - cron 스케줄링
   - 이메일 알림

3. **모니터링 대시보드**
   - Zabbix 설치
   - 서버 모니터링 설정
   - 알림 규칙 설정

### Mid Level

1. **HA 웹 서비스**
   - Keepalived + HAProxy
   - 2대 웹 서버
   - 자동 failover

2. **AWS 3-Tier 아키텍처**
   - VPC 설계
   - ELB + EC2 + RDS
   - Auto Scaling

3. **Ansible 자동화**
   - 100대 서버 설정 자동화
   - 롤링 업데이트
   - 설정 관리

### Senior Level

1. **DR 시스템 구축**
   - 멀티 리전 구성
   - 자동 백업 및 복제
   - 복구 절차 문서화

2. **컨테이너 플랫폼**
   - Docker Swarm 또는 Kubernetes
   - CI/CD 파이프라인
   - 모니터링 통합

3. **인프라 코드화**
   - Terraform으로 전체 인프라 관리
   - GitOps 워크플로
   - 자동 배포

[⬆ 목차로 돌아가기](#목차)

---

## 12. 성공을 위한 팁

### 학습 전략

1. **실습 중심**
   - 이론 20% : 실습 80%
   - 매일 최소 1시간 실습
   - 실패를 두려워하지 말기

2. **문서화 습관**
   - 배운 내용 정리
   - 트러블슈팅 기록
   - 개인 위키 운영

3. **커뮤니티 참여**
   - 질문하고 답변하기
   - 오픈소스 기여
   - 블로그 운영

### 면접 준비

**기술 면접 주제**
```
- Linux 기본 명령어
- 네트워킹 (TCP/IP, DNS)
- 트러블슈팅 경험
- 백업/복구 전략
- 보안 베스트 프랙티스
- 클라우드 경험
- 자동화 경험
```

**예상 질문**
```
1. 서버가 느려졌을 때 어떻게 진단하나요?
2. 백업 전략을 설명해주세요.
3. HA 구성 경험이 있나요?
4. 가장 어려웠던 장애 경험은?
5. 자동화 경험이 있나요?
```

### 지속적 성장

**매일**
- 새로운 명령어 1개 학습
- 기술 블로그 1개 읽기
- 실습 1시간

**매주**
- 새로운 기술 1개 학습
- 개인 프로젝트 진행
- 커뮤니티 참여

**매월**
- 학습 내용 정리
- 포트폴리오 업데이트
- 자격증 준비

**매년**
- 자격증 1개 취득
- 컨퍼런스 참석
- 커리어 목표 재설정

[⬆ 목차로 돌아가기](#목차)

---

## 문서 변경 이력

| 버전 | 날짜       | 변경 내용 |
|------|------------|-----------|
| 1.0  | 2026-01-29 | 초기 작성 |

---

**문서 관리자:** system engineering Team  
**피드백:** siasia.linux@gmail.com  
**다음 리뷰:** 2026-04-29


---

## 참고 자료

- roadmap.sh DevOps: [roadmap.sh/devops](https://roadmap.sh/devops) — ★★☆☆☆
- virt-install man page (`--osinfo`, OS 감지 실패 시 동작): [github.com/virt-manager](https://github.com/virt-manager/virt-manager/blob/main/man/virt-install.rst) — ★★★☆☆
- MySQL 8.4 Using Option Files (주석은 `#`·`;`): [dev.mysql.com](https://dev.mysql.com/doc/refman/8.4/en/option-files.html) — ★★★☆☆
- Ubuntu Server nginx 설정(기본 문서 루트 `/var/www/html`): [ubuntu.com/server/docs](https://ubuntu.com/server/docs/how-to/web-services/configure-nginx/) — ★★★☆☆ (확인일 2026-11-16)
- Linux kernel IP sysctl(`ip_local_port_range`·`ip_local_reserved_ports`): [docs.kernel.org](https://docs.kernel.org/networking/ip-sysctl.html) — ★★★☆☆ (확인일 2026-11-16)
- AWS CLI 설치: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) — ★★★☆☆ (확인일 2026-11-16)
- CentOS Linux 지원 종료(CentOS Linux 7, 2024-06-30): [blog.centos.org](https://blog.centos.org/2023/04/end-dates-are-coming-for-centos-stream-8-and-centos-linux-7/) — ★★★☆☆
- A Cloud Guru 요금제 Pluralsight 전환 안내: [pluralsight.com](https://www.pluralsight.com/resources/blog/cloud/new-pluralsight-cloud-plan-overview) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-03-25

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
