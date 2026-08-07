Acá está la documentación rápida de cada archivo del frontend. Está todo separado por responsabilidad: hooks para lógica reutilizable, componentes para vistas y estilos para la interfaz.

useCarrito.jsx
Hook que maneja todo lo relacionado al carrito de compras.

Guarda los items en localStorage así no se pierden al recargar la página. Expone el array del carrito, el total y funciones para:

agregar un producto (si ya existe, suma 1)

eliminar un producto por completo

reducir cantidad (no baja de 1)

aumentar cantidad

El total se calcula con useMemo para que no se recalcule innecesariamente.

useFetch.jsx
Hook simple para obtener productos desde la API de dummyjson.

Hace un GET a https://dummyjson.com/products y devuelve el array de productos en data. Solo se ejecuta una vez al montar el componente.

MercadoButton.jsx
Componente que muestra el botón de pago de Mercado Pago.

Inicializa el SDK con la public key y renderiza el componente Wallet. Está pensado para usarse con una preferenceId que se genera desde el backend. Por ahora tiene un ID de ejemplo.

useBackendAPI.jsx
Hook que contiene la lógica para enviar el carrito al backend.

Recibe el carrito y el usuario, valida que no estén vacíos, y hace un POST a http://localhost:8000/carrito. Espera una respuesta con sandbox_init_point y redirige a esa URL. Si algo falla, muestra alertas con el error.

Login.jsx
Componente de inicio de sesión.

Tiene un formulario con usuario y contraseña. Envía los datos a http://localhost:8000/login y, si el login es correcto, guarda el usuario en localStorage y actualiza el estado en App.

Register.jsx
Componente de registro de nuevos usuarios.

Pide usuario y contraseña, los envía a http://localhost:8000/register y muestra un mensaje de éxito o error. Al registrarse, limpia los campos.

Historial.jsx
Muestra los pedidos confirmados de un usuario.

Obtiene los pedidos desde http://localhost:8000/orders/{user}. Cada pedido muestra total, estado y ID de pago. Permite eliminar pedidos con confirmación previa.

App.jsx
Componente principal.

Integra todos los hooks y componentes. Controla el estado de usuario, la búsqueda de productos, el carrito, la confirmación de compra y el manejo de respuestas de pago (éxito, error, pendiente). También gestiona la redirección después del pago.

index.css
Estilos globales base.

Define fuentes, reseteo de márgenes, box-sizing y propiedades básicas de tipografía y colores. Se importa en main.jsx.

main.jsx
Punto de entrada de React.

Monta la aplicación en el elemento con id "root" y envuelve todo en StrictMode.

App.css
Estilos completos de la aplicación.

Incluye el layout con grid, estilos de login, productos, carrito, historial y responsive. También tiene estilos específicos para botones, alertas y elementos del carrito. Está pensado para usarse junto con index.css.