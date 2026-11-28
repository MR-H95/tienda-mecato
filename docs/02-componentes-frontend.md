# 🧩 Componentes frontend de la aplicación

Documento asociado a la evidencia **GA7-220501096-AA4-EV01** –
*Verificación de Procedimientos para la Definición de Componentes Frontend de la Aplicación*.

---

## 1. ¿Qué es un componente frontend?

Es la unidad básica de construcción de la interfaz: combina una **plantilla HTML** (estructura),
una **hoja de estilos CSS/SCSS** (apariencia) y un archivo **TypeScript/JavaScript** (comportamiento).

En Angular cada componente vive en su propia carpeta con tres archivos:

```
src/app/pages/ventas/
├── ventas.component.ts    # Lógica (JavaScript/TypeScript)
├── ventas.component.html  # Estructura (HTML)
└── ventas.component.scss  # Estilos (CSS/SCSS)
```

---

## 2. Componentes definidos

| Módulo / Página | Componente Angular | Ruta del archivo | Función principal |
|---|---|---|---|
| Raíz de la aplicación | `AppComponent` | `src/app/app.component.*` | Contenedor general: barra superior con la fecha, menú lateral y punto de salida del enrutador. |
| Menú lateral | `SidebarComponent` | `src/app/shared/sidebar/*` | Navegación principal, muestra el menú según el rol y permite cerrar sesión. |
| Acceso | `LoginComponent` | `src/app/pages/login/*` | Formulario de autenticación y selección de rol. |
| Panel principal | `DashboardComponent` | `src/app/pages/dashboard/*` | Indicadores resumidos: ventas del día, stock bajo y cartera de fiados. |
| Punto de venta | `VentasComponent` | `src/app/pages/ventas/*` | Búsqueda de productos, carrito, métodos de pago y cierre de la venta. |
| Productos | `InventarioComponent` | `src/app/pages/inventario/*` | Consulta, creación y edición de productos, categorías y stock. |
| Clientes | `FiadosComponent` | `src/app/pages/fiados/*` | Gestión de clientes con crédito, saldos y pagos. |
| Análisis | `ReportesComponent` | `src/app/pages/reportes/*` | Reportes de ventas y comportamiento de los métodos de pago. |
| Servicio de sesión | `AuthService` | `src/app/core/services/auth.service.ts` | Mantiene el estado del usuario y el rol con *signals*. |
| Guardas de rutas | `authGuard` / `adminGuard` | `src/app/core/guards/auth.guard.ts` | Controla el acceso a las rutas según sesión y rol. |
| Modelos de datos | Interfaces TypeScript | `src/app/models/index.ts` | Define `Usuario`, `Producto`, `Cliente`, `Venta`, `Compra` e `ItemCarrito`. |

---

## 3. Por qué se usó HTML, CSS y JavaScript

> **Aclaración:** la instrucción de la evidencia menciona “java”. En este proyecto la tecnología
> utilizada es **JavaScript** (escrito sobre su superset tipado **TypeScript**), que es el lenguaje
> oficial de Angular. Java no se emplea en el frontend de esta aplicación.

### 3.1. HTML (HyperText Markup Language)
**Por qué:** es el estándar que define la estructura y el significado de la página web, y es el
lenguaje que interpreta el navegador. Angular lo extiende con directivas `@if` / `@for`,
interpolaciones `{{ }}` y propiedades `[ ]` para dibujar la vista a partir de los datos.
Se usaron etiquetas semánticas (`nav`, `aside`, `input`, `button`) y atributos `aria-*` para accesibilidad.

**Módulos:** `index.html`, y los `.component.html` de login, dashboard, ventas, inventario,
fiados, reportes, app y sidebar.

### 3.2. CSS (Cascading Style Sheets)
**Por qué:** define la presentación visual (colores, tipografía, espaciados, disposición con *flexbox*).
El proyecto usa **SCSS**, que permite variables, anidamiento y reutilización de estilos, y Angular
encapsula los estilos de cada componente para que no se contaminen entre sí. No se usaron librerías
externas de interfaz para mantener el proyecto liviano.

**Módulos:** `styles.scss` (variables globales y layout) y los `.component.scss` de cada módulo.

```scss
:root {
  --verde:   #39A900;
  --rojo:    #E24B4A;
  --gris-bg: #f5f5f2;
}
.page-layout { display: flex; height: 100vh; overflow: hidden; }
```

### 3.3. JavaScript (TypeScript)
**Por qué:** JavaScript es el único lenguaje que ejecutan los navegadores, por lo que es
imprescindible para la interactividad. En TypeScript se escribe con verificación de tipos, lo que
aporta autocompletado y detección temprana de errores al manipular productos, ventas y saldos.
Angular aporta *signals* para manejar el estado de forma reactiva.

**Módulos:**

| Archivo | Lógica que implementa |
|---|---|
| `ventas.component.ts` | Carrito, búsqueda, total y cierre de la venta (`signal`, `computed`, `agregar`, `quitar`, `cobrar`) |
| `inventario.component.ts` | Catálogo de productos, filtro por categoría y alertas de stock |
| `fiados.component.ts` | Saldos y pagos de clientes con crédito |
| `reportes.component.ts` | Agregación de datos para los indicadores |
| `dashboard.component.ts` | Cálculo de los KPIs del panel |
| `login.component.ts` | Captura del formulario y llamada al servicio de sesión |
| `core/services/auth.service.ts` | Estado global del usuario y del rol |
| `core/guards/auth.guard.ts` | Protección de rutas |
| `models/index.ts` | Interfaces que tipan los datos de todos los módulos |

---

## 4. Resumen: tecnología ↔ módulo

| Tecnología | Rol en la aplicación | Módulo(s) donde se usa | Justificación |
|---|---|---|---|
| **HTML5** | Estructura y semántica | `index.html` + los 8 componentes `.html` | Estándar del navegador; aporta accesibilidad y SEO. |
| **CSS3 / SCSS** | Apariencia e identidad visual | `styles.scss` + `.component.scss` de cada módulo | Separa diseño de lógica; variables y encapsulamiento por componente. |
| **JavaScript / TypeScript** | Interactividad, estado y lógica | `.component.ts`, `core/services`, `core/guards`, `models` | Único lenguaje ejecutado por los navegadores; TypeScript añade tipos y seguridad. |
| **Angular 18** | Integración de las tres tecnologías | Toda la aplicación | Componentes reutilizables, enrutamiento y mantenibilidad. |

---

## 5. Fragmentos de código representativos

### Definición de un componente
```typescript
@Component({
  selector: 'app-ventas',
  standalone: true,
  imports: [CommonModule, FormsModule],
  templateUrl: './ventas.component.html',
  styleUrl: './ventas.component.scss'
})
export class VentasComponent {
  busqueda = signal('');
  carrito  = signal<ItemCarrito[]>([]);
  total = computed(() => this.carrito().reduce((a, i) => a + i.subtotal, 0));
}
```

### Protección de rutas
```typescript
export const adminGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  if (auth.isAdmin()) return true;
  router.navigate(['/dashboard']);
  return false;
};
```

### Menú dinámico por rol
```typescript
navItems = computed(() =>
  this.NAV_ITEMS.filter(n => !n.adminOnly || this.auth.isAdmin())
);
```

---

## 6. Procedimientos de definición verificados

| N° | Procedimiento | Evidencia | Resultado |
|---|---|---|---|
| 1 | Creación del componente raíz | `app.component.ts` | ✅ Cumple |
| 2 | Plantilla HTML externa con `templateUrl` | `*.component.html` | ✅ Cumple |
| 3 | Estilos por componente con `styleUrl` | `*.component.scss` | ✅ Cumple |
| 4 | Encapsulamiento de estilos | `styles.scss` + locales | ✅ Cumple |
| 5 | Etiquetas semánticas y accesibilidad | `sidebar`, `ventas` | ✅ Cumple |
| 6 | Modelos de datos | `models/index.ts` | ✅ Cumple |
| 7 | Lógica en JavaScript | `ventas.component.ts`, `auth.service.ts` | ✅ Cumple |
| 8 | Enrutamiento con carga diferida | `app.routes.ts` | ✅ Cumple |
| 9 | Protección de rutas por rol | `auth.guard.ts` | ✅ Cumple |
| 10 | Reutilización de componentes | `shared/sidebar` | ✅ Cumple |
| 11 | Comunicación de datos en la vista | `{{ }}`, `[ ]`, `( )`, `ngModel` | ✅ Cumple |
| 12 | Formularios de entrada | `login`, `ventas` | ✅ Cumple |
| 13 | Configuración de compilación | `angular.json`, `package.json` | ✅ Cumple |
| 14 | Ejecución (`ng serve` / `ng build`) | Ver [verificación técnica](03-verificacion-tecnica.md) | ✅ Cumple |
