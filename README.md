# Dashboard de Actividad Hospitalaria · Andalucía (Power BI)

Dashboard interactivo en **Power BI Desktop** que analiza la actividad hospitalaria de 6 hospitales públicos andaluces durante 2025–2026.

> ⚠️ Los datos son **ficticios**, generados para este proyecto de portfolio. No corresponden a pacientes ni hospitales reales.

![Dashboard](dashboard.png)

## Indicadores
- **Total de ingresos**
- **Estancia media** (días)
- **Coste total** (M€) y coste medio por ingreso
- **Tasa de reingreso a 30 días**
- **Satisfacción media** del paciente (1–5)

## Visualizaciones
- Evolución mensual de ingresos
- Ingresos por servicio clínico
- Pacientes por grupo de edad
- Estancia media por hospital
- Diagnósticos más frecuentes (tabla)
- Segmentaciones por **año**, **provincia** y **servicio**

## Tecnologías y técnicas
- **Power Query (M):** importación del CSV, tipado de columnas y columnas calculadas (`Mes`, `Año`)
- **DAX:** medidas con `COUNTROWS`, `AVERAGE`, `SUM`, `DIVIDE` y `CALCULATE` con filtro
- **Formato condicional, tarjetas KPI, filtros cruzados** entre visuales
- Proyecto guardado en formato **.pbip** (Power BI Project), versionable con Git

## Estructura
```
Dashboard Sanitario.pbip                 → abrir con Power BI Desktop
Dashboard Sanitario.Report/              → definición del informe
Dashboard Sanitario.SemanticModel/       → modelo de datos y medidas DAX
Ingresos_Hospitalarios_Andalucia.csv     → datos (4.000 ingresos)
Ingresos_Hospitalarios_Andalucia.xlsx    → mismos datos en Excel
```

## Cómo abrirlo
1. Clona o descarga el repositorio.
2. Abre `Dashboard Sanitario.pbip` con Power BI Desktop.
3. Si la ruta del CSV cambia, actualízala en **Transformar datos → Configuración de origen de datos**.

## Autora
**Sara Durán Rodríguez**
