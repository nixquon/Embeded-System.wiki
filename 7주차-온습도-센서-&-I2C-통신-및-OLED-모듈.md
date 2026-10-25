# 회로구성
<img width="400" src="https://github.com/user-attachments/assets/df38da0e-d8a4-4cb6-9bab-c34319b2dab3" />
<img width="380" src="https://github.com/user-attachments/assets/01ae255b-3948-4e16-a857-dccb0e9cfb2e" />

# 온습도 센서 실습
## 라이브러리 구성
```bash 
#가상환경 세팅
python3 -m venv .venv  
source .venv/bin/activate

#라이브러리 설치 
sudo apt install swig
sudo apt install liblgpio-dev
pip install adafruit-circuitpython-dht

#설치 라이브러리 기록
pip freeze > requirements.txt
```
## 온습도 값 읽기
```python3
import board  # CircuitPython의 Raspberry Pi의 핀 지정 모듈
import adafruit_dht  # DHT 센서 드라이버

sensor = adafruit_dht.DHT22(  # 사용할 센서 모델 지정
    board.D17, use_pulseio=False  # BCM 17번, 비트뱅잉 방식
)

temperature = sensor.temperature  # 온도(섭씨) 읽기
humidity = sensor.humidity  # 상대습도(%RH) 읽기

print(f"온도: {temperature:.1f} ℃")  # 소수 첫째 자리로 표시
print(f"습도: {humidity:.1f} %RH")  # 값과 단위를 함께 출력

sensor.exit()  # 정상 실행 경로의 센서 자원 정리
```
<img width="500" src="https://github.com/user-attachments/assets/277e2f3f-ca67-45f0-a866-5e646512ad49" />

## 간격별 읽기
```python3
import time
from datetime import datetime
import board
import adafruit_dht

sensor = adafruit_dht.DHT22(board.D17, use_pulseio=False)

for count in range(1, 11):  # 총 10회
    temperature = sensor.temperature
    humidity = sensor.humidity

    now = datetime.now().strftime("%H:%M:%S")

    print(f"{count:02d} {now} | "  # 순번: 01~10 / 시간 %H:%M:%S
          f"{temperature:.1f} ℃ | "  # 온도 : *.0℃ 
          f"{humidity:.1f} %RH")  # 습도 *.0 %RH
    time.sleep(2.0)  # 2초 대기
```
<img width="500" src="https://github.com/user-attachments/assets/01c7a2f9-40eb-475c-99d4-1e1d4736914f" />

## 예외 처리
```python3
import board
import adafruit_dht

sensor = adafruit_dht.DHT22(
    board.D17, use_pulseio=False
)

success = 0
failure = 0

try:
    t = sensor.temperature
    h = sensor.humidity
    if t is None or h is None:  # 값이 없는지 먼저 검사
        raise ValueError("값 없음")
    if not (-40 <= t <= 80 and 0 <= h <= 100):  # 범위 검사
        raise ValueError("범위 초과")
    success += 1  # 모든 검사를 통과시 성공 집계
    print(f"정상 | {t:.1f} ℃ | {h:.1f} %RH")  # 정상 값 출력
except RuntimeError as error:  # 센서 읽기 오류 처리
    failure += 1  # 실패 횟수 증가
    print(f"재시도 | {error}")  # 에러 메시지 출력
except ValueError as error:  # None 또는 범위 검사 실패
    failure += 1
    print(f"제외 | {error}")  # 정상 값으로 사용하지 않음

sensor.exit()
```
<img width="500" src="https://github.com/user-attachments/assets/6615c29c-6a87-4886-86e9-494d20790dc7" />

## 통합
```python3
import time
from datetime import datetime
import board
import adafruit_dht

sensor = adafruit_dht.DHT22(
    board.D17, use_pulseio=False
)

def reading(success: int, failure: int, cout: int) -> tuple:
    try:
        t = sensor.temperature
        h = sensor.humidity
        if t is None or h is None:  # 값이 없는지 먼저 검사
            raise ValueError("값 없음")
        if not (-40 <= t <= 80 and 0 <= h <= 100):  # 범위 검사
            raise ValueError("범위 초과")
        success += 1  # 모든 검사를 통과한 경우만 성공 집계
        printing(cout, "정상", t, h)
    except RuntimeError as error:  # 센서 읽기 오류 처리
        failure += 1  # 실패 횟수 증가
        printing(cout, "재시도", error = error)
    except ValueError as error:  # None 또는 범위 검사 실패
        failure += 1
        printing(cout, "제외", error = error)
    finally:
        return success, failure

def printing(cout: int, state: str,
             t: float = None, h: float = None,
             error: str = None):
    now = datetime.now().strftime("%H:%M:%S")
    if (state == "정상"):
        print(f"{cout:02d} {now} | "  # 순번: 01~10 / 시간 %H:%M:%S
            f"{state} | " # 상태 출력
            f"{t:.1f} ℃ | "  # 온도 : *.0℃ 
            f"{h:.1f} %RH")  # 습도 *.0 %RH
    else: 
        print(f"{cout:02d} {now} | "  # 순번: 01~10 / 시간 %H:%M:%S
            f"{state} | " # 상태 출력
            f"{error} | ") # 에러 내용 출력

try:
    success = 0
    failure = 0
    cout = 0
    while(True):
        cout += 1
        success, failure = reading(success, failure, cout)
        time.sleep(2.0)
finally:
    sensor.exit()

```
<img width="500" src="https://github.com/user-attachments/assets/c0efd779-d750-4ada-a79e-d3805f3968c0" />

# OLED 모듈 실습
## I2C 활성화 및 주소 확인
```bash
sudo raspi-config 
sudo apt install i2c-tools # 이미 설치되어 있음

ls /dev/i2c-*
i2cdetect
```
<img width="500" src="https://github.com/user-attachments/assets/8ab946b7-3a6d-4346-b124-13acd0577447" /><br>
<img width="500" src="https://github.com/user-attachments/assets/55183414-a084-4a9e-a95f-defc029daa67" /><br>
<img width="500" src="https://github.com/user-attachments/assets/67df9d18-fae8-4d06-a224-b63ee9655811" />
 * OLED 모듈의 주소가 0x3c임을 확인


## 라이브러리 구성
```bash
# 가상환경은 이미 구성되어있으므로 생락
# adafruit-blinka는 adafruit-circuitpython-dht 설치 간 같이 설치 되었기에 생략

pip install adafruit-circuitpython-ssd1306  # OLED 드라이버
pip install pillow  # 이미지·글꼴 처리를 위한 확장 도구

#설치 라이브러리 기록
pip freeze > requirements.txt
```

## OLED 화면 초기화
```python3
import board
import busio # I2C 버스 인터페이스
import adafruit_ssd1306  # OLED 드라이버

i2c = busio.I2C(board.SCL, board.SDA) # 클록·데이터 핀 설정

display = adafruit_ssd1306.SSD1306_I2C( # OLED 객체 생성
    128, 64, i2c, addr=0x3C # 가로·세로 픽셀 수, 버스, 주소
)
display.fill(0) # 메모리의 모든 픽셀을 0으로 지움
display.show() # 버퍼 내용을 실제 OLED로 전송
```

## OLED 문자 출력
```python
import board
import busio
import adafruit_ssd1306
from PIL import Image, ImageDraw, ImageFont # pillow 라이브러리

i2c = busio.I2C(board.SCL, board.SDA) # 클록·데이터 핀 설정

display = adafruit_ssd1306.SSD1306_I2C( # OLED 객체 생성
    128, 64, i2c, addr=0x3C # 가로·세로 픽셀 수, 버스, 주소
)

display.fill(0)  # 이전 화면의 픽셀을 버퍼에서 지움

image = Image.new("1", (display.width, display.height)) # 이미지 버퍼 생성, 단색 모드
draw = ImageDraw.Draw(image)

# 기본 폰트 로드
font = ImageFont.load_default()

draw.text((0, 0), "Embedded System", font=font, fill=255)
draw.text((0, 16), "I2C OLED", font=font, fill=255)
draw.text((0, 32), "Hello!", font=font, fill=255)

display.image(image)

display.show()  # 세 줄을 그린 버퍼를 한 번에 전송
```
<img width="500" src="https://github.com/user-attachments/assets/d3a321ea-d4aa-4eaf-bdd7-1dc1b8b04f60" />

## 온습도 표시
```python3
import board
import busio
import adafruit_ssd1306
from PIL import Image, ImageDraw, ImageFont

i2c = busio.I2C(board.SCL, board.SDA)

display = adafruit_ssd1306.SSD1306_I2C(
    128, 64, i2c, addr=0x3C
)

temperature = 25.4  # 화면 배치를 시험할 가상 온도
humidity = 61.2  # 화면 배치를 시험할 가상 습도

display.fill(0)

image = Image.new("1", (display.width, display.height))
draw = ImageDraw.Draw(image)

# 기본 폰트 로드
font = ImageFont.load_default()

draw.text((0, 0), "Temperature", font=font, fill=255)
draw.text((0, 16), f"{temperature:.1f} C", font=font, fill=255)
draw.text((0, 34), "Humidity", font=font, fill=255)
draw.text((0, 50), f"{humidity:.1f} %RH", font=font, fill=255)

display.image(image)

display.show()  # 세 줄을 그린 버퍼를 한 번에 전송
```
<img width="500" src="https://github.com/user-attachments/assets/8b324a93-6999-4241-b957-21c9de44f15c" />

# 온습도센서 & OLED 모듈 병합
```python
import time
from datetime import datetime
import board
import adafruit_dht
import busio
import adafruit_ssd1306
from PIL import Image, ImageDraw, ImageFont

sensor = adafruit_dht.DHT22(
    board.D17, use_pulseio=False
)

i2c = busio.I2C(board.SCL, board.SDA)
display = adafruit_ssd1306.SSD1306_I2C(
    128, 64, i2c, addr=0x3C
)

def reading() -> tuple:
    try:
        t = sensor.temperature
        h = sensor.humidity
        if t is None or h is None:  # 값이 없는지 먼저 검사
            raise ValueError("값 없음")
        if not (-40 <= t <= 80 and 0 <= h <= 100):  # 범위 검사
            raise ValueError("범위 초과")
        return t, h, None
    except RuntimeError as error:  # 센서 읽기 오류 처리
        return None, None, error
    except ValueError as error:  # None 또는 범위 검사 실패
        return None, None, error


def oledWriting(temperature, humidity, error = None):
    display.fill(0)

    image = Image.new("1", (display.width, display.height))
    draw = ImageDraw.Draw(image)

    font = ImageFont.load_default()

    if (not (error is None)):
        draw.text((0, 0), "Sensor Error", font=font, fill=255)
        draw.text((0, 32), str(error)[:20], font=font, fill=255)

    else:
        draw.text((0, 8), f"{temperature:.1f} C", font=font, fill=255)
        draw.text((0, 32), f"{humidity:.1f} %RH", font=font, fill=255)

    display.image(image)

    display.show()

try:
    while(True):
        temperature, humidity, error = reading() # 온도, 습도, 에러 읽기
        oledWriting(temperature, humidity, error) # OLED에 출력
        time.sleep(2.0)
finally:
    sensor.exit()
    display.fill(0); display.show()
```
<img width="500" src="https://github.com/user-attachments/assets/7c7b07c9-2247-4494-9544-35173c46dc2e" />
<img width="500" src="https://github.com/user-attachments/assets/60d9b59b-27c9-4b24-8395-dc6d2db51b5b" />
