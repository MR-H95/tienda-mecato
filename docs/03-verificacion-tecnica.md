# ✅ Verificación técnica del proyecto

**Fecha de verificación:** 27 de noviembre de 2026
**Responsable:** Aprendiz – programa ADSO (SENA)
**Proyecto:** Tienda Mecato – Sistema de Gestión (Angular 18)

---

## 1. Entorno de verificación

| Elemento | Valor |
|---|---|
| Sistema operativo | Fedora Linux 45 (Workstation) |
| Node.js | v22.14.0 LTS |
| npm | 10.9.2 |
| Angular CLI | 18 (vía `npx ng`) |
| TypeScript | 5.4 |
| Navegador de prueba | Firefox (headless) |
| Editor | Visual Studio Code |

---

## 2. Comandos ejecutados y resultados

### 2.1. Instalación de dependencias
```bash
npm install
```
**Resultado:** ✅ `added 856 packages in 3m` (sin errores; solo advertencias de paquetes deprecados del ecosistema Angular).

### 2.2. Compilación de producción
```bash
ng build
```
**Resultado:** ✅ `Application bundle generation complete. [10.322 seconds]`

```
Initial chunk files        | Raw size | Estimated transfer
chunk-KKYNBJNJ.js          | 144.96 kB|      42.26 kB
chunk-OWCDFPT3.js          |  83.34 kB|      20.81 kB
main-AJVUDLEZ.js           |  64.12 kB|      16.89 kB
polyfills-FFHMD2TL.js      |  34.52 kB|      11.28 kB
styles-D7AUIUWZ.css        |   5.50 kB|       1.49 kB
                          | ---------
Initial total              | 336.76 kB|      94.26 kB

Lazy chunks:
ventas-component     9.96 kB   inventario-component  5.47 kB
reportes-component   8.01 kB   login-component       5.45 kB
fiados-component     6.15 kB   dashboard-component   3.72 kB
app-component       118 bytes
```

### 2.3. Ejecución en modo desarrollo
```bash
ng serve --port 4200
```
**Resultado:** ✅ `Application bundle generation complete. [4.093 seconds]`
y respuesta del servidor:

```
HTTP/1.1 200 OK
Content-Type: text/html
```

### 2.4. Verificación visual
Se capturó la pantalla de acceso con Firefox en modo headless sobre `http://localhost:4200`:
→ `docs/imagenes/captura-login.png`

---

## 3. Errores detectados y corregidos

La primera compilación del proyecto presentó **4 errores de plantilla** que impidieron el build.
Todos fueron corregidos sin alterar la funcionalidad:

| N° | Archivo | Línea | Error reportado | Corrección aplicada |
|---|---|---|---|---|
| 1 | `src/app/pages/inventario/inventario.component.html` | 4 | `NG5002: Bindings cannot contain assignments` – no se permiten funciones flecha (`=>`) dentro de las plantillas HTML de Angular | Se creó el *signal* `alertasTexto` en `inventario.component.ts` y la plantilla ahora llama `{{ alertasTexto() }}` |
| 2 | `src/app/pages/inventario/inventario.component.html` | 40 | `NG8002: Can't bind to 'aria-label'` – un atributo con interpolación se compila como *binding* de propiedad | Cambiado a `[attr.aria-label]="'Stock crítico: ' + p.stockActual + ' unidades'"` |
| 3 | `src/app/pages/ventas/ventas.component.html` | 63 | `NG8002: Can't bind to 'aria-label'` (input de cantidad) | Cambiado a `[attr.aria-label]="'Cantidad de ' + item.producto.nombre"` |
| 4 | `src/app/pages/ventas/ventas.component.html` | 69 | `NG8002: Can't bind to 'aria-label'` (botón quitar) | Cambiado a `[attr.aria-label]="'Quitar ' + item.producto.nombre"` |

> **Lección aprendida:** en Angular, los atributos `aria-*` que contienen interpolación `{{ }}`
> deben declararse con `[attr.nombre]`, y la lógica con funciones flecha debe resolverse en la
> clase del componente, no dentro de la plantilla.

---

## 4. Procedimientos de definición de componentes verificados

| N° | Procedimiento verificado | Criterio de aceptación | Evidencia (archivo) | Resultado |
|---|---|---|---|---|
| 1 | Creación del componente raíz | Componente contenedor con selector `app-root` declarado como *standalone* | `src/app/app.component.ts` | ✅ Cumple |
| 2 | Definición de la plantilla HTML externa | Cada componente referencia su `.html` mediante `templateUrl` | `app.component.html`, `ventas.component.html` | ✅ Cumple |
| 3 | Definición de estilos por componente | Cada componente referencia su `.scss` mediante `styleUrl` | `ventas.component.scss`, `styles.scss` | ✅ Cumple |
| 4 | Encapsulamiento de estilos | Los estilos de una página no afectan a las demás | `src/styles.scss` y `*.component.scss` | ✅ Cumple |
| 5 | Etiquetas semánticas y accesibilidad | Uso de `nav`, `aside`, `input`, `button` y atributos `aria-label` | `sidebar.component.html`, `ventas.component.html` | ✅ Cumple |
| 6 | Definición de modelos de datos | Interfaces TypeScript que tipan la información | `src/app/models/index.ts` | ✅ Cumple |
| 7 | Programación de la lógica en JavaScript | *signals*, `computed` y métodos de negocio | `ventas.component.ts`, `auth.service.ts` | ✅ Cumple |
| 8 | Enrutamiento con carga diferida | Rutas declaradas con `loadComponent` | `src/app/app.routes.ts` | ✅ Cumple |
| 9 | Protección de rutas por rol | Guardas que impiden el acceso no autorizado | `src/app/core/guards/auth.guard.ts` | ✅ Cumple |
| 10 | Reutilización de componentes | El menú se usa en todas las páginas autenticadas | `shared/sidebar` + `app.component.html` | ✅ Cumple |
| 11 | Comunicación de datos en la vista | Interpolaciones `{{ }}`, propiedades `[ ]`, eventos `( )` y `ngModel` | `ventas.component.html`, `sidebar.component.html` | ✅ Cumple |
| 12 | Formularios de entrada | Los formularios capturan y validan datos | `login.component.html`, `ventas.component.html` | ✅ Cumple |
| 13 | Configuración del proyecto y compilación | Existe configuración de compilación y despliegue | `angular.json`, `package.json`, `vercel.json`, `netlify.toml` | ✅ Cumple |
| 14 | Ejecución de la aplicación | Compila y se visualiza sin errores en el navegador | `ng build` + `ng serve` (HTTP 200) | ✅ Cumple |

**Resultado global: 14 de 14 procedimientos verificados – CUMPLE.**

---

## 5. Cómo reproducir la verificación

```bash
# 1. Requisitos: Node.js 18+ (probado con Node 22 LTS)
node -v

# 2. Instalar dependencias
npm install

# 3. Compilar (debe terminar sin errores)
npx ng build

# 4. Ejecutar en modo desarrollo
npx ng serve --port 4200
# Abrir http://localhost:4200
```

---

## 6. Conclusiones

1. La aplicación **compila y se ejecuta sin errores** en el entorno Linux con Node.js 22.
2. Los **14 procedimientos** de definición de componentes frontend **cumplen** con el criterio de aceptación.
3. Se detectaron y corrigieron **4 defectos** en las plantillas HTML, aplicando las buenas prácticas de Angular (`[attr.aria-*]` y lógica fuera de la plantilla).
4. La arquitectura de **componentes standalone con carga diferida y guardas por rol** garantiza mantenibilidad, seguridad y buenas prácticas de frontend.
