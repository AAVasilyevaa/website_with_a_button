# Лампочка

FastAPI-проект с одной кнопкой, которая переключает состояние лампочки.

## Запуск

### Windows

```bash
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

После запуска откройте `http://127.0.0.1:8000`.

## API

- `GET /` - страница с лампочкой
- `GET /status` - текущее состояние
- `POST /toggle` - переключить состояние
- `GET /toggle` - переключить состояние через адресную строку
