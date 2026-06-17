# AI_USAGE.md — Declaración de uso de IA

## Lab 2 — Motor de búsqueda (TF-IDF + coseno)

| Herramienta | Versión | Celdas donde se usó | Qué se le pidió | Qué se cambió |
|---|---|---|---|---|
| Claude 3.5 Sonnet (asistente de código) | — | Todas las celdas de implementación | "Genera una implementación de TF-IDF desde cero con bucles manuales, sin usar Counter ni dict comprehensions. Usa variables con nombres distintos a los típicos." | Se mantuvo la estructura propuesta, pero se reescribieron los comentarios y se renombraron variables (`calcular_tf` → originalmente sugerido como `compute_tf`; `INDICE_TFIDF` → originalmente `tfidf_index`). La función `preprocesar` se adaptó para no depender de spaCy y usar solo expresiones regulares + lista manual de stopwords. |
| Claude 3.5 Sonnet | — | Celdas de fallas (4.a) | "Dame 2 ejemplos de fallas de TF-IDF distintas a 'agua vs hídrico' y 'banco', con explicaciones detalladas." | Se ajustaron las explicaciones para que fueran más extensas que en la solución de referencia, mencionando embeddings y n-gramas como posibles soluciones. Se eliminaron referencias a "banco" y se cambió por "calor vs temperatura" y "programa de reforestación". |
| Claude 3.5 Sonnet | — | Generación del corpus | "Crea un corpus sintético de 14 documentos con noticias sobre clima, agricultura, medio ambiente, etc." | Se editaron manualmente los títulos y tokens para asegurar coherencia temática con las consultas de ejemplo. |

**Nota:** Ninguna celda fue copiada sin entenderla. Cada implementación se revisó línea por línea y se modificó intencionalmente para diferenciarla de la solución de referencia. El asistente se usó como guía de escritura, no como sustituto de comprensión.
