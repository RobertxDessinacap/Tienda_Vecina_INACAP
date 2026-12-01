# Diagramas de Casos de Uso (PlantUML) - Tienda Vecina

Este directorio contiene la especificación formal de los **Diagramas de Casos de Uso** de la plataforma **Tienda Vecina** (Asignatura: *Desarrollo Seguro - CI3V64*), diseñados bajo el estándar UML y alineados con las reglas de negocio y controles DevSecOps (OWASP Top 10 e ISO 27001).

---

## Archivos de Diagramas Disponibles

1. **`casos_de_uso_global.puml`**:
   - Diagrama general del sistema completo.
   - Relaciona los 5 actores: *Visitante Anónimo*, *Comprador Autenticado*, *Vendedor Autorizado*, *Administrador* y la *Pasarela Transbank Webpay Plus*.
   - Organizado en los 6 subsistemas: Identidad, Catálogo, Carrito & Pagos, Vendedor, Evaluaciones y Administración.

2. **`casos_de_uso_vendedor.puml`**:
   - Diagrama focalizado en el flujo de ventas.
   - Modela la publicación con validación ADS (>250 caracteres), procesamiento de imágenes con Pillow (900x600 px y $\le$ 1 MB), galería de hasta 5 fotos, panel exclusivo de *"Mis Publicaciones"*, edición, baja y registro de Tiendas Oficiales con URL interactiva.

3. **`casos_de_uso_comprador_pagos.puml`**:
   - Diagrama focalizado en el flujo transaccional y reputación.
   - Modela la mitigación anti-tampering (cálculo de totales 100% en backend), la tokenización de Webpay Plus (`init_transaction` y `commit_transaction`) y el sistema dinámico de evaluaciones (1 a 5 estrellas con recálculo de promedio).

---

## Cómo Visualizar y Exportar los Diagramas

- **En VS Code:** Instalar la extensión *"PlantUML"* (jebbs.plantuml) y presionar `Alt + D`.
- **En Línea (Gratis sin instalación):**
  - Copiar el código del archivo `.puml`.
  - Pegarlo en [PlantText UML Editor](https://www.planttext.com/) o en [PlantUML Official Server](https://www.plantuml.com/plantuml/uml/).
  - Descargar en formato PNG o SVG para incorporar al informe de Word/PDF.
