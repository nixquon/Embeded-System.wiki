# CSV
## 타임스탬프 생성
```python
from datetime import datetime  # 현재 날짜·시간
from zoneinfo import ZoneInfo  # 지역별 시간대

KST = ZoneInfo("Asia/Seoul")  # 한국 표준시

def now_text():
    # 시간대가 포함된 ISO 8601 문자열을 반환
    return datetime.now(KST).isoformat(
        timespec="seconds"  # 소수 초를 생략
    )

print(now_text())  # 실행 시점의 시간을 출력
```
<img width="500" src="https://github.com/user-attachments/assets/cf93a834-bc22-4e63-83b9-fcc351a9baf7" />

## CSV 파일 및 헤더 생성
```python
from pathlib import Path  # 파일 경로 처리
import csv  # CSV 읽기·쓰기

CSV_PATH = Path("environment.csv")
new_file = not CSV_PATH.exists()  # 새 파일 여부

with CSV_PATH.open(
    "a", newline="", encoding="utf-8"  # 끝에 추가
) as file:
    writer = csv.writer(file)  # CSV 작성기
    if new_file:  # 파일이 없었던 경우에만 헤더 작성
        writer.writerow([
            "timestamp", "temperature",
            "humidity", "status",
            "device_id", "error_message"
        ])
```
<img width="600" src="https://github.com/user-attachments/assets/8023b242-a019-4686-a1bf-1bef57daf2b8" />

## CSV 행 추가
```python
def append_csv(record):  # 레코드 한 건을 추가
# record = {
# "timestamp" : timestamp,
# "temperature" : temperature,
# "humidity" : humidity,
# "status" : "OK" | "ERROR",
# "device_id" : device_id,
# "error_message" : error_message
# }
    with CSV_PATH.open(
        "a", newline="", encoding="utf-8"
    ) as file:
        writer = csv.writer(file)
        writer.writerow([  # 헤더와 동일한 열 순서
            record["timestamp"],
            record["temperature"],  # None은 빈 칸
            record["humidity"],
            record["status"],  # 정상 OK / 오류 ERROR
            record["device_id"],
            record["error_message"]
        ])
        file.flush()  # Python 버퍼를 OS에 전달
```
## 값 측정 및 기록
```python
import time
from zoneinfo import ZoneInfo
from datetime import datetime
import board
import adafruit_dht
from pathlib import Path
import csv

CSV_PATH = Path("environment.csv")
new_file = not CSV_PATH.exists()  # 새 파일 여부

sensor = adafruit_dht.DHT22(
    board.D17, use_pulseio=False
)

def reading() -> dict:
    try:
        t = sensor.temperature
        h = sensor.humidity
        status = "OK"
        errorMsg = ""
        if t is None or h is None:
            raise ValueError("missing Value")
        if not (-40 <= t <= 80 and 0 <= h <= 100):
            raise ValueError("range out")
    except RuntimeError as error: # 센서 읽기 오류 처리
        t, h = None, None
        status = "ERROR"
        errorMsg = error
    except ValueError as error: # None 또는 범위 검사 실패
        t, h = None, None
        status = "ERROR"
        errorMsg = error
    finally:
        return {"timestamp" : timestamp(),
                "temperature" : t, "humidity" : h,
                "status" : status, "device_id" : "board D17",
                "error_message" : errorMsg}



def timestamp():
    return datetime.now(ZoneInfo("Asia/Seoul")).isoformat(
        timespec="seconds"  # 소수 초를 생략
    )

def append_csv(record):  # 레코드 한 건을 추가
    with CSV_PATH.open(
        "a", newline="", encoding="utf-8"
    ) as file:
        writer = csv.writer(file)
        if new_file:  # 파일이 없었던 경우에만 헤더 작성
            writer.writerow([
                "timestamp", "temperature",
                "humidity", "status",
                "device_id", "error_message"
            ])
        writer.writerow([  # 헤더와 동일한 열 순서
            record["timestamp"],
            record["temperature"],  # None은 빈 칸
            record["humidity"],
            record["status"],  # 정상 OK / 오류 ERROR
            record["device_id"],
            record["error_message"]
        ])
        file.flush()  # Python 버퍼를 OS에 전달

try:
    cout = 0
    while(cout < 10):
        cout += 1
        read = reading()
        print(read)
        append_csv(read)
        time.sleep(2.0)
finally:
    sensor.exit()
```
<img width="800" src="https://github.com/user-attachments/assets/cf8d4f41-b40d-46f3-8ea7-7869138abe54" />
<img width="800" src="https://github.com/user-attachments/assets/c3f2c614-d765-4d41-aea7-874a88a0c5cc" />

## csv 읽기
```python
from pathlib import Path
import csv

CSV_PATH = Path("environment.csv")

with CSV_PATH.open(
    "r", newline="", encoding="utf-8"  # 읽기 모드
) as file:
    reader = csv.DictReader(file)  # 헤더를 키로 사용
    for row in reader:  # 레코드마다 반복
        if row["status"] != "OK":
            continue  # 오류 행은 건너뜀
        temperature = float(row["temperature"])
        humidity = float(row["humidity"])  # 수치 변환
        print(row["timestamp"], temperature, humidity)
```
<img width="500" src="https://github.com/user-attachments/assets/a1aa80b4-9662-436b-bace-126008de6eef" />

# SQLite
## 테이블 생성
```python
import sqlite3  # Python 기본 SQLite 모듈

conn = sqlite3.connect("sensors.db")  # DB 연결·생성
conn.execute("""
CREATE TABLE IF NOT EXISTS readings (
    id INTEGER PRIMARY KEY AUTOINCREMENT, -- 고유 번호
    timestamp TEXT NOT NULL, -- 측정 시각: 필수
    temperature REAL,        -- 온도: NULL 허용
    humidity REAL,           -- 습도: NULL 허용
    status TEXT NOT NULL,    -- 정상·오류 상태
    device_id TEXT NOT NULL, -- 장치 식별자
    error_message TEXT      -- 오류 원인
)
""")
conn.commit()  # 변경 사항 확정
```
<img width="250" src="https://github.com/user-attachments/assets/3baf1aa2-da67-48ed-88ed-be87d7dd0463" />

id - 고유키 (자동 생성), timestamp / status / device_id - 필수

## 행 삽입
```python
import sqlite3  # Python 기본 SQLite 모듈

conn = sqlite3.connect("sensors.db")  # DB 연결·생성

INSERT_SQL = """
INSERT INTO readings (
    timestamp, temperature, humidity,
    status, device_id, error_message
) VALUES (?, ?, ?, ?, ?, ?)
"""  # 여섯 값을 ? 위치에 바인딩

record = {'timestamp': '2026-11-08T21:45:15+09:00', 'temperature': 24.3, 'humidity': 59.4, 'status': 'OK', 'device_id': 'board D17', 'error_message': ''}

values = (  # INSERT의 열 순서와 동일하게 구성
    record["timestamp"], record["temperature"],
    record["humidity"], record["status"],
    record["device_id"], record["error_message"]
)
conn.execute(INSERT_SQL, values)  # 한 행 삽입
conn.commit()  # 저장 확정
```
<img width="900" src="https://github.com/user-attachments/assets/c16fbfc1-ff87-499d-b448-02a7ed85d5b9" />

### with 구문을 통한 에러 제어
```python
#필수 값인 타임스탬프를 None으로 지정
record = {'timestamp': None, 'temperature': 24.3, 'humidity': 59.4, 'status': 'OK', 'device_id': 'board D17', 'error_message': ''}

def insert_record(conn, record):  # 한 건 저장 함수
    try:
        with conn:  # 성공 시 commit, 예외 시 rollback
            conn.execute(INSERT_SQL, (
                record["timestamp"],
                record["temperature"],
                record["humidity"],
                record["status"],
                record["device_id"],
                record["error_message"]
            ))
    except sqlite3.Error as exc:  # DB 오류 처리
        print("DB 저장 실패:", exc)
        raise  # 호출한 쪽에도 오류 전달
```
<img width="600" src="https://github.com/user-attachments/assets/8301840d-e1cb-4c10-abf1-ae3b6d5bc54d" />

## 행 읽기
```python
import sqlite3  # Python 기본 SQLite 모듈

conn = sqlite3.connect("sensors.db")  # DB 연결·생성

row = conn.execute("""
SELECT timestamp, temperature,
       humidity, status
FROM readings
ORDER BY timestamp DESC -- 시각 내림차순
LIMIT 1                 -- 한 건만 선택
""").fetchone()  # 튜플 한 건 또는 None

if row is not None:  # 빈 테이블이면 출력하지 않음
    timestamp, temperature, humidity, status = row
    print(timestamp, temperature, humidity, status)
```
<img width="500" src="https://github.com/user-attachments/assets/9ead71c6-ccfe-465a-9baa-00d130a2b486" />

## 특정 기간 읽기
```python
import sqlite3  # Python 기본 SQLite 모듈

conn = sqlite3.connect("sensors.db")  # DB 연결·생성

start_ts = "2026-11-08T22:27:00+09:00"  # 시작 포함
end_ts   = "2026-11-08T22:28:00+09:00"  # 끝 제외

rows = conn.execute("""
SELECT timestamp, temperature, humidity
FROM readings
WHERE status = 'OK'   -- 정상 데이터만 선택
  AND timestamp >= ? -- 시작 시각 이상
  AND timestamp < ?  -- 끝 시각 미만
ORDER BY timestamp ASC -- 시간 오름차순
""", (start_ts, end_ts)).fetchall()  # 결과를 리스트로

for r in rows:
    print(r)
```
<img width="700" src="https://github.com/user-attachments/assets/7a39bd2d-fa8e-45c6-be5c-eea3bc8b142a" /><br>
<img width="700" src="https://github.com/user-attachments/assets/85e95225-ac10-42dc-89cf-fbdcbbb110b9" />

ERROR 상태인 값은 읽히지 않았음

## 통계 측정
```python
import sqlite3  # Python 기본 SQLite 모듈

conn = sqlite3.connect("sensors.db")  # DB 연결·생성

start_ts = "2026-11-08T00:00:00+09:00"  # 시작 포함
end_ts   = "2026-11-09T00:00:00+09:00"  # 끝 제외

stats = conn.execute("""
SELECT
    AVG(temperature), -- 평균 온도
    MIN(temperature), -- 최저 온도
    MAX(temperature), -- 최고 온도
    AVG(humidity),    -- 평균 습도
    COUNT(*)          -- 정상 행 수
FROM readings
WHERE status = 'OK'
  AND timestamp >= ?
  AND timestamp < ?
""", (start_ts, end_ts)).fetchone()

for st, value in zip(["avg_t", "min_t", "max_t", "avg_h", "count"], stats):
  print (f"{st} : {value}");
```
<img width="700" src="https://github.com/user-attachments/assets/d31be843-c583-464d-b8b7-61ba6c9be1fd" />

## HTML 리포트
```python
#ERROR 횟수 따로 검색 후 추가
errCount = conn.execute("""
SELECT
    COUNT(*)          -- 정상 행 수
FROM readings
WHERE status = 'ERROR'
  AND timestamp >= ?
  AND timestamp < ?
""", (start_ts, end_ts)).fetchone()

stats = stats + (errCount,)

def build_report(day, stats):  # HTML 문자열 생성
    # 통계 다섯 값 + 같은 기간의 오류 건수
    avg_t, min_t, max_t, avg_h, count, errors = stats
    return f"""<!doctype html>
<html lang="ko"><meta charset="utf-8">
<title>{day} 센서 리포트</title>
<h1>{day} 센서 리포트</h1>
<ul>
  <li>평균 온도: {avg_t:.1f} °C</li>
  <li>최저/최고: {min_t:.1f} / {max_t:.1f} °C</li>
  <li>평균 습도: {avg_h:.1f} %</li>
  <li>정상 {count}건 · 오류 {errors}건</li>
</ul></html>"""  # .1f는 소수 한 자리 표시



day = date.today().strftime("%Y-%m-%d")

REPORT_DIR = Path("reports")  # 결과 폴더
REPORT_DIR.mkdir(exist_ok=True)  # 이미 있어도 허용

html = build_report(day, stats)  # stats는 여섯 항목
report_path = REPORT_DIR / f"report_{day}.html"
report_path.write_text(html, encoding="utf-8")  # 저장

print("생성:", report_path.resolve())  # 절대 경로
```
<img width="500" src="https://github.com/user-attachments/assets/50aad5b6-1b77-4546-8cf4-7390b382f810" /><br>
<img width="700" src="https://github.com/user-attachments/assets/bb98c074-74cd-436b-9cc5-693f1b8a3253" />

## CSV로 저장
```python
import csv
import sqlite3

conn = sqlite3.connect("sensors.db")  # DB 연결·생성

start_ts = "2026-11-08T00:00:00+09:00"  # 시작 포함
end_ts   = "2026-11-09T00:00:00+09:00"  # 끝 제외

rows = conn.execute("""
SELECT timestamp, temperature, humidity
FROM readings
WHERE status = 'OK'   -- 정상 데이터만 선택
  AND timestamp >= ? -- 시작 시각 이상
  AND timestamp < ?  -- 끝 시각 미만
ORDER BY timestamp ASC -- 시간 오름차순
""", (start_ts, end_ts)).fetchall()  # 결과를 리스트로


with open("daily_export.csv", "w",  # 기존 파일 덮어쓰기
          newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerow([  # 열 이름을 먼저 기록
        "timestamp", "temperature", "humidity"
    ])
    writer.writerows(rows)
```
<img width="500" src="https://github.com/user-attachments/assets/eee0c0be-2125-45f0-b1e1-a4333cc4f597" />


## DB 처리 스레드 분리
```python
from queue import Queue
records = Queue(maxsize=200)  # 대기 레코드 최대 200개

def db_writer():
    conn = sqlite3.connect("sensors.db")  # 이 스레드의 연결
    create_table(conn)  # 23쪽 테이블 생성을 함수로 준비
    try:
        while True:
            record = records.get()  # 항목이 올 때까지 대기
            try:
                if record is None:  # 종료 신호
                    break
                insert_record(conn, record)  # 25쪽 함수
            finally:
                records.task_done()  # 처리 완료 통지
    finally:
        conn.close()  # 연결 자원 해제

###
# 저장 스레드를 먼저 시작하고, 모든 생산자 종료 후
records.put(None)  # 기존 레코드 뒤에 종료 신호 추가
```
DB 처리는 한 스레드가 전담하고 다른 생산자 스레드들은 `records.put(rec)`을 통해 DB에 기록하고자 하는 내용을 쿼리에 담는다.<br>
모든 생산자 스레드가 종료 되는 등 저장 스레드의 역할이 끝나면 `records.put(None`으로 저장 스레드를 종료 한다.


