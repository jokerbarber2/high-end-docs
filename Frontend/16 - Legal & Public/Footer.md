# Footer

## Ruta

`interno` — componente compartido. Se renderiza embebido en cada pantalla pública que lo necesita (no está centralizado en el layout).

## Funcional

### Descripción
Label de branding "Developed by Webtronick LLC © \<año\>" que aparece en el pie de todas las pantallas públicas (Login, VerifyOTP, ForgotNumber, SignUp, Contact, Terms, Privacy, 404). Incluye un botón flotante `?` que navega a la pantalla de contacto.

### Estructura visual
```
Developed by Webtronick LLC © 2025          [ Company link  |  Help ? ]
```

- **Izquierda**: texto con link a `https://webtronick.com`.
- **Derecha**: link "Company" a Webtronick y/o botón flotante `?` a `/authenticate/contact`.

### Flujos
1. Cualquier pantalla pública renderiza el footer directamente (no vía layout).
2. Click en "Webtronick LLC" → abre `https://webtronick.com` en nueva pestaña.
3. Click en `?` → navega a `/authenticate/contact`.

**Flujos alternativos / edge cases**
- El componente `src/components/organisms/Footer.jsx` existe pero **no siempre se importa**: las pantallas públicas duplican el bloque `<div className="footer-branch">...</div>` inline. Deuda técnica clara.

### Roles con acceso
- **Todos** (público).

---

## Técnico

### Componente
- `src/components/organisms/Footer.jsx` — versión "canónica" pero poco usada. Contenido:
  ```jsx
  <div className="footer-branch">
      <div className="d-flex justify-content-between">
          <span className="light text-gray company">
              Developed by <a className="company-branch-link" ...>Webtronick LLC</a> &copy; {new Date().getFullYear()}
          </span>
          <ul className="important-links">
              <li><a href="https://webtronick.com/" ...>Company</a></li>
          </ul>
      </div>
  </div>
  ```

### Usos inline (bloque duplicado)
Cada uno de estos archivos repite el markup manualmente (con leves variaciones — algunos añaden el botón `?` flotante):
- `src/components/pages/Error404.jsx`
- `src/components/pages/ForgotNumber.jsx`
- `src/components/pages/TermsAndConditionsScreen.jsx`
- `src/components/pages/PrivacyPoliciesScreen.jsx`
- `src/components/pages/SignUp.jsx`
- `src/components/pages/Login.jsx`
- `src/components/pages/VerifyOTP.jsx`
- `src/components/pages/Contact.jsx`

### Estado y contextos
- Ninguno (componente estático).

### Endpoints consumidos
- Ninguno.

### Dependencias externas
- Font Awesome (icono `fa-regular fa-circle-question` para el `?`).

### Notas de implementación
- **Deuda técnica**: consolidar todos los usos inline al componente `<Footer />`.
- El "branch label" (Webtronick LLC) es un requisito de licencia/acuerdo con el proveedor del template base.
- Enlaces cruzados: [[Terms and Conditions]], [[Privacy Policies]], [[404]].
