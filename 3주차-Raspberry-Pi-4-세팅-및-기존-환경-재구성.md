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