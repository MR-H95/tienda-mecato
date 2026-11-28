# 📝 Registro de cambios – Tienda Mecato

Formato basado en [Keep a Changelog](https://keepachangelog.com/es/1.1.0/).

---

## [1.1.0] – 2026-11-27

### ✨ Agregado
- Carpeta `docs/` con la documentación completa del proyecto:
  - `docs/README.md` – índice de documentación.
  - `docs/01-manual-de-usuario.md` – manual de uso por módulo y por rol.
  - `docs/02-componentes-frontend.md` – descripción de los componentes y justificación de HTML, CSS y JavaScript (evidencia GA7-220501096-AA4-EV01).
  - `docs/03-verificacion-tecnica.md` – procedimientos verificados, comandos, resultados y conclusiones.
  - `docs/evidencias/` – documentos de entrega en Word y PDF.
  - `docs/imagenes/` – capturas de pantalla de la aplicación.
- `CHANGELOG.md` (este archivo).
- README principal ampliado: descripción, módulos, tecnologías, credenciales, estructura y estado de verificación.

### 🔧 Corregido
- `inventario.component.html` – se eliminó una función flecha dentro de la plantilla (error `NG5002: Bindings cannot contain assignments`), moviendo el cálculo al signal `alertasTexto` en `inventario.component.ts`.
- `inventario.component.html` – atributo `aria-label` con interpolación cambiado a `[attr.aria-label]` (error `NG8002`).
- `ventas.component.html` – mismos cambios en el campo de cantidad y en el botón de quitar producto del carrito (errores `NG8002`).

### ✅ Verificado
- `npm install` → 856 paquetes instalados.
- `ng build` → compilación sin errores (336 KB, 10 s).
- `ng serve` → servidor de desarrollo responde `HTTP 200` en el puerto 4200.
- Captura de pantalla de la pantalla de acceso generada con Firefox en modo headless.

---

## [1.0.0] – 2026-07-22

### ✨ Agregado
- Proyecto inicial con Angular 18 (componentes *standalone* y *signals*).
- Módulos: login, dashboard, ventas (POS), inventario, fiados y reportes.
- Servicio de autenticación (`AuthService`) y guardas de rutas (`authGuard`, `adminGuard`).
- Interfaz de datos en `src/app/models/index.ts`.
- Estilos globales en SCSS sin librerías externas.
- Configuración de despliegue: `vercel.json` y `netlify.toml`.
- Documentación inicial: `README.md` y `DEPLOY.md`.
