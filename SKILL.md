---
name: python
description: Python: venv или uv, FastAPI/Flask, pytest, ruff — когда бэкенд или API сайта на Python (не nodejs, не go)
---

# Python

## Перед началом
- Версии — командой: `python3 --version`, `pip index versions <пакет>` (внутри venv) или страница пакета на PyPI через `web_read`. В песочнице системный Python 3.11.
- Системный pip закрыт (PEP 668): `pip install --user` падает с `externally-managed-environment`. Не обходи флагом `--break-system-packages`.
- uv ставится без root через отдельный venv — см. `references/env.md`. Нет uv — работай обычным `venv` + `pip`, это полноценный путь.
- Проекты держи в папке проекта (`.scratch/<имя>`), не в `/tmp`.
- В каждом вызове `run_command` окружение заново: вызывай `.venv/bin/python`, `.venv/bin/pytest` по пути или `uv run …`, не надейся на прошлый `activate`.
- Баз данных и Docker нет; фоновые процессы умирают вместе с командой.

## Порядок
1. Каркас: `pyproject.toml` (имя, `requires-python`, настройки pytest и ruff) — шаблон `templates/pyproject.toml`. Раскладка — `references/layout.md`.
2. Окружение: `uv init --app` + `uv add fastapi uvicorn`, `uv add --dev pytest ruff httpx`; или `python3 -m venv .venv` и `.venv/bin/pip install …` с записью зависимостей в `pyproject.toml`.
3. Фреймворк:
   - FastAPI — новый JSON API, нужна валидация и схема OpenAPI;
   - Flask — простой сайт с шаблонами или уже существующий Flask-код;
   - без фреймворка — только одноразовая утилита.
   Каркасы — `references/web.md`.
4. Приложение создаётся в модуле (`app = FastAPI()` или фабрика `create_app()`), запуск сервера — отдельной командой (`uvicorn app.main:app`), не при импорте.
5. Настройки — из переменных окружения (`os.environ.get`, pydantic-settings). Локальный файл настроек не читай, не выводи и не добавляй в git; заведи пример с именами переменных без значений.
6. Аннотации типов на публичных функциях; модели входа — pydantic (FastAPI) с явными типами.

## Проверка
- Линт и формат: `ruff check .` и `ruff format --check .` → `All checks passed!`.
- Тесты: `pytest -q` → `N passed`, без `failed`/`error`. Шаблоны — `references/testing.md`.
- Смоук одной командой:
  `(timeout 5 .venv/bin/uvicorn app.main:app --port 3457 & sleep 2; python3 -c "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:3457/health').read())"; wait)`
- Зависимости целы: `.venv/bin/pip check` (или `uv sync --locked`).

## Частые ошибки
| Ошибка | Причина | Что делать |
|---|---|---|
| `externally-managed-environment` | pip в системный Python | venv: `python3 -m venv .venv` |
| `Can not perform a '--user' install` | `--user` внутри venv | ставь просто в venv, без `--user` |
| `ModuleNotFoundError: app` в pytest | корень не в пути | `pythonpath = ["."]` в `[tool.pytest.ini_options]` или раскладка `src/` + установка пакета |
| `command not found: pytest` | venv не активен в новом вызове | `.venv/bin/pytest` или `uv run pytest` |
| FastAPI принял `{"n": "7"}` в поле `int` | pydantic приводит строки к числам | `StrictInt`/`ConfigDict(strict=True)` |
| Предупреждение TestClient про `httpx` | новые Starlette меняют HTTP-клиент | поставь пакет, названный в предупреждении |
| `Address already in use` | порт от прошлого запуска | другой порт; в тестах — TestClient без сети |
| Синхронный код в `async def` тормозит всё | блокирующий вызов в цикле событий | обычный `def` (уйдёт в пул) или async-библиотека |

## Соседние скиллы
- API на Node — `nodejs`; на Go — `go`; на PHP — `php`
- сборка фронтенда и прокси к API — `vite`
- контейнер и выкладка — `docker-compose`

## Файлы
- `references/env.md` — venv, uv без root, зависимости и lock-файл
- `references/layout.md` — раскладка проекта, модули, настройки
- `references/web.md` — FastAPI и Flask: каркас, ошибки, валидация, CORS
- `references/testing.md` — pytest: фикстуры, TestClient, параметризация, моки
- `templates/pyproject.toml` — pytest + ruff
