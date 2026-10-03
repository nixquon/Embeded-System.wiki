GPIO 출력 제어를 하고 LED 회로를 구성하여 LED 점등을 제어한다.
## 회로 구성
 1. GPIO 17(11번 핀)과 GND(9번 핀)를 각각 브레드보드 5번괴 9번에 연결
 1. B5에서 B8로 330K옴 저항을 연결
 1. E8에 LED의 애노드가(+), E9 회로에 LED의 캐소드(-)가 가도록 점프선을 통해 LED 연결


_수-수 케이블이 없는 관계로 브래드 보드의 +, - 회로는 건너 뜀_

<img width="400" src="https://github.com/user-attachments/assets/91413782-5c96-4eca-a137-a05844a45c46" />
<img width="300" src="https://github.com/user-attachments/assets/be1137a0-40db-4121-a124-7012616cf665" />

정리하면 다음과 같다.
 GPIO 17 -> 330K옴 저항 -> LED 애노드 -> LED 캐소드 -> - 회로 -> GND

### 저항 선택
빨간색 LED의 순방향 정격 전압은 평균 2V, 순방향 최대 정격 전류는 20mA(지속 기준)이다.<br>
라즈베리파이의 GPIO는 최대 3.3V 출력을 내기에 최소한 아래 저항 값 이상의 저항이 필요하다.<br>
(3.3V-2V)/20mA = 65Ω

본 환경에서는 330Ω 을 사용해 최대 약 3.9mA의 전류를 공급 할 것 이다.

## GPIO 제어 코드 및 결과
### 0. 환경 세팅 및 확인
```bash
cd ~/projects/week03
python3 --version
python3 -c "from importlib.metadata import version; print(version('gpiozero'))"
```
 * Python 3.13.5
 * gpiozero 2.0.1


### 1. on/off
```python
from gpiozero import LED
from time import sleep

led = LED(17)

try:
    led.on()
    sleep(2)
finally:
    led.off()
    led.close()
```
### 2. blink
```python
from gpiozero import LED
from signal import pause
from time import sleep

led = LED(17)

try:
    for i in range(5):
        led.on()
        sleep(1.0)
        led.off()
        sleep(1.0)
        print(i + 1)
finally:
    led.off()
    led.close()
```
gpiozero에는 `blink(on_time=1, off_time=1, n=None, background=True)`가 있어 아래와 같이 대체 가능하다. 
```python
from gpiozero import LED
from signal import pause
from time import sleep

led = LED(17)

led.blink(on_time = 1.0, off_time = 1.0)

try:
    pause()
finally:
    led.off()
    led.close()


```
### 3. 상태 패턴
### 4. PWM LED

