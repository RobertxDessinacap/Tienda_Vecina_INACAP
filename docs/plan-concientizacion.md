# Plan de Concientización en Seguridad con Medición — Tienda Vecina

Basado en **NIST SP 800-50 Rev. 1**, este plan mide **conductas observables y verificables** en lugar de asistencia pasiva.

---

## Riesgos Humanos Prioritarios

1. Robo de tokens o credenciales de GitHub del equipo mediante phishing.
2. Introducción de paquetes maliciosos o *typosquatting* en `requirements.txt` / `package.json`.
3. Aprobación o envío de Pull Requests omitiendo verificaciones de seguridad.
4. En usuarios finales: phishing que suplanta a **Tienda Vecina** o a la pasarela **Transbank Webpay Plus**.

---

## Matriz por Público Objetivo y Métricas

| Público | Acción Concreta | Frecuencia | Métrica de Conducta y Meta |
| :--- | :--- | :--- | :--- |
| **Equipo de desarrollo** | Bloque de 20 min al inicio de cada sprint revisando fallas reales del código (escalada de roles, validación de entradas, secretos, lógica de negocio) y revisión de PRs con defectos intencionales. Simulacro de correo phishing pidiendo token de GitHub. | Cada sprint; simulacro 1 vez por etapa | - % de PRs con checklist de seguridad completo y evidencia: **Meta 100%**<br>- Secretos frenados antes de llegar al repo: **Meta 0 secretos nuevos**<br>- % del equipo que reporta el correo simulado en $<24\text{ h}$: **Meta 100%** |
| **Vendedores** | Aviso preventivo en el panel del vendedor: no compartir credenciales, cómo identificar correos falsos y regla de aprobación previa para Tiendas Oficiales. | Al activar perfil vendedor y cada 3 meses | - Reportes de correos sospechosos recibidos (detección temprana)<br>- Cuentas de vendedor compartidas detectadas: **Meta 0** |
| **Compradores** | Mensaje visible en inicio de sesión y comprobante: *"Tienda Vecina nunca te pedirá tu clave ni datos de tarjeta; el pago se realiza únicamente en el sitio oficial de Webpay"*. | En registro y en cada compra | - Reportes de phishing enviados por compradores<br>- Tickets de fraude por suplantación (tendencia a la baja) |

---

## Seguimiento

- Las métricas se evalúan al cierre de cada sprint y se documentan en GitHub Projects.
- Si una acción no mejora su métrica durante dos ciclos consecutivos, el equipo ajusta el mecanismo o refuerza el control técnico correspondiente.
