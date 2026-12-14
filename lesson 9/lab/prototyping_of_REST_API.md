# Техническое задание на разработку "Проекта 5"

Вам нужно спроектировать и реализовать REST API, через который внешние клиенты (приёмные станции, приложения, дашборды) выполняют CRUD-операции над телеметрией спутников. Ключевое требование: телеметрия хранится не «один пакет = один документ», а в бакетах (Bucket Pattern), и API должен скрывать эту внутреннюю структуру от клиента.


 ##**Что такое RESTful API и как CRUD-операции ложатся на HTTP-методы** ?
---

### Что такое REST ?

**REST (Representational State Transfer)** — архитектурный стиль, в котором всё взаимодействие строится вокруг **ресурсов**. Ресурс — это любой объект предметной области, у которого есть идентификатор (URL). В нашем проекте ресурсы: `satellites`, `telemetry`, `sessions`, `ground_stations`, `mission_logs`.

Ключевые принципы REST:

1. **Ресурс адресуется URL.** `/satellites/65f1...` — это конкретный спутник. `/satellites` — коллекция всех спутников.
2. **Действие выражается HTTP-методом**, а не глаголом в URL. Не `/getSatellite`, а `GET /satellites/{id}`.
3. **Состояние передаётся в представлении.** Сервер возвращает JSON-документ, клиент отправляет JSON-документ.
4. **Stateless.** Каждый запрос содержит всю информацию, необходимую для его обработки. Сервер не хранит сессию между запросами.
5. **Единый интерфейс.** Один и тот же набор методов (GET, POST, PATCH, DELETE) применяется ко всем ресурсам.

### CRUD — четыре базовые операции

**CRUD** — это акроним четырёх фундаментальных операций над данными: **Create, Read, Update, Delete**. В REST они отображаются на HTTP-методы:

| CRUD | HTTP-метод | URL (пример) | Что делает | Код ответа |
|---|---|---|---|---|
| **Create** | `POST` | `/satellites` | Создаёт новый документ в коллекции | `201 Created` |
| **Read** | `GET` | `/satellites/{id}` | Возвращает один документ | `200 OK` |
| **Read** | `GET` | `/satellites` | Возвращает список документов | `200 OK` |
| **Update** | `PATCH` | `/satellites/{id}` | Частично обновляет документ | `200 OK` |
| **Update** | `PUT` | `/satellites/{id}` | Полностью заменяет документ | `200 OK` |
| **Delete** | `DELETE` | `/satellites/{id}` | Удаляет документ | `204 No Content` |

### Почему `PATCH`, а не `PUT`

`PUT` заменяет **весь** документ целиком — если вы не передали поле, оно будет удалено. `PATCH` обновляет **только переданные поля**. Для телеметрии это критично: приёмник может обновить только `last_telemetry_at`, не трогая остальные поля спутника. Поэтому в проектах используем `PATCH`.

### Коды ответов, которые нужно знать

| Код | Когда используется |
|---|---|
| `200 OK` | Успешный GET или PATCH |
| `201 Created` | Успешный POST, документ создан |
| `204 No Content` | Успешный DELETE, тело ответа пустое |
| `400 Bad Request` | Невалидный JSON или неверный формат `ObjectId` |
| `404 Not Found` | Документ с таким `_id` не существует |
| `422 Unprocessable Entity` | Pydantic не прошёл валидацию полей |

### Как REST связан с MongoDB

В MongoDB ресурс естественно ложится на **коллекцию**, а один документ — на **один ресурс**. `ObjectId` становится идентификатором ресурса в URL. Это прямое соответствие: коллекция `satellites` → URL `/satellites`, документ с `_id` → `/satellites/{id}`.

---

##  приёмник телеметрии

Проект 5 — это **событийно-ориентированный приёмник**, который принимает пакеты телеметрии и группирует их в бакеты. REST-интерфейс здесь нужен для двух вещей: **приёма пакетов** (Create) и **чтения аналитики** (Read).

### Ресурсы проекта 

| Ресурс | URL | Назначение |
|---|---|---|
| Пакет телеметрии | `POST /telemetry` | Приём одного пакета от спутника |
| Бакет | `GET /telemetry/buckets/{id}` | Чтение содержимого бакета |
| Бакеты спутника | `GET /satellites/{id}/buckets` | Список бакетов за период |
| Аналитика | `GET /analytics/hourly-avg` | Средняя температура по часам |

### CRUD-операции в проекте 5

**Create — приём пакета:**
```http
POST /telemetry
Content-Type: application/json

{
  "satellite_id": "65f1a2b3c4d5e6f7a8b9c0a1",
  "ground_station_id": "65f1a2b3c4d5e6f7a8b9c0b1",
  "timestamp": "2026-11-30T10:30:01Z",
  "temperature_c": 23.4,
  "voltage_v": 3.7,
  "altitude_km": 412.3,
  "signal_strength_dbm": -85
}
```
Ответ: `201 Created` с `_id` созданного пакета (или `_id` бакета, в который он попал).

**Read — чтение бакета:**
```http
GET /telemetry/buckets/65f1a2b3c4d5e6f7a8b9c0c1
```
Ответ: `200 OK` с документом бакета (массив `readings`, `summary`, `packet_count`).

**Read — список бакетов спутника за период:**
```http
GET /satellites/65f1.../buckets?from=2026-11-29T00:00:00Z&to=2026-11-30T00:00:00Z
```
Ответ: `200 OK` со списком бакетов.

**Update — обновление сводки бакета:**
```http
PATCH /telemetry/buckets/{id}
Content-Type: application/json

{ "summary": { "temp_min": 22.1, "temp_max": 24.8 } }
```
Ответ: `200 OK` с обновлённым бакетом.

**Delete — удаление бакета (например, при TTL или ручной очистке):**
```http
DELETE /telemetry/buckets/{id}
```
Ответ: `204 No Content`.

### Ключевая особенность проекта 5: Create не всегда создаёт новый документ

В проекте 5 `POST /telemetry` **не всегда делает `insert_one`**. Логика зависит от того, есть ли уже открытый бакет для этого спутника и сеанса:

- Если бакет **существует** — пакет добавляется в массив `readings` через `$push`, `packet_count` увеличивается на 1, `summary` пересчитывается.
- Если бакета **нет** — создаётся новый документ-бакет с первым пакетом внутри.

Это важное отличие от классического CRUD: **Create здесь идемпотентен по отношению к бакету** — он не создаёт новый ресурс каждый раз, а дополняет существующий. С точки зрения REST это всё ещё `POST` (создание пакета), но на уровне MongoDB это `update_one` с `upsert: true` или `insert_one` в зависимости от ситуации.

### Почему это всё равно REST

Даже с такой логикой интерфейс остаётся RESTful:
- Ресурс — **пакет телеметрии** (`POST /telemetry`).
- Клиент не знает, в какой бакет попадёт пакет — это внутренняя деталь реализации.
- Ответ `201 Created` возвращает `_id` пакета и `_id` бакета, в который он попал.

---

## Схема 

```
REST = ресурсы + HTTP-методы + JSON

Ресурс: /telemetry
  POST   → Create  → принять пакет (в бакет или новый бакет)
  GET    → Read    → прочитать бакет / список бакетов
  PATCH  → Update  → обновить сводку бакета
  DELETE → Delete  → удалить бакет

CRUD ↔ HTTP:
  Create ↔ POST    201
  Read   ↔ GET     200
  Update ↔ PATCH   200
  Delete ↔ DELETE  204
```



# Лабораторная работа: REST API на FastAPI + AsyncMongoClient для телеметрии спутников

## Часть 1. Введение в FastAPI

### 1.1. Что такое FastAPI

FastAPI — это современный асинхронный веб-фреймворк для Python, который позволяет быстро создавать REST API с автоматической валидацией данных и генерацией документации..

### 1.2. Минимальное приложение FastAPI
https://fastapi.tiangolo.com/#installation

Создайте файл `main.py`:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "API работает"}
```

Запуск: `uvicorn main:app --reload`. Откройте `http://127.0.0.1:8000/docs` — вы увидите Swagger UI, где можно тестировать эндпоинты прямо в браузере .

### 1.3. Pydantic-модели для валидации

FastAPI использует Pydantic для проверки входящих данных. Модель описывает, какие поля ожидает эндпоинт:

```python
from pydantic import BaseModel

class SatelliteCreate(BaseModel):
    name: str
    norad_id: int
    status: str = "active"
```

Если клиент пришлёт `norad_id` строкой вместо числа, FastAPI вернёт `422 Unprocessable Entity` с указанием, какое поле не прошло валидацию .

---

## Часть 2. Введение в AsyncMongoClient

### 2.1. Почему AsyncMongoClient, а не Motor

`AsyncMongoClient` — это асинхронный клиент MongoDB, встроенный в PyMongo (начиная с версии 4.9+). Он работает напрямую через `asyncio`, без делегирования операций в thread pool, что даёт лучшую производительность в FastAPI-приложениях .

### 2.2. Ключевые правила

**Правило 1: Все сетевые операции — с `await`.**

```python
result = await collection.insert_one(doc)
doc = await collection.find_one({"_id": object_id})
```

**Правило 2: `find()` не корутина, но возвращает `AsyncCursor`.**

```python
cursor = collection.find({"status": "active"})
async for doc in cursor:
    print(doc)
# или
results = await cursor.to_list(length=100)
```

**Правило 3: Клиент создаётся один раз и закрывается при остановке.**

Используйте `lifespan` FastAPI — это рекомендованный MongoDB паттерн :

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from pymongo import AsyncMongoClient
import os

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.mongo_client = AsyncMongoClient(os.environ["MONGODB_URI"])
    app.db = app.mongo_client["mission"]
    app.telemetry = app.db["telemetry_buckets"]
    yield
    await app.mongo_client.close()

app = FastAPI(lifespan=lifespan)
```

**Правило 4: `ObjectId` — не строка.** Для поиска по `_id` из URL конвертируйте строку в `ObjectId`:

```python
from bson import ObjectId
from bson.errors import InvalidId
from fastapi import HTTPException

def to_object_id(id_str: str) -> ObjectId:
    try:
        return ObjectId(id_str)
    except (InvalidId, TypeError):
        raise HTTPException(400, "Invalid ID")
```


## Часть 3. Генерация кода

### 3.1. Создание проекта и виртуального окружения

```bash
mkdir satellite-telemetry-api
cd satellite-telemetry-api

python -m venv .venv

# Активация среды в Linux/macOS:
source .venv/bin/activate
# Активация среды в Windows:
# .venv\Scripts\activate

pip install "fastapi[standard]" "pymongo[srv]" python-dotenv uvicorn
```

Создайте файл `.env`:

```
MONGODB_URI=mongodb://localhost:27017
```

### 3.2. Структура проекта

```
satellite-telemetry-api/
├── .env
├── models.py      # Pydantic-модели
└── main.py        # FastAPI + эндпоинты + заглушки для MongoDB
```

### 3.3. Модели (`models.py`)

```python
from pydantic import BaseModel, Field, BeforeValidator
from typing import Annotated, Optional
from datetime import datetime
from bson import ObjectId

# Тип для ObjectId: принимает строку из URL, возвращает строку для JSON
PyObjectId = Annotated[str, BeforeValidator(lambda v: str(v) if isinstance(v, ObjectId) else v)]

class TelemetryCreate(BaseModel):
    satellite_id: str
    ground_station_id: str
    timestamp: datetime
    temperature_c: float
    voltage_v: float
    altitude_km: float
    signal_strength_dbm: int

class TelemetryUpdate(BaseModel):
    temperature_c: Optional[float] = None
    voltage_v: Optional[float] = None
    signal_strength_dbm: Optional[int] = None

class TelemetryResponse(BaseModel):
    packet_id: PyObjectId
    satellite_id: str
    timestamp: datetime
    temperature_c: float
    voltage_v: float
    altitude_km: float
    signal_strength_dbm: int

    class Config:
        populate_by_name = True
```

### 3.4. Основной файл (`main.py`) — 5 эндпоинтов с заглушками

```python
import os
from contextlib import asynccontextmanager
from datetime import datetime
from fastapi import FastAPI, HTTPException, Query
from pymongo import AsyncMongoClient
from bson import ObjectId
from bson.errors import InvalidId
from models import TelemetryCreate, TelemetryUpdate, TelemetryResponse

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.mongo_client = AsyncMongoClient(os.environ["MONGODB_URI"])
    app.db = app.mongo_client["mission"]
    app.buckets = app.db["telemetry_buckets"]
    yield
    await app.mongo_client.close()

app = FastAPI(lifespan=lifespan, title="Satellite Telemetry API")

def to_object_id(id_str: str) -> ObjectId:
    try:
        return ObjectId(id_str)
    except (InvalidId, TypeError):
        raise HTTPException(400, "Invalid ID format")


# ============================================================
# CREATE: POST /telemetry — принять пакет телеметрии
# ============================================================
@app.post("/telemetry", status_code=201)
async def create_telemetry(body: TelemetryCreate):
    """
    todo: Реализовать запись пакета в Bucket Pattern.
    
    Логика:
    1. Сгенерировать packet_id = ObjectId()
    2. Найти открытый бакет для satellite_id (bucket_start <= timestamp <= bucket_end)
    3. Если бакет найден: $push пакет в readings, $inc packet_count
       - Запрос: await app.buckets.update_one(
             {"satellite_id": to_object_id(body.satellite_id),
              "bucket_start": {"$lte": body.timestamp},
              "bucket_end": {"$gte": body.timestamp}},
             {"$push": {"readings": packet_doc},
              "$inc": {"packet_count": 1}}
         )
    4. Если бакета нет: insert_one нового бакета с readings=[packet_doc]
    5. Вернуть {"packet_id": str(packet_id)}
    """
    
    return {"packet_id": str(ObjectId()), "message": "Implement create logic here"}


# ============================================================
# READ ONE: GET /telemetry/{packet_id} — прочитать пакет
# ============================================================
@app.get("/telemetry/{packet_id}", response_model=TelemetryResponse)
async def get_telemetry(packet_id: str):
    """
    todo: Найти пакет по packet_id внутри массива readings.
    
    Логика:
    - Поиск: await app.buckets.find_one(
          {"readings.packet_id": to_object_id(packet_id)},
          {"readings.$": 1}  # проекция: только совпавший элемент
      )
    - Если не найден — 404
    - Вернуть первый элемент из readings
    """
    
    raise HTTPException(501, "Implement get logic here")


# ============================================================
# READ LIST: GET /satellites/{sat_id}/telemetry — список пакетов
# ============================================================
@app.get("/satellites/{sat_id}/telemetry", response_model=list[TelemetryResponse])
async def list_telemetry(
    sat_id: str,
    from_ts: datetime = Query(alias="from"),
    to_ts: datetime = Query(alias="to"),
    limit: int = 100,
    offset: int = 0
):
    """
    todo: Вернуть пакеты спутника за период с пагинацией.
    
    Логика:
    - Найти бакеты: await app.buckets.find({
          "satellite_id": to_object_id(sat_id),
          "bucket_start": {"$gte": from_ts, "$lte": to_ts}
      }).to_list(None)
    - Развернуть readings в Python (или через aggregation $unwind + $match по ts)
    - Отфильтровать пакеты с ts в [from_ts, to_ts]
    - Применить offset/limit
    """
    
    return []


# ============================================================
# UPDATE: PATCH /telemetry/{packet_id} — обновить поля пакета
# ============================================================
@app.patch("/telemetry/{packet_id}", response_model=TelemetryResponse)
async def update_telemetry(packet_id: str, body: TelemetryUpdate):
    """
    todo: Обновить поля пакета через позиционный оператор $.
    
    Логика:
    - Сформировать update = {"$set": {}}
    - Для каждого не-None поля из body добавить:
        update["$set"][f"readings.$.{field}"] = value
    - Запрос: await app.buckets.update_one(
          {"readings.packet_id": to_object_id(packet_id)},
          update
      )
    - Если matched_count == 0 — 404
    - Вернуть обновлённый пакет (повторный find_one)
    """
    
    raise HTTPException(501, "Implement update logic here")


# ============================================================
# DELETE: DELETE /telemetry/{packet_id} — удалить пакет
# ============================================================
@app.delete("/telemetry/{packet_id}", status_code=204)
async def delete_telemetry(packet_id: str):
    
    """
    todo: Удалить пакет из массива readings через $pull.
    
    Логика:
    - Запрос: await app.buckets.update_one(
          {"readings.packet_id": to_object_id(packet_id)},
          {"$pull": {"readings": {"packet_id": to_object_id(packet_id)}},
           "$inc": {"packet_count": -1}}
      )
    - Если modified_count == 0 — 404
    - (Опционально) Если readings пуст — удалить бакет: delete_one({"_id": bucket["_id"]})
    """
    
    raise HTTPException(501, "Implement delete logic here")
```

### 3.5. Создание индексов (обязательно перед тестированием)

Подключитесь к MongoDB через `mongosh` и выполните:

```javascript
use mission

// Индекс для поиска пакета по packet_id (multikey)
db.telemetry_buckets.createIndex({ "readings.packet_id": 1 })

// Индекс для списка бакетов спутника за период
db.telemetry_buckets.createIndex({ satellite_id: 1, bucket_start: 1 })
```

### 3.6. Запуск и проверка

```bash
uvicorn main:app --reload
```

Откройте `http://127.0.0.1:8000/docs` — Swagger UI покажет все 5 эндпоинтов. Пока заглушки возвращают `501`, но после реализации логики каждый эндпоинт можно будет протестировать прямо в браузере.

**Пример запроса для проверки (после реализации Create):**

```bash
curl -X POST http://127.0.0.1:8000/telemetry \
  -H "Content-Type: application/json" \
  -d '{
    "satellite_id": "65f1a2b3c4d5e6f7a8b9c0a1",
    "ground_station_id": "65f1a2b3c4d5e6f7a8b9c0b1",
    "timestamp": "2026-11-30T10:30:01Z",
    "temperature_c": 23.4,
    "voltage_v": 3.7,
    "altitude_km": 412.3,
    "signal_strength_dbm": -85
  }'
```

---

## Что сдать

1. **Рабочий `main.py`** с реализованными 5 эндпоинтами.
2. **Скриншот Swagger UI** с протестированными запросами.


