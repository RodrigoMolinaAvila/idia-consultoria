# Consultoría Cualitativa — Magíster Profesional Vespertino en IA

Evaluación cualitativa de la pertinencia, el diseño curricular y las condiciones de implementación del **Magíster Profesional en Inteligencia Artificial** de la Facultad de Ciencias Físicas y Matemáticas de la Universidad de Chile, encargada por la Iniciativa de Datos e Inteligencia Artificial (IDIA).

**Consultor:** Rodrigo Molina Ávila — Sociólogo, MSc Data Science.

El estudio reunió un focus group con egresados de diplomados de la Facultad en ejercicio profesional activo y tres entrevistas a actores clave de la industria. Este repositorio contiene la cadena completa de evidencia, desde el registro sonoro original hasta el análisis procesado que sustenta el reporte.

---

## Estructura del repositorio

| Carpeta / archivo | Contenido |
|---|---|
| `audios/` | Registro sonoro original del focus group y de las entrevistas (`.mp3`). Fuente primaria del levantamiento. |
| `pautas/` | Instrumentos aplicados: guión del focus group, pauta de entrevistas y resultados (`.pdf`). |
| `transcript/` | Transcripciones literales de cada sesión (`.txt`, `.rtf`). |
| `data/` | Corpus estructurado y codificado por eje temático y pregunta, en tres formatos (`.csv`, `.jsonl`, `.parquet`). |
| `notebooks/` | Cuadernos de procesamiento: diarización de hablantes y análisis de lenguaje natural (`.ipynb`). |
| `index.html` | Interfaz navegable de resumen de respuestas, organizada por objetivo y participante. |


---

## Flujo de trabajo

El material sigue una cadena de procesamiento trazable:

1. **Registro.** Las sesiones se capturaron en audio con consentimiento explícito de los participantes (`audios/`).
2. **Diarización y transcripción.** El cuaderno de diarización separa las intervenciones por hablante y da origen a las transcripciones literales (`notebooks/diaretizacion.ipynb` → `transcript/`).
3. **Estructuración.** Las transcripciones se codifican en un corpus organizado por eje temático y pregunta, con cada fragmento asociado a su fuente (`data/`).
4. **Análisis.** El procesamiento de lenguaje natural sobre el corpus documenta los patrones que sustentan los hallazgos (`notebooks/analisis_nlp.ipynb`).
5. **Insumo de observación de respuesta** La interfaz de resumen expone la evidencia navegable por objetivo 

---


