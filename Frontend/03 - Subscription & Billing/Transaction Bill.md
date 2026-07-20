# Transaction Bill

## Ruta

`/transaction-bill/:id`

## Funcional

### Descripción
Pantalla pública (accedida usualmente por link compartido al cliente) que muestra el detalle completo de una factura del POS: información del cliente, ítems facturados con hora y descuentos, propina, cargos, subtotal, impuestos y total. Permite descargar la factura en PDF.

### Flujos
1. El usuario abre `/transaction-bill/:id` (típicamente desde un link enviado por email/SMS al cliente).
2. Al montar, `GET /transaction/:id` carga los datos (`data[0]`).
3. Se renderiza el recibo con:
   - Header: nombre del cliente, teléfono, email.
   - Encabezado de factura: `bill_payment_reference`, fecha.
   - Lista de `details` (concepto, hora, monto, descuento).
   - Filas de propina (`bill_tip_total`), cargo por tarjeta (`bill_fee_total`), subtotal (`bill_subtotal`).
   - Iteración de `bill_taxes_object` (nombre e importe de cada impuesto).
   - Total (`bill_total_paid`) y método de pago (`bill_payment_method`).
4. Botón "Download" → `GET /transaction/download/:id` con `responseType: 'blob'`; se genera un blob URL y se dispara la descarga como `Invoice_${id}.pdf`.

**Flujos alternativos / edge cases**
- Cambio de idioma ES/EN.
- Botón flotante de ayuda → nav relativa a `contact` (probablemente rota — no existe `/transaction-bill/:id/contact`; ver notas).
- Si el request GET falla, la pantalla queda con datos vacíos y sin mensaje de error.

### Roles con acceso
- Público (con `:id` válido) — sí
- Clientes finales de la barbería — sí
- No hay verificación de sesión.

### Sub-funcionalidades / acciones
- Ver factura completa.
- Descargar PDF de la factura.
- Cambio de idioma.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `{urlBackend}/transaction/:id` | On mount | Devuelve `data[0]` con la estructura completa de la factura (cliente, `details`, taxes, totales, fechas). |
| GET   | `{urlBackend}/transaction/download/:id` | Botón "Download" | `responseType: 'blob'`. Se descarga como `Invoice_${id}.pdf`. |

---

## Técnico

### Componentes
- `src/components/pages/TransactionBill/TransactionBillScreen.jsx` — pantalla completa.
- `ButtonPrimary`.

### Estado y contextos
- `useState`: `loader`, `language`, `data`.
- `useParams` para `:id`.
- `useTranslation`.

### Dependencias externas
- `axios`, `react-i18next`, MUI.

### Notas de implementación
- **Bug**: el botón flotante de ayuda hace `nav('contact')` — como esta ruta no está anidada bajo `/authenticate`, resolvería a `/transaction-bill/contact` que no existe. **[verificar]** intención del comportamiento.
- La descarga usa `document.createElement('a')` sin `link.remove()` — el nodo queda huérfano en el DOM.
- Sin manejo de error visible al usuario cuando falla la carga o descarga (solo `console.error`).
- Enlaces cruzados: relacionado con [[POS Checkout]] (en carpeta 06 - POS & Payroll).
