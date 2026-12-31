# W1M2 - 가상 리눅스에 MySQL 설치

## VM 환경과 네트워크

macOS에서 UTM으로 Ubuntu Server 26.04.1 LTS(ARM64)를 설치하고 OpenSSH로 접속했다.

- CPU 2개, 메모리 1.6GiB
- 가상 디스크 20GB 중 루트 파일시스템은 9.8G, 사용 가능 공간은 3.6G
- VM 주소: 192.168.64.2/24 (동적 할당)

VM에서 apt로 패키지를 내려받고 맥에서 VM에 직접 접속할 수 있도록 UTM의 공유 네트워크를 선택했다. 별도 포트포워딩 없이 SSH는 22번, MySQL은 3306번 포트로 접속했다.

## MySQL 설치와 설정

VM에서 설치한 MySQL 버전은 8.4.13-0ubuntu0.26.04.1이다.

```bash
sudo apt update
sudo apt install mysql-server
mysql --version
systemctl status mysql
sudo mysql_secure_installation
```

익명 사용자와 테스트 DB를 제거하고 root의 원격 로그인을 금지했다. VM에서 sudo mysql로 접속해 softeer DB와 실습 계정을 만들었다. SSH 연결 정보에서 확인한 맥의 주소로 접속을 제한하고, softeer에만 권한을 부여했다.

```sql
CREATE DATABASE softeer;
GRANT CREATE, REFERENCES, SELECT, INSERT, UPDATE, DELETE
ON softeer.* TO 'softeer_app'@'192.168.64.1';
```

MySQL이 VM 내부에서만 연결을 받도록 설정되어 있어 /etc/mysql/mysql.conf.d/mysqld.cnf의 bind-address를 127.0.0.1에서 192.168.64.2로 변경했다.

```bash
sudo systemctl restart mysql
sudo ss -tlnp | grep mysqld
```

192.168.64.2:3306에서 연결을 기다리는 것을 확인했다. 맥의 MySQL 클라이언트로 먼저 softeer_app 계정의 접속을 확인한 뒤 [주피터 노트북](./W1M2.ipynb)에서 실습했다.

## 겪은 문제와 해결

- 회원 테이블의 설계를 바꾸려고 실습 계정으로 DROP TABLE softeer.member;를 실행했지만 DROP 권한이 없어 오류 1142가 발생했다. 당시 회원 데이터가 없고 주문 테이블도 만들기 전이라, 실습 계정에 권한을 추가하는 대신 VM에서 sudo mysql로 기존 테이블을 삭제한 뒤 주피터에서 다시 만들었다.

