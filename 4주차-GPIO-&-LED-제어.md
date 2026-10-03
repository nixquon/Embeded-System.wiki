GPIO 출력 제어를 하고 LED 회로를 구성하여 LED 점등을 제어한다.
## 회로 구성
 1. GPIO 17(11번 핀)과 GND(9번 핀)를 각각 브레드보드 5번괴 9번에 연결
 1. B5에서 B8로 330K옴 저항을 연결
 1. E8에 LED의 애노드가(+), E9 회로에 LED의 캐소드(-)가 가도록 점프선을 통해 LED 연결

<img width="400" src="https://github.com/user-attachments/assets/91413782-5c96-4eca-a137-a05844a45c46" />

정리하면 다음과 같다.
 GPIO 17 -> 330K옴 저항 -> LED 애노드 -> LED 캐소드 -> - 회로 -> GND
## GPIO 제어 코드 및 결과
### 
### 1. on/off
### 2. blink
### 3. 상태 패턴
### 4. PWM LED
