# Раскладка проекта

## Небольшой API (приложение, не библиотека)
```
project/
  pyproject.toml
  app/
    __init__.py
    main.py        # app = FastAPI() / create_app(), подключение роутеров
    config.py      # настройки из окружения
    routes/        # по файлу на ресурс
    models.py      # pydantic-схемы
    services.py    # бизнес-логика без HTTP
  tests/
    conftest.py
    test_api.py
  settings.example     пример настроек без значений
```
- В `pyproject.toml`: `[tool.pytest.ini_options] pythonpath = ["."]`, чтобы тесты видели `app`.

## Библиотека или пакет на выкладку
Раскладка `src/<пакет>/` — тесты гоняются против установленного пакета, а не случайно лежащего рядом кода. Ставить в окружение: `pip install -e .` или `uv sync`.

## Правила
- Одна ответственность на модуль; HTTP-слой тонкий, логика в `services`, доступ к данным отдельно.
- Импорты абсолютные (`from app.services import ...`). Кольцевые импорты — признак, что модули надо разрезать.
- `__init__.py` — пустой или короткий список публичных имён (`__all__`), без побочных эффектов.
- Код уровня модуля не делает сетевых вызовов и не читает файлы — только определения.
- Точка входа скрипта под `if __name__ == "__main__":`.

## Настройки
```python
import os

class Settings:
    def __init__(self) -> None:
        self.port = int(os.environ.get("PORT", "8000"))
        self.db_url = os.environ.get("DATABASE_URL", "sqlite:///./dev.db")
```
С pydantic — `pydantic-settings` (`BaseSettings`), он же проверит типы. Значения секретов в код и логи не попадают.
