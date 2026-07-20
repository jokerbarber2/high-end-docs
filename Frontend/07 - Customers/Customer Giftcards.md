# Customer Giftcards

## Ruta

`/customers/view/:id/giftcards`

## Funcional

### Descripción
Lista las giftcards asociadas a un cliente, separadas por dos pestañas: **Bought** (compradas por el cliente) y **Given** (recibidas como regalo). Cada tarjeta muestra código enmascarado, valor formateado y estado (Charged / Pending) según `giftcard_consumed`.

### Flujos
1. On mount se llama `GET customers/:id/giftcards`.
2. Los datos se filtran localmente por `giftcard_type`: `bought` vs `receiver`.
3. Se muestra `TabFilters` con las dos opciones.
4. Cada giftcard "bought" es clickeable y navega a `/giftcards/view/:id` (ver [[Giftcard View]]).
5. Si no hay datos, `EmptyState`.

**Flujos alternativos / edge cases**
- Acciones del dropdown (edit, message, call, create giftcard, appointment, sale, add family, delete) están definidas pero con endpoints placeholder — hay TODOs por vincular.

### Roles con acceso
Se muestra al acceder desde la vista del cliente. Los permisos concretos dependen de `app.permissions` (no se filtra en este componente actualmente).

### Sub-funcionalidades / acciones
- Cambiar tab Bought / Given.
- Navegar al detalle de giftcard (solo bought).
- Acciones dropdown: la mayoría son placeholders.

---

## Técnico

### Componentes
- `src/components/pages/Customers/CustomersGiftCards.jsx` — pantalla.
- `src/components/pages/Customers/Navbar.jsx` — navegación secundaria del cliente.
- `atoms/Tabs/TabFilters` — chips Bought/Given.
- `atoms/Cards/Customer/Giftcard/CardWithButtonRight` — tarjeta con acción a la derecha.
- `Migrar/componentes/emptyState/EmptyState` + `ListEmptyState.giftcards`.
- `Migrar/HeaderScreen/HeaderViewScreen`.

### Estado y contextos
- `useState`: `permissions`, `menus`, `data`, `dataBought`, `dataGiven`, `type`, `showResult`.
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp` (`cardNumberMask`, `formatCurrency`, `getStatusClass`).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `customers/:id/giftcards` | On mount | Devuelve todas las giftcards del cliente. |

### Dependencias externas
- `react-router-dom` (`useParams`, `useNavigate`).

### Notas de implementación
- Filtrado por `giftcard_type === 'receiver'` (given) vs `giftcard_type === 'bought'`.
- Las acciones del dropdown están hardcoded con endpoints placeholder — algunas comentadas.
- Enlaces cruzados: [[Customer View (Tabs)]], [[Giftcard View]].
