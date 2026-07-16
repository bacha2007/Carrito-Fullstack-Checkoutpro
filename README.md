
# Carrito - Checkout Pro (Mercado Pago)

Proyecto demo que integra un frontend en React (Vite) con un backend en FastAPI
para simular un flujo de carrito y pago con Mercado Pago (modo sandbox para
desarrollo).

**Estructura principal**
- `carrito/` — Frontend React (Vite). Contiene la UI, hooks y llamadas al backend.
- `backend/` — API en Python (FastAPI). Maneja creación de preferencias, usuarios
	y almacenamiento simple en `tienda.db`.

**Dependencias principales**
- Frontend: `react`, `react-dom`, `vite`, `@mercadopago/sdk-react`, `axios`.
- Backend: `fastapi`, `uvicorn`, `python-dotenv`, `mercadopago`.

**Variables de entorno**
El backend espera `MERCADOPAGO_TOKEN` para inicializar la SDK. Crea un archivo
`backend/.env` con la siguiente línea (usar token sandbox durante pruebas):

```
MERCADOPAGO_TOKEN=TU_TOKEN_DE_MERCADOPAGO
```

**Instalación y ejecución (local)**

1. Frontend

```bash
cd carrito
npm install
npm run dev
# Frontend disponible en http://localhost:5173/
```

2. Backend

```bash
cd backend
# Asegurarse de usar el python correcto (ej: /usr/bin/python3)
python3 -m pip install --user fastapi uvicorn python-dotenv mercadopago
/usr/bin/python3 -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
# API disponible en http://127.0.0.1:8000/
```

**Endpoints relevantes (backend)**
- `GET /` — salud básica
- `POST /carrito` — crea preferencia de pago (usa Mercado Pago y devuelve
	`id`, `init_point`, `sandbox_init_point`)
- `POST /register` — crear usuario
- `POST /login` — login simple
- `GET /orders/{username}` — historial de pedidos aprobados

**Nota sobre la BD**
El backend usa `tienda.db` en `backend/` para persistir usuarios y pedidos.

**Colaboración**
Se recomienda que cada colaborador trabaje en su propia rama y abra Pull
Requests hacia `master` para fusionar sus cambios.

Si querés que suba este `README.md` al remoto, confirmalo y lo hago.
