## Descripción del Cambio

<!-- Explica brevemente qué resuelve este PR y qué módulos toca -->

Closes #

---

## Lista de Verificación de Seguridad (Obligatoria)

- [ ] **Sin secretos ni credenciales:** No se incluyeron llaves, contraseñas, tokens ni datos reales de clientes en el código, plantillas ni logs.
- [ ] **Validación en servidor:** Toda regla de negocio, monto monetario, permiso o validación de entrada se ejecuta en el backend (Django/DRF) sin confiar en el cliente.
- [ ] **Control de acceso y Anti-IDOR:** Los endpoints validan explícitamente rol (`RBAC`) y propiedad del recurso (`seller_profile` / `buyer_profile`).
- [ ] **Sanitización Anti-XSS / SQLi:** Se usan consultas parametrizadas del ORM, validadores de entrada seguros y no se usa `v-html` con contenido sin sanitizar.
- [ ] **Pruebas automatizadas:** Se ejecutaron y aprobaron todas las pruebas unitarias (`manage.py test apps.accounts apps.products apps.payments`) y `npm run build` en frontend.
- [ ] **Revisión del Security Champion:** Si este PR modifica `backend/apps/accounts/`, `backend/apps/payments/`, `backend/apps/security/` o `backend/config/settings.py`, cuenta con revisión asignada del Security Champion (`Juan Sanhueza`).
- [ ] **Trazabilidad:** El commit y este PR enlazan el issue/hallazgo correspondiente (`Closes #n`).

---

## Evidencia de Pruebas Locales

- Backend (`manage.py test`): <!-- ej. 37/37 OK -->
- Frontend (`npm run build`): <!-- ej. OK -->
