https://github.com/nixquon/Embeded-System/tree/main/week06 <br>
GPIO 입력을 제어하고 스위치 회로를 구성한다.
# 회로구성
<img width="400" src="https://github.com/user-attachments/assets/9800dbb8-395a-4da6-80fb-7dae980e66d8" />
<img width="320" src="https://github.com/user-attachments/assets/aa5789c6-ced1-4406-aab4-1accef08474b" />

LED는 4주차와 동일

버튼은 GPIO 내부 풀업을 이용해 구현


<img width="200" src="https://github.com/user-attachments/assets/b8ad403f-60c2-4256-b44f-fb2ea41e4763" />
<img width="400" src="https://github.com/user-attachments/assets/fb729811-6fa8-416e-b5bf-6a4fade0c605" />

_(좌) 교육자료 / (우) gpiozero 라이브러리 공식문서_<br>
시작에 앞서 별첨해보자면, 이번 주차 교육 자료에는 버튼의 핀 연결이 잘못 설명되어 있다.<br>
교육 자료에는 좌/우 쪽이 기본적으로 연결되어 있는 핀이라 설명되어 있으나 이는 회로도 상에서 주로 그리 표현되는 것(최상단 회로도 참고)일 뿐, 실제로는 위/아래 쪽이 서로 연결된 핀이다.<br>
본 실습에서는 착오가 없도록 크로스 연결을 하여 사용한다.



## 풀업 / 풀다운
입력 단을 전원(3.3V)와 저항으로 연결하고 스위치를 통해 GND로 연결하면 입력 단은 **풀업**,<br>
반대로 입력 단을 GND와 저항으로 연결하고 스위치를 통해 전원(3.3V)로 연결하면 입력 단은 **풀 다운** 상태고 이 때 저항을 각각 풀업 /풀다운 저항이라 한다.

이런 풀업/풀다운을 하지 않을 경우 입력 단은 기본 상태가 명확하지 않는 플로팅 상태가 되어, 노이즈 등의 영향을 쉽게 받는다.<br>
따라서 풀업/풀다운은 중요하며, 주로 저항 선택 등의 이유로 풀업이 선호된다.

본 실습에서는 라즈베리파이의 내부 저항과 라이브러리 설정을 통해 내부 풀업이 구현되고, 충분한 저항(10kΩ)이 없기에 물리적으로 구성하지 않는다.

# 실습
## 플로팅
```python
from gpiozero import Button
from time import sleep

button = Button(27, pull_up = None)

try:
    while True:
        if button.is_pressed:
            print("PRESSED")
        else:
            print("RELEASED")

        sleep(0.1)
finally:
    button.close()
```

https://github.com/user-attachments/assets/64253e82-3f6a-4407-acd8-33c5d2bbd059

외부 노이즈에 의해 입력 값이 변하는 모습을 식별 가능

## 버튼 입력 대기
```python
from gpiozero import Button

button = Button(27)  # 내부 풀업이 기본값

print("버튼을 누르세요.")
button.wait_for_press() # 입력 대기

print("버튼이 눌렸습니다.")
button.close()
```

## 폴링
```python
from gpiozero import Button
from time import sleep

button = Button(27)

try:
    while True:
        if button.is_pressed:
            print("PRESSED")
        else:
            print("RELEASED")

        sleep(0.1)
finally:
    button.close()
```

## 이벤트 및 LED 제어
```python
from gpiozero import Button
from signal import pause

button = Button(27)

def pressed():
    print("버튼을 눌렀습니다.")

button.when_pressed = pressed #이벤트 등록
try:
    pause()
finally:
    button.close()
```
버튼을 누르면 LED 전원이 켜지고 때면 꺼지는 코드

토글 방식으로 구현도 가능하다.


```python
from gpiozero import Button, LED
from signal import pause

button = Button(27)
led = LED(17)

def toggle_led():
    led.toggle()
    state = "ON" if led.is_lit else "OFF"
    print(f"LED={state}")

button.when_pressed = toggle_led

try:
    pause() 
finally:
    led.off()
    button.close()
    led.close()
```
https://github.com/user-attachments/assets/352c60f5-e676-4fc7-a158-b723c7e36bc7

토글 방식에서 바운싱 현상을 잘 관측할 수 있다.



## 바운싱 제어
```python
from gpiozero import Button
from signal import pause

button = Button(27, pull_up=True,
    bounce_time=0.1
)

count = 0  # 눌림 횟수 카운트

def count_press():    
    global count
    count += 1
    print(f"count={count}")

button.when_pressed = count_press
try:
    pause()
finally:
    button.close()
```
https://github.com/user-attachments/assets/6b390183-092f-4f50-901d-94ef7dbb7dc4

`bounce_time` 매개변수를 통해 바운싱을 제어하자 위와 같은 현상은 일어 나지 않음<br>
그러나 0.1초 이내의 빠른 입력은 받지 못함

## 홀드
```python
from gpiozero import Button
from signal import pause
button = Button(27, bounce_time=0.1,
    hold_time=2.0
)
def pressed():
    print("짧게 누름")
def held():
    print("2초 이상 누름")

button.when_pressed = pressed # 누르기 시작
button.when_held = held 
try:
    pause()
finally:
    button.close()
```
`when_pressed`는 누르기 시작할 때 발생하는 이벤트이므로 짧게 눌렀을 때 뿐 아니라 길게 누를 때도 발생<br>
`when_held`는 버튼을 누르고 있는 시간이 설정한 `hold_time`(2초)이 경과하자 발생<br>
만약 짧게 누를 때 와 길게 누를 때 동작을 달리 하고자 한다면 짧은 입력 동작은 `when_released`에서 처리하되, `when_pressed`이후 `when_held`의 발생 여부를 확인하여야 할 것 이다.