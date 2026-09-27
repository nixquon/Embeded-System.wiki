[1주차](https://github.com/nixquon/Embeded-System/wiki/1%EC%A3%BC%EC%B0%A8-Raspberry-Pi-4-%C2%B7-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95), [2주차](https://github.com/nixquon/Embeded-System/wiki/2%EC%A3%BC%EC%B0%A8-%EC%9B%90%EA%B2%A9%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD)에 Rasberry Pi 3를 통해 실습 하였던 것을 Rasberry Pi 4에 맞게 다시 구성하고 환경을 옮김

순서는 다음과 같다
 * OS 세팅
 * 부팅 및 SSH 접속
   * 노트북 연결환경 구성
 * Remote SSH
 * 원격 저장소 git clone
 * 파일 수정 및 실행
   * Python 가상 환경 설정 및 실행
 * 원격 저장소 push


## OS 세팅
[1주차](https://github.com/nixquon/Embeded-System/wiki/1%EC%A3%BC%EC%B0%A8-Raspberry-Pi-4-%C2%B7-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95#1-os-%EC%84%B8%ED%8C%85) 내용과 유사하며 공통점, 차이점을 정리하면 아래와 같다.

공통점
 * 가정 내 WI-FI를 기본적으로 설정
 안정적인 가정 WI-FI를 통해 먼저 환경을 구축하고 추후 노트북의 모바일 핫스팟을 설정
 * 사용자 명: user
차이점
 * 호스트 명: rpi4-js10122


## 부팅 및 SSH 접속
<img width="566" src="https://github.com/user-attachments/assets/8a1476b5-5fc9-4392-9705-b0c99bfe2ff3" />
<img width="731" src="https://github.com/user-attachments/assets/94b7b96b-63cc-403a-b32d-13adc3494574" />

 * 부팅 이후 Ping 테스트 및 WI-FI 관리 페이지에서 rpi4-js10122 접속 확인 및 IP 확인
<br>

<img width="818" src="https://github.com/user-attachments/assets/11db96f5-6adf-49af-8945-ca3a38877135" />

 * WI-FI 관리 페이지에서 DHCP 수동 IP 할당 및 포트포워딩 설정<br>
 추후 외부 네트워크에서 원격으로 접속하기 위해 공유기의 63210 포트를 172.30.1.87:22로 포트포워딩함
<br>

<img width="300" src="https://github.com/user-attachments/assets/ca20ce16-166a-45c8-82b1-4068a67167ec" />

 * SSH 별칭(alias) 설정<br>
 `user@14.37.xxx.xxx:63210`
<br>

<img width="935" src="https://github.com/user-attachments/assets/3fcc212b-4e1a-48cc-96e6-0ec161cc5653" />

 * SSH 접속 및 확인<br>
 무선랜 IP : 172.30.1.87로 기존 확인한 IP와 동일
<br>

### 노트북 연결 환경 구성

 * 노트북 모바일 핫스팟 활성화


```bash
nmcli device status
sudo nmcli device wifi list ifname wlan0
sudo nmcli device wifi connect "BOOK-MBS2UB3NM2 5223" password "password" ifname wlan0
```
 * `nmcli device status`를 통해 네트워크 장치 확인 <br>wlan0를 통해 노트북 연결 예정
 * `sudo nmcli device wifi list ifname wlan0`를 통해 근처의 AP 확인<br>연결 대상인 `BOOK-MBS2UB3NM2 5223`가 정상적으로 나옴
 * 현재 SSH 연결은 wlan0를 통해 구성되어 있으므로 `nmcli --ask device wifi connect`를 사용할 경우 SSH 연결이 먼저 끊겨서 정상적으로 연결 불가능


<img width="939" alt="image" src="https://github.com/user-attachments/assets/3fcf555a-a554-4d59-8801-2ccc724d6892" />

 * 이후 SSH 연결이 끊기고 노트북에서 IP 할당이 된 것을 확인

 * `ssh user@192.168.137.43`<br>해당 IP로 SSH 접속



```bash
nmcli connection show
nmcli connection show "BOOK-MBS2UB3NM2 5223"
sudo nmcli connection modify "BOOK-MBS2UB3NM2 5223" ipv4.addresses 192.168.137.43/24
sudo nmcli connection modify "BOOK-MBS2UB3NM2 5223" ipv4.gateway 192.168.137.1
nmcli connection modify "BOOK-MBS2UB3NM2 5223" ipv4.method manual
```
고정 IP 설정
 * `nmcli connection show`<br>연결명을 확인<br><img width="825" src="https://github.com/user-attachments/assets/caabdc64-b2c0-430f-89d5-acecd2b2d19a" />
 * `nmcli connection show "BOOK-MBS2UB3NM2 5223"`<br>현재 구성된 ip와 gateway 확인<br><img width="835" src="https://github.com/user-attachments/assets/9268b799-ba73-496e-b6aa-45404675c11c" />
 * `sudo nmcli connection modify "BOOK-MBS2UB3NM2 5223" ipv4.addresses 192.168.137.43/24`, `sudo nmcli connection modify "BOOK-MBS2UB3NM2 5223" ipv4.gateway 192.168.137.1`<br>ip와 gateway 설정
 * `nmcli connection modify "BOOK-MBS2UB3NM2 5223" ipv4.method manual`<br>`ip.method`를 `auto`에서 `manual`로 바꿈으로써 고정 IP 설정


<img width="300" src="https://github.com/user-attachments/assets/0b275009-5bb7-4f66-89b0-3e70b9d056a8" />

 * SSH 별칭(alias) 설정<br>
 `user@192.168.137.43:22`

## Remote SSH
자세한 내용은 [2주차](https://github.com/nixquon/Embeded-System/wiki/2%EC%A3%BC%EC%B0%A8-%EC%9B%90%EA%B2%A9%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD#remote-ssh) 참고

위에서 설정한 별칭 `rpi4-js10122_mobile`로 Remote SSH 접속 및 세팅

<img width="1121" src="https://github.com/user-attachments/assets/aaf3e3f0-cb2c-460b-93b2-acf3fc7d8eb3" />

세팅 이후 VS code 작업 디렉터리 및 터미널 디렉터리를 `/home/user`로 설정

## 원격 저장소 git clone
[2주차](https://github.com/nixquon/Embeded-System/wiki/2%EC%A3%BC%EC%B0%A8-%EC%9B%90%EA%B2%A9%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD#3-git-github-%EC%84%B8%ED%8C%85)에서 작업하고 push한 리포지토리를 clone힘

```bash
git clone "https://github.com/nixquon/Embeded-System.git"
```
<img width="619" alt="image" src="https://github.com/user-attachments/assets/15c8221d-b7c8-409f-9e68-c3270627ee4f" />
<img width="300" src="https://github.com/user-attachments/assets/b4ff0372-7e02-437a-8ecd-773a00335681" />

## 파일 수정 및 실행
`/home/user/Embeded-System` 디렉터리명을 `projects`로 변경
VS code 작업 디렉터리를 `/home/user/projects`로 설정

주요 변경 사항
 * `projects/week02/system_info.py` 생성
 * `projects/week02/remote-check.py` 삭제
 * `projects/week02/remote_check.py` 생성
 * `projects/week02/.gitignore` 생성
 * `projects/requirements.txt` 삭제

`system_info.py`와 `remote-check.py`의 코드 및 실행 결과는 다음과 같음

```python
## system_info.py
import platform
import socket
from datetime import datetime

print("호스트:", socket.gethostname())
print("운영체제:", platform.system())
print("CPU:", platform.machine())
print("시간:", datetime.now().isoformat(timespec="seconds"))
```
<img width="415" src="https://github.com/user-attachments/assets/47bd59f0-5eb0-4345-a740-bccdfd85543f" />

```python
## remote_check.py
import platform
import socket
import sys
from datetime import datetime
from pathlib import Path

print("Host:", socket.gethostname())
print("OS:", platform.system())
print("CPU:", platform.machine())
print("Project:", Path.cwd())
print("File:", Path(__file__).resolve())
print("Python:", sys.executable)
print("Virtual environment:", sys.prefix != sys.base_prefix)
print("Time:", datetime.now().isoformat(timespec="seconds"))
```
<img width="474" src="https://github.com/user-attachments/assets/974e3f49-f2ee-44cb-98fd-0ae01f473421" />


### Python 가상 환경 설정 및 실행
```bash
cd week02
python3 -m venv .venv
source .venv/bin/activate
pip freeze > requirements.txt

python remote_check.py

deactivate
```
<img width="553" src="https://github.com/user-attachments/assets/1f016e6b-df34-4914-a36d-f3d90340089a" />

가상 환경을 실행 하지 않았을 경우와 실행 하였을 경우의 `remote_check.py` 출력 결과가 상이

## 원격 저장소 push
추후 리포지토리 관리를 위해 `week02`가 아닌 `projects` 디렉터리를 git으로 관리 하고 push 함<br>
VS code 환경에서는 확장으로 Github 로그인 및 인증이 되므로 GitHub CLI(gh)는 별도로 이용하지 않음

```bash
git config user.name "nixquon"
git config user.email "nixquon@gmail.com"
git remote -v
```
 * 해당 리포지토리는 clone 되었으므로 `user.name`, `user.email`만 설정하고 별도로 `git remote add`를 하지않음<br>
`git remote -v`를 통해 확인만 함


```bash
git status
git add -A
git diff --cached
git commit -m "week 3 pi4 config"
```
 * 변경사항 스테이징 영역 추가 후 커밋

```bash
git push -u origin main
git rev-parse HEAD
git ls-remote origin refs/heads/main
```
 * push 후 commit 해시 비교<br>
<img width="523" src="https://github.com/user-attachments/assets/9d0c8169-3c01-44b9-9f15-ed9f63a3e4fc" /><br>
[github Commit a32e061](https://github.com/nixquon/Embeded-System/commit/a32e061d329465bb97ce6ebf5fd24288c512b619)

## 환경 설정 결과 정리
 * Host - rpi4-js10122
 * User - user
 * SSH alias - rpi4-js10122_home
   * IP - 14.37.X.X:63210(가정 내 wifi 기준)
 * SSH alias - rpi4-js10122_mobile
   * IP - 192.168.137.43(노트북 핫스팟 기준)
 * Remote Repository - [[https://github.com/nixquon/Embeded-System]]
 

