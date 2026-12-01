# Política de Divulgación Coordinada de Vulnerabilidades — Tienda Vecina

Este proyecto adopta los estándares **ISO/IEC 29147** (divulgación de vulnerabilidades) e **ISO/IEC 30111** (manejo y resolución de vulnerabilidades), en concordancia con el **artículo 16 de la Ley N.º 21.459** sobre delitos informáticos en Chile.

---

## 1. Canal de Reporte Privado

Si identificas una vulnerabilidad de seguridad en **Tienda Vecina**, **no abras un issue público**. Reporta de manera confidencial mediante cualquiera de los siguientes canales:

1. **Aviso Privado en GitHub (Canal Principal):** En la pestaña **Security** $\rightarrow$ **Advisories** $\rightarrow$ **Report a vulnerability** de este repositorio (`https://github.com/RobertxDessinacap/Tienda_Vecina_INACAP/security/advisories/new`).
2. **Correo del Equipo de Seguridad:** `robertoysan116@gmail.com` (con asunto `[SEGURIDAD][Tienda Vecina] Reporte de vulnerabilidad`).

Incluye en tu reporte:
- Descripción técnica del problema y archivo o endpoint afectado.
- Pasos reproducibles o prueba de concepto mínima (PoC) sin datos reales ni impacto destructivo.
- Impacto estimado y, si es posible, severidad CVSS v3.1 sugerida.

---

## 2. Plazos de Respuesta y Resolución

| Hito | Plazo Máximo (Divulgación Externa) | Referencia Interna (RNF06) |
| :--- | :--- | :--- |
| **Acuse de recibo** | 2 días hábiles | Registro inmediato como issue privado / hallazgo |
| **Evaluación y triage (CVSS)** | 5 días hábiles | Clasificación por el Security Champion |
| **Corrección Críticas y Altas** | 30 días corridos | 7 días (Críticas) / 14 días (Altas) |
| **Corrección Medias y Bajas** | 90 días corridos | Planificación en Sprints siguientes |
| **Divulgación pública coordinada** | Acordada con quien reportó tras el parche | — |

---

## 3. Alcance Autorizado

### Dentro del alcance:
- Código fuente de este repositorio (`backend/`, `frontend/`, `nginx/`, `docker-compose.yml`).
- API REST bajo el prefijo `/api/v1/` en entornos propios del equipo.
- Aplicación SPA en Vue 3 y archivos estáticos servidos por el proyecto.

### Fuera de alcance:
- Infraestructura y servicios de terceros (**Transbank Webpay Plus**, **GitHub**, proveedores de nube o DNS), sobre los cuales el equipo no puede autorizar pruebas.

---

## 4. Pruebas No Permitidas

Queda estrictamente prohibido durante cualquier investigación:
- Ataques de denegación de servicio (DoS / DDoS) o degradación de disponibilidad.
- Uso de tarjetas bancarias reales o ejecución de transacciones financieras reales.
- Acceder, modificar o eliminar datos personales de otros usuarios (si durante una prueba aparece un dato ajeno, **detenerse de inmediato y reportar**).
- Ingeniería social o phishing contra integrantes del equipo o usuarios.
- Mantener persistencia o exfiltrar información tras confirmar la vulnerabilidad.

---

## 5. Autorización de Buena Fe (Art. 16, Ley N.º 21.459)

Esta política constituye la **autorización expresa del titular** referida en el artículo 16 de la Ley N.º 21.459 para investigaciones de seguridad realizadas de buena fe. Quien actúe estrictamente dentro del alcance definido, evite las pruebas no permitidas y reporte de forma privada queda cubierto por esta autorización. Si la actividad excede estas reglas o busca beneficio ilícito, la autorización deja de aplicar.
