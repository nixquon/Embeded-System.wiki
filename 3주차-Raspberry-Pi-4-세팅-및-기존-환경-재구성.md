[1주차](https://github.com/nixquon/Embeded-System/wiki/1%EC%A3%BC%EC%B0%A8-Raspberry-Pi-4-%C2%B7-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95), [2주차](https://github.com/nixquon/Embeded-System/wiki/2%EC%A3%BC%EC%B0%A8-%EC%9B%90%EA%B2%A9%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD)에 Rasberry Pi 3를 통해 실습 하였던 것을 Rasberry Pi 4에 맞게 다시 구성하고 환경을 옮김

## OS 세팅
[1주차](https://github.com/nixquon/Embeded-System/wiki/1%EC%A3%BC%EC%B0%A8-Raspberry-Pi-4-%C2%B7-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95#1-os-%EC%84%B8%ED%8C%85) 내용과 유사하면 공통점, 차이점을 정리하면 아래와 같다.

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



