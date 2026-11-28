# 📘 Manual de usuario – Tienda Mecato

Sistema de gestión para tienda de mecatos y víveres.
Aplicación web que funciona en cualquier navegador moderno (Firefox, Chrome, Edge, Safari).

---

## 1. Acceso al sistema

1. Abre la aplicación en el navegador (por ejemplo `http://localhost:4200` durante el desarrollo, o la URL pública desplegada).
2. Se muestra la pantalla de **Inicio de sesión**.
3. Digita tu **correo electrónico** y **contraseña**.
4. Selecciona el **rol de acceso**: *Administrador* o *Cajero*.
5. Pulsa **INGRESAR AL SISTEMA**.

### Credenciales de prueba

| Rol | Correo | Contraseña | Acceso |
|---|---|---|---|
| Administrador | `admin@tienda.local` | `admin123` | Todos los módulos |
| Cajero | cualquier correo válido | mínimo 6 caracteres | Dashboard, Ventas y Fiados |

> Si olvidaste la contraseña, contacta al administrador del sistema.

---

## 2. Interfaz general

| Zona | Descripción |
|---|---|
| **Menú lateral (sidebar)** | Logo del sistema, navegación por módulos y botón *Cerrar sesión*. Muestra u oculta los módulos según el rol. |
| **Barra superior (topbar)** | Título del sistema y fecha actual. |
| **Área de contenido** | Vista del módulo seleccionado. |

---

## 3. Módulos

### 3.1. Dashboard (Panel principal)
Resumen del día: ventas realizadas, productos con stock bajo y saldo de la cartera de fiados.
Ruta: `/dashboard` · Disponible para todos los roles.

### 3.2. Ventas (Punto de venta)
1. En **Buscar producto por nombre o código de barras** escribe el nombre o el código (ej. `Chocoramo` o `CHO001`).
2. Haz clic en el producto para agregarlo al carrito.
3. Ajusta la cantidad en el campo numérico o elimina el producto con **✕**.
4. Selecciona el **método de pago**: efectivo, transferencia o fiado.
5. Pulsa **Cobrar** para registrar la venta. El sistema muestra la confirmación y actualiza el stock.
6. Pulsa **+ Nueva venta** para iniciar otra operación.

Ruta: `/ventas` · Disponible para todos los roles.

### 3.3. Inventario (Productos)
- Consulta de productos con **buscador** y **filtro por categoría**.
- Columnas: código de barras, nombre, categoría, precio de venta, precio de costo, stock actual y stock mínimo.
- Los productos con stock por debajo del mínimo se resaltan en rojo y generan una alerta en la parte superior.
- Botón **+ Nuevo producto** para agregar registros.

Ruta: `/inventario` · **Solo Administrador**.

### 3.4. Fiados (Clientes con crédito)
- Cartera de clientes que compran a crédito.
- Consulta de saldo de cada cliente y registro de pagos.
- Identificación de clientes con saldo pendiente.

Ruta: `/fiados` · Disponible para todos los roles.

### 3.5. Reportes
- Ventas del período y desglose por método de pago.
- Productos más vendidos.
- Comportamiento de la cartera de fiados.

Ruta: `/reportes` · **Solo Administrador**.

### 3.6. Cierre de sesión
Pulsa **Cerrar sesión** en la parte inferior del menú lateral. El sistema borra la sesión y regresa a la pantalla de acceso.

---

## 4. Reglas de acceso por rol

| Módulo | Administrador | Cajero |
|---|:---:|:---:|
| Dashboard | ✅ | ✅ |
| Ventas (POS) | ✅ | ✅ |
| Fiados | ✅ | ✅ |
| Inventario | ✅ | ❌ |
| Reportes | ✅ | ❌ |

> Las rutas protegidas están implementadas con guardas de Angular (`authGuard` y `adminGuard`).
> Si un usuario sin autorización intenta acceder, el sistema lo redirige automáticamente.

---

## 5. Preguntas frecuentes

**¿La aplicación guarda los datos en un servidor?**
Por ahora funciona con datos de demostración (*mock*) definidos en el código, lo que permite probar todos los módulos sin backend.

**¿Se ve bien en el celular?**
La interfaz está diseñada para pantallas de computador y tablet; se recomienda un mínimo de 1024 px de ancho.

**¿Cómo la ejecuto?**
Consulta el [README](../README.md) (sección *▶️ Requisitos y ejecución*).
