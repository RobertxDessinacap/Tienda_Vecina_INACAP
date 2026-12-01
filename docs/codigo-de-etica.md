# Código de Ética del Equipo — Tienda Vecina

Este documento formaliza los compromisos éticos del equipo de desarrollo de **Tienda Vecina** (Asignatura: *Desarrollo Seguro - CI3V64*), fundamentados en el **Código de Ética y Conducta Profesional de ACM (2018)**, la **Ley N.º 21.459** de delitos informáticos y las **Leyes N.º 19.628 y N.º 21.719** sobre protección de datos personales.

---

## Compromisos Verificables

| N.º | Compromiso | Principio | Práctica Verificable en el Repositorio / Proyecto |
| :--- | :--- | :--- | :--- |
| **C1** | Nunca usar datos reales de clientes en desarrollo, pruebas ni demostraciones. | ACM 1.6, 1.7 | Uso exclusivo de datos sintéticos en pruebas unitarias (`tests.py`) y generador de desarrollo (`seed_ecommerce.py`). Ningún dump o CSV con datos reales se versiona en Git. |
| **C2** | No subir secretos ni credenciales al repositorio. | ACM 1.7, 2.9 | `.env` excluido en `.gitignore`. Plantillas (`example.env`, `.env.example`, `backend/.env.example`) sanitizadas con marcadores `<CHANGE_ME_...>`. Escaneo con `gitleaks` / `detect-secrets` y rotación de llaves históricas. |
| **C3** | Usar solo dependencias verificadas, existentes y con versión fijada. | ACM 2.5, 2.9 | Revisión de `requirements.txt` y `package-lock.json` con `pip-audit` y `npm audit`. Toda nueva dependencia requiere justificación en issue y aprobación en PR. |
| **C4** | Ningún usuario puede ver o modificar datos u objetos de otro (Control IDOR). | ACM 1.6, 2.9 | Control de propiedad por objeto en vistas (`products/views.py`, `payments/views.py`) y pruebas automatizadas obligatorias de acceso denegado (`403`/`404`) ante recursos ajenos. |
| **C5** | Todo hallazgo de seguridad se registra con su severidad real, aunque atrase la entrega. | ACM 1.3, 2.5 | Registro transparente en GitHub Projects con labels `hallazgo`, `seguridad` y severidad (`critica`, `alta`, `media`, `baja`). Prohibido promover a `main` con críticos/altos abiertos sin acta en [`docs/aceptacion-de-riesgo.md`](aceptacion-de-riesgo.md). |
| **C6** | Ningún cambio llega a `develop`, `QA` o `main` sin revisión de otra persona. | ACM 2.4 | Flujo obligatorio mediante Pull Request con checklist en [`.github/pull_request_template.md`](../.github/pull_request_template.md) y aprobación distinta del autor (revisión obligatoria del Security Champion en `accounts` y `payments`). |

---

## Manejo de Incumplimientos y Línea Roja

- **Cultura sin culpa (*Blameless Postmortem*):** Ante un incumplimiento accidental, el equipo analiza en retrospectiva qué falla del flujo permitió el error y qué control técnico faltó. Reportar un error propio nunca se sanciona.
- **Conductas inaceptables (sin excepción ni acta):** Ocultar deliberadamente un hallazgo o incidente, utilizar datos personales para un fin distinto al informado o acceder a sistemas sin autorización.
