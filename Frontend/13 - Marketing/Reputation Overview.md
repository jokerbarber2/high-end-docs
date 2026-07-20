# Reputation Overview

## Ruta

`interno` — módulo agrupador; la pantalla operativa vive en [[Customer Reputation]] (`/customer/reputation`).

## Funcional

### Descripción
Reputation es la estrategia de Barberlytics para capturar, medir y responder a la satisfacción del cliente. Se traduce en tres capas:

1. **Encuestas post-cita** — el cliente recibe un mail/push cuando su cita termina (configurable en `Settings > Client Satisfaction` — enlace en `/client-satisfaction`, sin pantalla en este release).
2. **Registro manual de feedback** — el equipo puede crear entradas de reputación por cliente (positivo/negativo, comentario, categoría). Ver [[Customer Reputation]].
3. **Dashboard de reputación** — indicadores de NPS y frecuencia de reseñas dentro del dashboard general.

### Estrategia
- **Owner y managers** revisan el listado de reseñas para detectar barberos con score bajo o comentarios recurrentes.
- Se usa como insumo de retención junto a los KPIs de `Health Score` y `Client Risk Alerts` del dashboard AI.
- La reputación **no** se publica automáticamente a Google/Facebook; es interna hasta que el equipo decide qué hacer con ella (responder, contactar al cliente, ofrecer descuento).

### Flujos
1. Cliente termina cita → notificación (email/push) le pide calificar.
2. Cliente responde (canal externo, si es implementado en móvil) o el recepcionista captura la respuesta en `/customer/reputation/create`.
3. Owner entra a `/customer/reputation` a revisar histórico.
4. Datos alimentan métricas del dashboard.

### Roles con acceso
- **Owner / Admin / Manager** — sí (crear, ver, editar).
- **Receptionist** — sí, según permisos (capturar respuestas).
- **Barbers** — pueden ver su propia reputación (según el rol y filtros aplicados).

### Sub-funcionalidades / acciones
- Ver listado de reseñas.
- Crear/editar reseñas manuales.
- Filtrar por barbero, período, tipo (positiva / negativa).

---

## Técnico

### Componentes
- `src/components/pages/CustomerReputation/CustomerReputation.jsx` — listado.
- `src/components/pages/CustomerReputation/CustomerReputationForms.jsx` — formulario.
- `src/components/pages/CustomerReputation/CustomerReputationView.jsx` — detalle.
- Widgets del dashboard (`Home.jsx`) — Health Score / Client Risk Alerts.

### Estado y contextos
- Estándar: `AppContext`, `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `customer/reputation` | Al listar | — |
| POST  | `customer/reputation` | Al crear | — |
| PUT   | `customer/reputation/:id` | Al editar | — |
| DELETE| `customer/reputation/:id` | Al borrar | — |

### Dependencias externas
- Ninguna integración externa activa. Los emails de satisfacción los envía el backend con su propia plantilla (sin SendGrid/Mailchimp visible desde el frontend).

### Notas de implementación
- El enlace `/client-satisfaction` en `SettingsScreen` no tiene ruta configurada en `Router.jsx` — pendiente de implementación.
- Enlaces cruzados: [[Customer Reputation]], [[Channels]], [[Notifications Center]].
