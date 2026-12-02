# FastAPI и Flask

## FastAPI (проверено в песочнице: FastAPI + uvicorn, 3 теста)
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, StrictStr

app = FastAPI()
_items: dict[int, dict] = {}

class ItemIn(BaseModel):
    title: StrictStr

@app.get("/health")
def health() -> dict:
    return {"status": "ok"}

@app.post("/items", status_code=201)
def create(item: ItemIn) -> dict:
    new_id = len(_items) + 1
    _items[new_id] = {"id": new_id, "title": item.title}
    return _items[new_id]

@app.get("/items/{item_id}")
def get(item_id: int) -> dict:
    if item_id not in _items:
        raise HTTPException(404, "not found")
    return _items[item_id]
```
- Запуск: `uvicorn app.main:app --port 8000` (`--reload` только при разработке).
- Неверное тело → 422 автоматически. Строгие типы — `StrictStr`, `StrictInt` или `model_config = ConfigDict(strict=True)`.
- Роутеры: `APIRouter(prefix="/items")`, подключать `app.include_router(router)`.
- Зависимости (БД, текущий пользователь) — `Depends(...)`; в тестах подменять через `app.dependency_overrides`.
- `async def` — только если внутри `await`. Блокирующий код (обычный драйвер БД, `requests`) пиши в `def`.
- Запуск/остановка ресурсов — `lifespan` (контекст-менеджер), а не глобальный код модуля.
- CORS: `from fastapi.middleware.cors import CORSMiddleware`, явный список origin, не `*` вместе с cookies.
- Документация API — `/docs`.

## Flask
```python
from flask import Flask, jsonify, request

def create_app() -> Flask:
    app = Flask(__name__)

    @app.get("/health")
    def health():
        return jsonify(status="ok")

    @app.post("/items")
    def create():
        data = request.get_json(silent=True) or {}
        if not isinstance(data.get("title"), str):
            return jsonify(error="title required"), 400
        return jsonify(id=1, title=data["title"]), 201

    @app.errorhandler(404)
    def not_found(_e):
        return jsonify(error="not found"), 404

    return app
```
- Фабрика `create_app()` — для тестов и разных настроек.
- Валидацию Flask не делает — проверяй вручную или схемой (pydantic, marshmallow).
- Крупнее — `Blueprint` на раздел.
- Запуск при разработке: `flask --app app:create_app run`; в проде — WSGI-сервер (gunicorn), не встроенный.

## Общее
- Ошибки отдавай JSON с понятным `error`, трассировку в ответ не выводи (`debug` выключен вне разработки).
- Логи — модуль `logging`, не `print`.
