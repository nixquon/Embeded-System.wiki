
## 실습 전 기본 개념
### 1. Raspberry Pi 4
Raspberry Pi는 싱글보드 컴퓨터로 Linux·Python 개발 환경을 제공한다. GPIO를 통해 센서·LED·모터·통신 모듈를 연결할 수 있으면서도 마이크로컨트롤러와 대비되게 웹 서버 · DB · Git · AI도 구동 가능하다.
#### 1.1. 하드웨어
 * SoC<br>
 CPU, GPU, 메모리 컨트롤러가 단일로 통합된 칩
 * microSD<br>
 Raspberry Pi의 주요 저장장치
 운영체제, 프로그램, 사용자 파일 등이 저장 됨
 * GPIO<br>	
 <br><img width="800px" src=https://www.raspberrypi.com/documentation/computers/images/GPIO-Pinout-Diagram-2.png /><br>
 <br><img width="800px" src=https://www.raspberrypi.com/documentation/computers/images/GPIO.png /><br>
 40핀 헤더로 구성되며 40핀 중 26핀 범용 입/출력 지원
 입/출력 범위는 0V ~ 3.3V
 
#### 1.2. OS
 * Raspberry Pi OS
  * Raspberry Pi Desktop<br>
    GUI(Desktop)이 제공되는 OS
  * Raspberry Pi Lite<br>
    GUI(Desktop) 환경이 제공되지 않고 CLI를 통해 사용
 * 그 외 Ubuntu 등의 OS

#### 1.3. 부팅 과정
 1. 전원 공급
 1. EEOROM 부트로더<br>
    저장장치 탐색
 1. microSD boot 파티션<br>
    부팅 파일 읽기
 1. Linux 커널
 1. 장치 드라이버<br>
    장치 활성화
 1. systemd 서비스<br>
    서비스 및 데몬 시작
 1. 로그인, 데스크톱 or 터미널 환경 실행

## 실습
Raspberry Pi 4 미보유로 인해 보유중인 Raspberry Pi 3 Model B Vi.2로 대체
### 1. OS 세팅
 [Raspberry Pi OS 공식 페이지](https://www.raspberrypi.com/software/)에서 Raspberry Pi Imager 설치
 Raspberry Pi Imager 통한 OS 세팅

 1. Raspberry Pi 기기 설정
    <br><img width="682px" src=https://github.com/user-attachments/assets/e1d199e6-c7db-4ca4-bf56-06ea1736ff94 /><br>
    Raspberry Pi 3 선택

 1. 운영체계 선택
    <br><img width="682px" src=https://github.com/user-attachments/assets/34973b47-808e-4bb7-bddf-295f04a1fcab /><br>
    Raspberry Pi OS (64-bit) 선택

 1. 저장장치 선택
    <br><img width="682px" src=https://github.com/user-attachments/assets/c8971fcc-8caf-4760-bc2d-24674554ef6c /><br>
    준비한 micro SD 선택

 1. 호스트 이름 설정
    <br><img width="682px" src=https://github.com/user-attachments/assets/06f97354-cd75-4217-94c2-202b86dfe309 /><br>
    'rpi-team01'으로 설정

 1. 지역 설정
    <br><img width="682px" src=https://github.com/user-attachments/assets/dccca1f1-0465-426a-a682-d4d81abc9a8e /><br>

 1. 사용자계정 설정
    <br><img width="682px" src=https://github.com/user-attachments/assets/5feae6a1-dc0f-4aca-acfb-f4357e29bc22 /><br>
    user 계정 생성

 1. WI-FI 설정
    <br><img width="682px" src=https://github.com/user-attachments/assets/815640c3-eb33-4210-a5f9-38c4addf60c0 /><br>
    Raspberry Pi 3은 5GHz 대역을 인식 못할 가능성이 커 2.4GHz 와이파이 설정

 1. SSH 설정
    <br><img width="682px" src=https://github.com/user-attachments/assets/beaadf86-87a9-439c-9f00-25a9b0aef3f3 /><br>

 1. OS 설치
    <br><img width="682px" src=https://github.com/user-attachments/assets/cd3745b4-bd35-45d1-b00d-b686f426d476 /><br>
    준비한 micro SD에 OS 이미지 기록


### 2. 부팅
 주변 장비(키보드, 마우스) 부족으로 인한 주요 내용은 SSH 접속으로 진행
 * WI-FI 접속 및 Desktop 로드 확인
 <br><img width="1057" alt="image" src="https://github.com/user-attachments/assets/1470f9fc-45a9-4845-9e8c-17ad1f02ca58" /><br>
 <br><img width="900" src="https://github.com/user-attachments/assets/6478961e-a70e-4d1f-b4b7-2e9e1715e2c6" /><br>
--- 

SSH 접속 후 시스템 확인

```
# 장치 이름과 IP 주소
hostname
hostname -I
```
 * 장치 이름, IP 주소 확인
<br><img width="300" alt="image" src="https://github.com/user-attachments/assets/bb55a8bd-3207-4817-a3c2-b4f67e26d778" /><br>


```
# 운영체제와 커널
cat /etc/os-release
uname -a
```
 * 운영체제, 커널 확인
<br><img width="500" alt="image" src="https://github.com/user-attachments/assets/e0b029de-cc62-460d-a651-13c4fa6cd364" /><br>


```
# CPU, 메모리, 저장공간
lscpu
free -h
df -h
```
 * CPU, 메모리, 저장공간 확인
<br><img width="350" alt="image" src="https://github.com/user-attachments/assets/34347dc0-1a64-4623-a12c-5c14d9326968" /><br>
_(이하생략)_
<br><img width="700" alt="image" src="https://github.com/user-attachments/assets/601ea8b0-aa0f-4d49-947d-705f28d330fb" /><br>


```
# 날짜와 시간
timedatectl status
```
 * 날짜와 시간 확인
<br><img width="400" alt="image" src="https://github.com/user-attachments/assets/b800dfe1-ef7d-45b5-9641-91063bbc0848" /><br>


```
# Python
python3 --version
```
 * Python 버전 확인
<br><img width="300" alt="image" src="https://github.com/user-attachments/assets/79261f4c-20d6-4c13-b153-c89ed293892c" /><br>


---
### 3. Python 파일 생성 및 실행
 * 'user/source' 폴더 생성 및 이동
```
mkdir Source
cd Source
```
 * Vim / nano 등 텍스트 에디터를 통해 다음 내용의 'First Python.py' 파일 생성, 이후 실행
```
# hello.py
from datetime import datetime
import platform
import socket

print("Hello, Raspberry Pi!")
print("Host:", socket.gethostname())
print("Python:", platform.python_version())
print("Time:", datetime.now())
```
```
# 실행
python3 hello.py
```
* 결과
<br><img width="400" alt="image" src="https://github.com/user-attachments/assets/0b38a56a-388a-4dc6-8427-fdfed4b47540" /><br>

### 4. 패키지 목록 갱신 및 업그레이드
```
# 패키지 목록 갱신과 업그레이드
sudo apt update
sudo apt upgrade
```
 * 패키지 목록 갱신 및 268개 패키지 업그레이드(업그레이드 결과 생략)
<br><img width="670" alt="image" src="https://github.com/user-attachments/assets/51c6c30e-38d8-4c40-9b34-04c86f9a8e1e" /><br>
 
### 5. 전원 분리
```
sudo shutdown -h now
```
 * shutdown 명령 이후 활동 LED 소등 확인 후 전원 분리

