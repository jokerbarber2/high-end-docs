# Design System

> Convenciones de CSS: variables `--light-*` / `--dark-*`, modo light/dark, patrón de widgets del dashboard, uso de MUI y Bootstrap.

## Ruta

`interno` — `src/assets/css-generated/variables.css` (tokens), `src/assets/css/*.css` (globales), `src/components/theme/Barberlytics/*.css` (theme), `tokens/` (fuente de tokens).

## Fuentes de estilos

La app **no** usa `ThemeProvider` de MUI (no hay `createTheme`). El sistema de diseño se compone por:

1. **CSS variables** generadas por Style Dictionary → `src/assets/css-generated/variables.css`.
2. **Hojas globales** en `src/assets/css/` (Template, TemplateDark, BoldFramework, App, ColorSelection, TeamBarbers, TeamFeatures, BoldFilesUpload, BoldInputPhone, index).
3. **Hojas del "theme Barberlytics"** en `src/components/theme/Barberlytics/style.css` + `dark-style.css` + `css/login.css` + `css/buttons.css`.
4. **Hojas de módulos** conviven al lado de cada componente (`components/**/*.css` — la mayoría de screens tiene un CSS propio).
5. **Componentes MUI** con estilo default + overrides puntuales (`sx`, `className`).
6. **Clases utilitarias Bootstrap** (`row`, `col-md-*`, `d-flex`, `dropdown`, etc.) — se usan en todo el proyecto vía `react-bootstrap` y `BoldFramework.css`.
7. **Iconos FontAwesome** cargados desde `assets/css/fontawesome/css/all.min.css`.

## Design tokens (`variables.css`)

Generado con **Style Dictionary** (`devDependency: style-dictionary ^3.8.0`). Header del archivo:

```css
/**
 * Do not edit directly
 * Generated on Tue, 20 Jun 2023 09:53:06 GMT
 */
```

**No editar a mano**: la fuente son los tokens en `tokens/` (a nivel raíz del repo). Para regenerar, ejecutar el script de style-dictionary correspondiente.

### Convención de naming

`--<mode>-<category>-<subcategory>-<index>`

- `<mode>`: `light` o `dark`.
- `<category>`: `primary`, `secondary`, `status`, `text`, `neutral`, `background`, `elements`, `services`, `gradient`, `font-*`, `line-heights`, `letter-spacing`, `<N>-px`, etc.
- `<subcategory>` / `<index>`: variantes numeradas.

### Ejemplos representativos

**Modo light**:
```css
--light-primary-yellow-1: #F0B669;
--light-primary-yellow-2: #E8901B;
--light-primary-blue-1:   #3165CC;
--light-primary-blue-2:   #254C99;
--light-secondary-orange: #FDA93D;
--light-secondary-red:    #E02F51;
--light-secondary-green:  #7AC736;
--light-status-success:   #02B15A;
--light-status-warning:   #967002;
--light-status-error:     #FF0000;
--light-text-text-1:      #000000;
--light-text-text-2:      #37465a;
--light-text-text-3:      #ffffff;
--light-neutral-gray-1:   #666666;
--light-neutral-gray-2:   #a4a4a4;
--light-neutral-gray-3:   #d8d8d8;
--light-background-background-1: #ffffff;
--light-background-background-2: #F7F8FA;
--light-elements-elements-1..15: /* bordes y superficies */
--light-services-<color>-<color>-<N>: /* paleta para categorias de servicios */
```

**Modo dark** — mismos nombres con prefijo `--dark-*`:
```css
--dark-primary-yellow-1: #F5BD74;
--dark-primary-blue-1:   #7399e5;
--dark-text-text-1:      #ffffff;
--dark-text-text-3:      #000000;
--dark-background-background-1: #171717;
--dark-background-background-2: #1C1C1C;
--dark-status-success:   #03CC68;
--dark-status-error:     #FF0000;
```

### Otras familias

- `--light-<N>-px` — spacing 5..100 en incrementos de 5.
- `--light-font-size-0..14` — 8px..64px.
- `--light-font-weights-source-sans-pro-0..3` — 300/500/700/100 (regular/semi/bold/italic).
- `--light-font-families-source-sans-pro: "Source Sans 3"` — familia principal.
- `--light-services-<hue>-<hue>-<N>` — palette de servicios (green, yellow, blue, orange, purple, violet). Ver `handlerApp.getLabelFromColor` para el mapeo hex→label.
- `--light-gradient-gradient-blue: linear-gradient(180deg, #3165cc8f 0%, #3165cc14 100%)`.

## Modo light / dark

Se implementa por **clase en el `<html>`**:

- `<html class="">` → variables `--light-*` activas.
- `<html class="dark">` → variables `--dark-*` activas.

### Selección

En `Init.jsx#handleDarkMode` y `Container.jsx#useEffect`:

```js
const isDarkMode = window.matchMedia('(prefers-color-scheme: dark)').matches;
const theme = localStorage.getItem("theme"); // "dark" | "light" | null
htmls[0].className = theme ?? (isDarkMode ? 'dark' : '');
```

### Cambio manual

`DropdownProfile.jsx` tiene un `<Switch/>` MUI de dark-mode que hace:

```js
localStorage.setItem("theme", "dark"); document.querySelector("html").classList.add("dark");
localStorage.setItem("theme", "light"); document.querySelector("html").classList.remove("dark");
```

### Convención de uso en CSS

Las hojas usan directamente `var(--light-*)` **en todos lados**. Para reglas dark-mode, se abre un selector `html.dark` que reemplaza con `var(--dark-*)`. Ejemplo típico:

```css
.card {
    background-color: var(--light-background-background-1);
    color: var(--light-text-text-1);
}
html.dark .card {
    background-color: var(--dark-background-background-1);
    color: var(--dark-text-text-1);
}
```

Ver `src/components/theme/Barberlytics/style.css` y `dark-style.css` para el patrón completo.

## Familias de hojas globales

- `assets/css/Template.css` — reset y clases base históricas.
- `assets/css/TemplateDark.css` — overrides dark del template base.
- `assets/css/BoldFramework.css` — utilidades tipo Bootstrap (containers, spacing, aside, cards, formularios).
- `assets/css/App.css` — clases app-level.
- `assets/css/ColorSelection.css` — selectores de color.
- `assets/css/TeamBarbers.css`, `TeamFeatures.css` — específicos de módulos.
- `assets/css/BoldInputPhone.css`, `BoldFilesUpload.css` — componentes de input.
- `assets/css/fontawesome/*` — icons.
- `components/Migrar/assets/reset-styles.css` — reset adicional.
- `components/Migrar/assets/barber-styles.css` — estilos "Migrar" (rebranding/rediseño en curso).

Todos se importan una única vez desde `src/index.js` o desde `Init.jsx`.

## Patrón de widgets del dashboard

Los widgets viven bajo `src/components/Migrar/screens/Dashboard/widgets/`. Convenciones observadas:

- Cada widget es un componente autónomo con su `.css` colocalizado.
- Reciben datos por props (o los cargan con `useFetch`).
- Usan `Recharts` para gráficos (`recharts ^2.15.1`).
- Estilo de tarjeta: fondo `var(--light-background-background-1)`, bordes con `--light-elements-*`, padding y radios definidos en las hojas de módulo.
- Chips y estados: se usan clases pre-existentes en `handlerApp.ChipCustomer` y `ChipActive` (`.chips.type-*`).

## Convenciones de componentes

### MUI

- Se usan directo sin ThemeProvider. Cuando se necesita un color específico se pasa vía `sx={{ bgcolor: "var(--light-primary-blue-1)" }}` o className custom.
- Componentes más frecuentes: `TextField`, `Switch`, `CircularProgress`, `Skeleton`, `Autocomplete`, `Dialog`.

### Bootstrap

- Layout: `row`, `col-md-*`, `d-flex`, `align-items-*`, `justify-content-*`.
- Componentes: `dropdown` + `dropdown-toggle` + `dropdown-menu` (con `data-bs-toggle="dropdown"` — requiere bootstrap.js activo).
- Estos se sirven vía `react-bootstrap` (Modal, Alert) y las clases utilitarias vienen de `BoldFramework.css` que reimplementa lo esencial.

### FontAwesome

Los iconos se usan siempre con la sintaxis `<i className="fa-regular fa-<name>" />`. Cargados desde `all.min.css` local en `assets/css/fontawesome/`.

## Colores del proyecto (fast reference)

| Propósito | Token light | Token dark |
|-----------|-------------|------------|
| Superficie principal | `--light-background-background-1` (#fff) | `--dark-background-background-1` (#171717) |
| Superficie secundaria | `--light-background-background-2` (#F7F8FA) | `--dark-background-background-2` (#1C1C1C) |
| Texto principal | `--light-text-text-1` (#000) | `--dark-text-text-1` (#fff) |
| Texto secundario | `--light-text-text-2` (#37465a) | `--dark-text-text-2` (#d5dce5) |
| Brand yellow | `--light-primary-yellow-1` (#F0B669) | `--dark-primary-yellow-1` (#F5BD74) |
| Brand blue | `--light-primary-blue-1` (#3165CC) | `--dark-primary-blue-1` (#7399e5) |
| Success | `--light-status-success` (#02B15A) | `--dark-status-success` (#03CC68) |
| Error | `--light-status-error` (#FF0000) | `--dark-status-error` (#FF0000) |

## Notas / hallazgos

- `--light-soft`, `--light-soft-down`, `--light-hard` aparecen como `[object Object]` — probablemente shadows que Style Dictionary no serializó bien. Verificar si están en uso; si no, filtrarlas del build.
- `--light-endHour` no existe (fallback `endHour` es solo un default de `AppContext`, no un token). Las horas de trabajo se guardan por sucursal.
- La carpeta `tokens/` es la fuente para regenerar `variables.css`; cualquier ajuste de branding debería empezar ahí. Si se desea automatizar la regeneración en el build, agregar un script npm que ejecute style-dictionary antes de `react-scripts build`.
- **Sin `ThemeProvider` MUI** — no se pueden overridear tipografía/paleta MUI globalmente. Si se necesitan cambios masivos en MUI, agregar un `ThemeProvider` en `App.jsx` con `createTheme({ palette: { primary: { main: 'var(--light-primary-blue-1)' } } })`. (Ojo: MUI requiere colores estáticos, no `var()`.)

## Enlaces

- `[[Architecture]]`
- `[[Tech Stack]]`
