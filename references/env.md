# Окружение: venv и uv

## Обычный venv (всегда работает)
```bash
python3 -m venv .venv
.venv/bin/pip install fastapi uvicorn
.venv/bin/pip install pytest ruff httpx
```
- Зависимости перечисли в `pyproject.toml` (`[project] dependencies`, тестовые — в `[dependency-groups] dev` или отдельном списке). Точный снимок для выкладки: `.venv/bin/pip freeze > requirements.lock`.
- `.venv/` — в `.gitignore`.
- Каждый `run_command` — новый shell: зови бинарники по пути `.venv/bin/...` или ставь `. .venv/bin/activate &&` в начале той же команды.

## uv без root (проверено в песочнице)
Системный pip закрыт PEP 668, `pip install --user` не проходит. Рабочий путь — отдельный venv под инструмент:
```bash
python3 -m venv ~/.local/uvtool
~/.local/uvtool/bin/pip install uv
~/.local/uvtool/bin/uv --version
```
Дальше в каждой команде: `export PATH=$HOME/.local/uvtool/bin:$PATH`.

Основные команды:
| Задача | Команда |
|---|---|
| новый проект-приложение | `uv init --app` |
| добавить зависимость | `uv add fastapi` |
| добавить dev-зависимость | `uv add --dev pytest ruff` |
| установить по lock | `uv sync` (в CI — `uv sync --locked`) |
| запустить в окружении | `uv run pytest`, `uv run uvicorn app.main:app` |
| скрипт в один файл с зависимостями | метаданные PEP 723 в комментарии, `uv run script.py` |

- `uv.lock` коммитить. Зависимости добавлять через `uv add`, а не правкой файла руками.
- `uv init` подставляет build-backend `uv_build` с узким диапазоном версий — для приложения (не библиотеки) блок `[build-system]` можно убрать.
- uv сам скачивает Python, если нужен другой: `uv python install` — только если проект требует версию новее системной.

## Что выбрать
- Проект уже на pip/requirements — оставь pip, не мигрируй без просьбы.
- Новый проект и uv поставился — uv (быстрее, есть lock).
- Poetry/pipenv — только если они уже в проекте.
