# Pipeline ETL de un call center omnicanal (Databricks + Python)

Pipeline de punta a punta sobre dos meses de interacciones (oct–nov 2026, unas 300 mil) de un contact center simulado que atiende **voz, WhatsApp, chat web y correo**.

**Pregunta de negocio:** la gerencia quiere contratar más agentes para WhatsApp porque "ahí está el problema de satisfacción". ¿Los datos respaldan esa decisión?

## Arquitectura

```
GitHub (CSV particionados) → Databricks Git folder → Pandas (Extract + Transform)
→ Spark → Tabla Delta en Unity Catalog → Spark SQL → gráficos y conclusiones
```

## Estructura

```
├── data/
│   ├── interacciones/   10 partes CSV + 1 archivo legacy y un LEEME.txt (trampas a propósito)
│   └── agentes/         catálogo de 130 agentes
├── Pipeline_ETL_CallCenter.ipynb
└── README.md
```

## Qué resuelve el notebook

| Fase | Técnicas |
| :--- | :--- |
| Extract | `os.listdir`, filtro `.csv`, validación de columnas, un solo `pd.concat`, lectura `utf-8-sig`, plan B por URL Raw |
| Transform | duplicados por solapamiento, texto a número, normalización de 15 variantes de canal, `rsplit(n=2, expand=True)`, `.map(diccionario)`, fechas, anulación de valores inválidos, `merge` LEFT vs INNER |
| Load | Pandas → Spark con `NaN` → `null`, `saveAsTable` en Delta, control de cuadre |
| BI | 4 preguntas con Spark SQL, una de ellas prueba de control para validar la hipótesis de la gerencia |

## KPIs

Tasa de abandono · tiempo medio de espera (ASA) · tiempo medio de atención (AHT) · resolución en primer contacto (FCR) · satisfacción (CSAT).

> Datos sintéticos generados con fines de práctica. No corresponden a ninguna empresa real.
