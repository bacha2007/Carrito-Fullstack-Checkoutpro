Tienda con integración Mercado Pago
Este es un proyecto de e-commerce simple que combina un frontend en React y un backend en FastAPI. La idea es que puedas navegar productos, agregarlos al carrito, hacer login y simular un proceso de pago con Mercado Pago (entorno sandbox). El historial de pedidos se guarda localmente con SQLite.

Tecnologías usadas
Frontend: React (con Vite), hooks personalizados, CSS modular.

Backend: FastAPI, SQLite, SDK de Mercado Pago.

Comunicación: Axios y fetch para consumir la API.

Instalación y configuración
Backend
Crear un entorno virtual (opcional) e instalar dependencias:

bash
pip install fastapi uvicorn python-dotenv mercadopago
Crear un archivo .env en la carpeta backend con el siguiente contenido:

text
MERCADOPAGO_TOKEN=TU_ACCESS_TOKEN
(Obtené tu token desde el panel de desarrolladores de Mercado Pago.)

Ejecutar el servidor:

bash
uvicorn main:app --reload --port 8000
El backend quedará disponible en http://localhost:8000.

Frontend
Pararse en la carpeta frontend e instalar dependencias:

bash
npm install
Iniciar el servidor de desarrollo:

bash
npm run dev
La aplicación correrá en http://localhost:5173.

Cómo funciona
Registro y login: los usuarios se registran con usuario y contraseña (se guardan en texto plano, solo para pruebas). Luego inician sesión y se almacena el nombre en localStorage.

Productos: se obtienen desde la API pública de DummyJSON. Podés buscar por título.

Carrito: cada producto se agrega con cantidad. El total se actualiza en tiempo real. Los datos del carrito persisten en localStorage.

Pago: al confirmar la compra, se envía el carrito al backend junto con el usuario. El backend crea una preferencia en Mercado Pago y devuelve una URL de sandbox. El frontend redirige a esa URL para simular el pago.

Historial: después de un pago "exitoso", el backend guarda automáticamente un pedido con estado approved (esto es un mock, no espera la confirmación real del webhook). El frontend muestra ese historial y permite eliminar pedidos.

Endpoints principales del backend
Método	Ruta	Descripción
POST	/carrito	Crea preferencia y guarda pedido
POST	/register	Registra nuevo usuario
POST	/login	Valida credenciales
GET	/orders/{username}	Lista pedidos aprobados del usuario
DELETE	/orders/{order_id}	Elimina un pedido (con autorización)
POST	/webhook	Endpoint para notificaciones de MP
Notas sobre el estado de pago
Actualmente, el backend guarda el pedido como approved en el mismo momento en que se crea la preferencia. Esto es para simplificar la demo, pero en un entorno real deberías esperar la confirmación vía webhook. Las URLs de retorno (/pago-exitoso, /pago-fallido, /pago-pendiente) están configuradas en el frontend y solo muestran un mensaje temporal; no actualizan el estado del pedido.