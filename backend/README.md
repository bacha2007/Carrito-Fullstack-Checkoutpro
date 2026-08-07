main.py
Archivo principal del backend. Corre con FastAPI y expone los endpoints que usa el frontend.

Endpoints principales
POST /carrito: recibe un carrito y un usuario, crea una preferencia en Mercado Pago y guarda un pedido con estado "approved" (simulado). Devuelve el sandbox_init_point para redirigir al pago.

POST /register: registra un nuevo usuario en la base de datos.

POST /login: verifica credenciales contra la tabla users.

GET /orders/{username}: retorna todos los pedidos del usuario con estado "approved".

DELETE /orders/{order_id}: elimina un pedido específico si pertenece al usuario autenticado.

POST /webhook: endpoint para recibir notificaciones de Mercado Pago (aún sin lógica adicional).

Configuración
Usa SQLite con la tabla users (username, password) y orders (username, total, status, payment_id, preference_id).

Las variables de entorno se cargan desde .env. Se espera MERCADOPAGO_TOKEN.

CORS habilitado para http://localhost:5173 y http://127.0.0.1:5173.

Observaciones
La contraseña se guarda en texto plano (esto es solo para pruebas, no para producción).

Al crear una preferencia, también se guarda un pedido como "approved" sin esperar confirmación real del webhook. Esto es un mock para que el historial funcione.

db.py
Helper para obtener una conexión a SQLite.

Expone la función get_connection(), que abre tienda.db y configura row_factory = sqlite3.Row para que las filas se puedan acceder como diccionarios. Se usa desde main.py para todas las operaciones con la base de datos.