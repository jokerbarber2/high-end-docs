# Dashboard — Widgets

## Ruta

`interno` — componentes reutilizados en toda la sección de dashboard.

## Funcional

### Descripción
Set de 4 widgets visuales que reemplazan/estandarizan los pie charts y listas del dashboard. Todos soportan estados `loading` y `empty` de forma consistente, se traducen automáticamente y usan las variables CSS del design system (`--light-*`).

Los widgets se consumen desde [[Business Tab]], [[Customers Tab]], [[Barbers Tab]], [[Marketing Tab]] y [[AI Insights Tab]] (indirectamente).

### Sub-funcionalidades / acciones
- Cada widget puede renderizarse con `loading={true}` para mostrar skeleton.
- Cada widget muestra empty state si no hay data (`emptyText` configurable, default `t("dashboard.noDataYet")`).

---

## Técnico

### Componentes

#### `KpiCard`
`src/components/Migrar/screens/Dashboard/widgets/KpiCard/KpiCard.jsx`

Card simple con valor numérico grande, título y sub-label opcional.

**Props**:
- `title: string` — etiqueta del KPI.
- `value: string | number` — valor principal.
- `subLabel?: string` — texto secundario debajo del valor.
- `icon?: string` — icono fontawesome regular (ej. `"fa-dollar-sign"`).
- `tone?: "default" | "success" | "warning" | "danger"` — color acento.
- `loading?: boolean` — muestra skeleton.
- `emptyText?: string` — texto cuando `value` es null/undefined (default `"—"`).

**Cuándo usar**: mostrar un único número o texto corto (ticket promedio, tasa de retención, transacciones totales, mejor canal).

#### `DonutChart`
`src/components/Migrar/screens/Dashboard/widgets/DonutChart/DonutChart.jsx`

Donut de recharts con total al centro y leyenda lateral con valores.

**Props**:
- `title: string`
- `data: [{name, value, color}]`
- `centerValue?: string | number` — default: suma de los valores.
- `centerLabel?: string`
- `formatValue?: (v:number) => string`
- `loading?, emptyText?`

**Cuándo usar**: pie charts con 3+ categorías donde importa el total (sales, appointments, distributionPayment, schedulingMethod, appointmentsByTypeOfClient).

**Detalle**: `getCenterFontSize()` escala el font-size del centro entre 22px y 11px según la longitud del string, para evitar overflow en el hueco del donut.

#### `RankingBar`
`src/components/Migrar/screens/Dashboard/widgets/RankingBar/RankingBar.jsx`

Lista ordenada con barras horizontales proporcionales al máximo del set y valor inline al final. CSS puro, sin recharts.

**Props**:
- `title: string`
- `items: [{name, value, color?, id?}]`
- `accentColor?: string` — color por defecto si el item no trae color.
- `formatValue?: (v) => string`
- `limit?: number` — top N.
- `loading?, emptyText?, emptyIcon?`

**Cuándo usar**: rankings y breakdowns categóricos largos (income, totalNetTeam, salesServices, salesProducts, digitalChannels, campaignPerformance, conversionByChannel, fovDistribution).

#### `StackedSegmentBar`
`src/components/Migrar/screens/Dashboard/widgets/StackedSegmentBar/StackedSegmentBar.jsx`

Una única barra horizontal dividida en 2-4 segmentos proporcionales con labels debajo.

**Props**:
- `title: string`
- `data: [{name, value, color}]`
- `formatValue?: (v) => string`
- `showPercent?: boolean` — default true.
- `loading?, emptyText?`

**Cuándo usar**: pie charts con pocas categorías (2-4), como `physicalSale`, `appointmentRequestTime`, `barberPreference`, `newVsReturning`.

### Estado y contextos
- Ninguno. Todos los widgets son presentacionales puros.
- Consumen `useTranslation` solo para el texto de fallback (`noDataYet`).

### Endpoints consumidos
- Ninguno. Los datos vienen ya procesados desde el padre.

### Dependencias externas
- `recharts` (sólo `DonutChart`).
- `react-i18next` (empty text).

### Notas de implementación
- Todos escritos con JSDoc completo por `@author Carlos Mendez`.
- Los CSS files están al lado de cada componente (`KpiCard.css`, `DonutChart.css`, etc.).
- Los tonos de `KpiCard` usan la clase `dash-kpi-{tone}` para colorear el valor.
- Enlaces cruzados: [[Widgets Preview]] (ruta oculta para validación), [[Business Tab]], [[Customers Tab]], [[Barbers Tab]], [[Marketing Tab]].
