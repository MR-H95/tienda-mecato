# 🍬 Tienda Mecato – Sistema de Gestión

Aplicación web tipo **CRM / punto de venta (POS)** para una tienda de mecatos y víveres,
desarrollada con **Angular 18** como proyecto formativo del programa **ADSO** del SENA.

![Pantalla de acceso](docs/imagenes/captura-login.png)

---

## 📚 Evidencias SENA relacionadas

| Código | Actividad |
|---|---|
| **GA5-220501095-AA1-EV03** | Evidencia inicial del proyecto |
| **GA7-220501096-AA4-EV01** | Verificación de Procedimientos para la Definición de Componentes Frontend de la Aplicación |
| **GA7-220501096-AA4-EV02** | Componente Frontend del Proyecto Formativo y Proyectos de Clase |

---

## 🎯 Descripción

El sistema permite administrar la operación diaria de la tienda:

- **Autenticación por roles**: Administrador (acceso total) y Cajero (acceso limitado).
- **Punto de venta**: búsqueda de productos por nombre o código de barras, carrito, métodos de pago (efectivo, transferencia, fiado) y cierre de venta.
- **Inventario**: catálogo de productos, categorías, precios y alertas de stock mínimo.
- **Fiados**: cartera de clientes con crédito, saldos y pagos.
- **Reportes**: indicadores de ventas y comportamiento de los métodos de pago.
- **Dashboard**: resumen ejecutivo con los KPIs del día.

---

## 🧩 Módulos de la aplicación

| Módulo | Componente | Ruta | Dirigido a |
|---|---|---|---|
| Acceso | `LoginComponent` | `/login` | Todos |
| Panel principal | `DashboardComponent` | `/dashboard` | Todos |
| Punto de venta | `VentasComponent` | `/ventas` | Admin y Cajero |
| Inventario | `InventarioComponent` | `/inventario` | Solo Admin |
| Fiados | `FiadosComponent` | `/fiados` | Admin y Cajero |
| Reportes | `ReportesComponent` | `/reportes` | Solo Admin |
| Menú lateral | `SidebarComponent` | — | Todos |

---

## 🛠 Tecnologías

- **Angular 18** – componentes *standalone*, *signals*, enrutamiento con carga diferida (*lazy loading*).
- **HTML5** – estructura y semántica de cada vista.
- **CSS3 / SCSS** – estilos globales y encapsulados por componente, sin librerías externas.
- **JavaScript / TypeScript 5.4** – lógica de negocio, estado reactivo y validación de tipos.

---

## ▶️ Requisitos y ejecución

```bash
# Requisitos: Node.js 18 o superior (probado con Node 22 LTS)
npm install      # instala las dependencias
ng serve         # arranca el servidor de desarrollo
```

Luego abre **http://localhost:4200**

Build de producción:

```bash
ng build --configuration production
# Salida: dist/tienda-mecato/browser/
```

### Credenciales de prueba

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | `admin@tienda.local` | `admin123` |
| Cajero | cualquier correo válido | mínimo 6 caracteres |

---

## 📁 Estructura del proyecto

```
tienda-mecato/
├── docs/                      # Documentación del proyecto
│   ├── README.md              # Índice de documentación
│   ├── 01-manual-de-usuario.md
│   ├── 02-componentes-frontend.md
│   ├── 03-verificacion-tecnica.md
│   ├── evidencias/            # Evidencias SENA (.docx / .pdf)
│   └── imagenes/              # Capturas de pantalla
├── src/
│   ├── index.html             # Página base (HTML)
│   ├── styles.scss            # Estilos globales (CSS)
│   ├── main.ts                # Arranque de la app (JavaScript)
│   └── app/
│       ├── core/
│       │   ├── guards/        # auth.guard.ts (protección de rutas)
│       │   └── services/      # auth.service.ts (sesión y roles)
│       ├── models/index.ts    # Interfaces de datos
│       ├── pages/
│       │   ├── login/  dashboard/  ventas/
│       │   ├── inventario/  fiados/  reportes/
│       └── shared/sidebar/    # Componente reutilizable
├── angular.json  package.json  tsconfig.json
├── README.md  DEPLOY.md  CHANGELOG.md
└── vercel.json  netlify.toml   # configuración de despliegue
```

---

## ✅ Estado de verificación

| Verificación | Resultado |
|---|---|
| `npm install` | ✅ 856 paquetes instalados |
| `ng build` | ✅ Compila sin errores (≈ 336 KB) |
| `ng serve` | ✅ Responde HTTP 200 en el puerto 4200 |

Detalle completo en **[docs/03-verificacion-tecnica.md](docs/03-verificacion-tecnica.md)**.

---

## 🌐 Publicación

| Recurso | Enlace |
|---|---|
| Código fuente (GitHub) | https://github.com/MR-H95/tienda-mecato |
| Aplicación en vivo (Netlify) | https://tienda-mecato.netlify.app |
| API REST de productos | https://github.com/MR-H95/tienda-mecato-api |

---

## 📖 Documentación

- [Índice de documentación](docs/README.md)
- [Manual de usuario](docs/01-manual-de-usuario.md)
- [Componentes frontend y justificación técnica](docs/02-componentes-frontend.md)
- [Verificación técnica](docs/03-verificacion-tecnica.md)
- [Guía de despliegue](DEPLOY.md)
- [Registro de cambios](CHANGELOG.md)

---

## 📄 Licencia

Proyecto académico de uso educativo – SENA, programa ADSO.
