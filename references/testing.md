# pytest

## Запуск
- `pytest -q` — кратко; `pytest -x` — до первого падения; `pytest -k имя` — выборка; `pytest --lf` — только упавшие.
- Покрытие (если нужен `pytest-cov`): `pytest --cov=app --cov-report=term-missing`.

## API-тесты FastAPI
```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health():
    assert client.get("/health").json() == {"status": "ok"}

def test_validation():
    assert client.post("/items", json={"title": 5}).status_code == 422
```
TestClient работает без сети и порта. Нужен HTTP-клиент (`httpx` или пакет, который назовёт предупреждение Starlette).

## Flask
```python
def test_health():
    client = create_app().test_client()
    assert client.get("/health").get_json() == {"status": "ok"}
```

## Фикстуры (`tests/conftest.py`)
```python
import pytest

@pytest.fixture
def client():
    app.dependency_overrides[get_db] = lambda: FakeDB()
    yield TestClient(app)
    app.dependency_overrides.clear()
```
- Каждый тест независим: состояние сбрасывай в фикстуре, а не полагайся на порядок.
- `tmp_path` — временная папка; `monkeypatch.setenv("PORT", "0")` — переменные окружения.

## Параметризация
```python
@pytest.mark.parametrize("body,code", [({"title": "a"}, 201), ({}, 422)])
def test_create(body, code):
    assert client.post("/items", json=body).status_code == code
```

## Моки
- `monkeypatch.setattr(module, "name", fake)` — проще всего.
- `unittest.mock.patch("app.services.fetch")` — патчить там, где имя используется, а не где определено.
- Внешние HTTP-вызовы в тестах не делать — подменять.

## async
Асинхронные тесты требуют плагина (`pytest-asyncio` или `anyio`) и маркера; для API хватит синхронного TestClient.
