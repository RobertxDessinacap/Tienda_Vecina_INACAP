# Registro y Plantilla de Aceptación de Riesgo — Tienda Vecina

De acuerdo con el compromiso **C5** del Código de Ética, ningún cambio puede promoverse a producción (`main`) con hallazgos críticos o altos abiertos sin un acta formal de aceptación de riesgo revisada por el **Security Champion** y aprobada por el **Product Owner**.

---

## Plantilla de Acta de Aceptación de Riesgo

```markdown
### Acta de Aceptación de Riesgo — [ID-RIESGO / Hxx]
- **Fecha:** YYYY-MM-DD
- **Hallazgo / Issue asociado:** #n (ej. Hxx)
- **Responsable técnico que documenta:** [Nombre / Rol]
- **Product Owner que aprueba:** Mario Yáñez Urrutia

#### 1. Descripción del Riesgo y Evidencia
[Archivo:línea, resultado de herramienta o prueba que evidencia el hallazgo]

#### 2. Impacto en Tríada CIA
- **Confidencialidad:** [Alto / Medio / Bajo / Nulo]
- **Integridad:** [Alto / Medio / Bajo / Nulo]
- **Disponibilidad:** [Alto / Medio / Bajo / Nulo]

#### 3. Opciones Evaluadas
1. Mitigación completa (por qué se posterga o costo/plazo).
2. Aceptación temporal con control compensatorio.

#### 4. Control Compensatorio Implementado
[Medida que reduce la probabilidad o el impacto mientras se resuelve]

#### 5. Plazo de Revisión y Cierre
- **Fecha límite de reevaluación:** YYYY-MM-DD
- **Estado:** [Aceptado Temporalmente / Cerrado]
```

---

## Acta Registrada N.º 01 — Llave Pública de Integración Transbank (`H22`)

- **Fecha:** 2026-11-30
- **Hallazgo / Issue asociado:** `H22` (Llave pública de ambiente `TEST` de Transbank detectada por `gitleaks` / `detect-secrets`)
- **Documentado por:** Juan Sanhueza (Security Champion)
- **Aprobado por:** Mario Yáñez Urrutia (Product Owner)

### 1. Descripción del Riesgo y Evidencia
Las plantillas de desarrollo y la configuración por defecto en modo `TEST` referencian el código de comercio y llave pública estándar de integración publicados en la documentación oficial de Transbank Developers (`597055555532` / llave pública de sandbox). No corresponde a credenciales reales de producción bancaria.

### 2. Impacto en Tríada CIA
- **Confidencialidad:** Bajo (es una credencial pública de documentación oficial para pruebas sandbox).
- **Integridad:** Bajo (en ambiente productivo `LIVE` la configuración se inyecta estrictamente por variables de entorno `.env` y se valida arranque seguro).
- **Disponibilidad:** Nulo.

### 3. Control Compensatorio
1. En `settings.py` y `services.py`, cuando `TRANSBANK_ENVIRONMENT=LIVE` se exigen credenciales productivas independientes mediante variables de entorno, nunca las de integración `TEST`.
2. Documentación explícita en `gitleaks` / `detect-secrets` para distinguir credenciales sandbox de llaves privadas reales (las llaves privadas reales `SECRET_KEY` y `JWT_SECRET_KEY` fueron reemplazadas por `<CHANGE_ME_...>`).

### 4. Plazo de Revisión
- **Reevaluación:** Sprint 6 (Semana 9 — Entrega Sumativa 3) para reemplazar completamente por marcadores `<CHANGE_ME_...>` si se pasa a despliegue productivo.
- **Estado:** **Aceptado Temporalmente (Severidad Baja)**
