https://github.com/nixquon/Embeded-System/tree/main/week03<br>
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
### 3. 점멸 패턴
다음 3개의 점멸 패턴을 예측하고 실제로 구현하여 확인한다.
 * 1.0s / 1.0s · 5회
 * 0.2s / 0.8s · 10회
 * (0.1s / 0.1s) × 3, 이후 1.5s 휴지
#### 예측
<img width="708" src="https://github.com/user-attachments/assets/ccb41e2c-5fba-4a87-991c-e4a702fefa17" />

#### 확인
```python
from gpiozero import LED
from time import sleep

led = LED(17)

def normalBlink():
    led.blink(on_time = 1.0, off_time = 1.0, n = 5)

def unbalancedBlink():
    led.blink(on_time = 0.2, off_time = 0.8, n = 10)

def warningBlink():
    while True:
        led.blink(on_time = 0.1, off_time = 0.1, n = 3)
        sleep(1.5)

try:
    normalBlink()
    sleep(10)
    unbalancedBlink()
    sleep(10)
    warningBlink()
finally:
    led.off()
    led.close()
```
https://github.com/user-attachments/assets/f40eada3-c89b-435a-9731-1ea319ca6084

### 4. PWM LED
```python
from gpiozero import PWMLED
from time import sleep

led = PWMLED(17)

try:
    for value in [0.0, 0.25, 0.5, 0.75, 1.0]:
        led.value = value
        print(f"duty={value:.2f}")
        sleep(2)
    led.pulse(fade_in_time=1, fade_out_time=1)
    sleep(6)
finally:
    led.close()
```
https://github.com/user-attachments/assets/a8f8b10e-b29b-4643-9c2a-91ba9aa78343
