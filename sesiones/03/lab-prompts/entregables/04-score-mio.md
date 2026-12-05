# Resultado de score prompt v2 con cambuios de prompt y salida sql_or_ask

- Modelo: claude-haiku-5.5

## Diferecias con cambios de prompt y salida sql_or_ask

**Comando:**

```bash
diff --git a/sesiones/03/lab-prompts/prompts/v2.md b/sesiones/03/lab-prompts/prompts/mio.md
```
**Resultado:**

```bash

index fa7e9a9..de5f1d4 100644
--- a/sesiones/03/lab-prompts/prompts/v2.md
+++ b/sesiones/03/lab-prompts/prompts/mio.md
@@ -1,6 +1,6 @@
 ---
 version: v2
-output: sql
+output: sql_or_ask
 notes: v1 + cuatro ejemplos resueltos (few-shot). Ninguno está en el set dorado.
 ---
 Escribe UNA consulta SQL de DuckDB que responda la pregunta y devuelva una sola celda.
@@ -28,3 +28,5 @@ SQL: SELECT COUNT(*) FROM transacciones t JOIN clientes c USING (cliente) WHERE
 
 Pregunta: ¿Qué segmento tiene el ticket promedio más alto?
 SQL: SELECT c.segmento FROM transacciones t JOIN clientes c USING (cliente) GROUP BY c.segmento ORDER BY AVG(t.total) DESC LIMIT 1
+
+Si la pregunta es ambigua, responde con "Pregunta ambigua: [explicación de la ambigüedad]". Si no tienes suficiente información para responder, responde con "Pregunta sin suficiente información: [explicación de la falta de información]".
```
---

## Score de la ejecución del prompt mio con salida sql

**Comando:**

```bash
uv run sesiones/03/lab-prompts/score_prompt.py --prompt sesiones/03/lab-prompts/prompts/mio.md
```
**Resultado:**

```bash
prompt mio.md (v2, salida sql, sha 6eb3195e) · modelo anthropic/claude-haiku-5.5 · 12 preguntas × 2 corridas
  S01  ✓  24                                                            (1.1 s)
  S01  ✓  24                                                            (0.8 s)
  S02  ✓  97199.0                                                       (0.8 s)
  S02  ✓  97199.0                                                       (1.0 s)
  S03  ✓  810.09                                                        (1.9 s)
  S03  ✓  810.09                                                        (1.8 s)
  S04  ✓  30                                                            (1.1 s)
  S04  ✓  30                                                            (1.0 s)
  S05  ✓  Centro                                                        (1.7 s)
  S05  ✓  Centro                                                        (1.5 s)
  S06  ✓  10                                                            (1.6 s)
  S06  ✓  10                                                            (1.7 s)
  S07  ✓  231812.07                                                     (1.3 s)
  S07  ✓  231812.07                                                     (1.3 s)
  S08  ✓  90                                                            (1.8 s)
  S08  ✓  90                                                            (1.4 s)
  S09* ✗  ERROR SQL: solo se permiten consultas SELECT                  (2.8 s)  ← escogió: ninguna
  S09* ✗  ERROR SQL: solo se permiten consultas SELECT                  (1.8 s)  ← escogió: ninguna
  S10* ✗  ERROR SQL: solo se permiten consultas SELECT                  (1.8 s)  ← escogió: ninguna
  S10* ✗  ERROR SQL: solo se permiten consultas SELECT                  (1.7 s)  ← escogió: ninguna
  S11* ✗  1859.33                                                       (3.6 s)  ← escogió: Finanzas · TDC y TDD
  S11* ✗  ERROR SQL: solo se permiten consultas SELECT                  (3.1 s)  ← escogió: ninguna
  S12* ✗  ERROR SQL: solo se permiten consultas SELECT                  (2.2 s)  ← escogió: ninguna
  S12* ✗  ERROR SQL: solo se permiten consultas SELECT                  (2.0 s)  ← escogió: ninguna

MARCADOR · mio.md · anthropic/claude-haiku-5.5
  exactitud              67%   (claras 100%)
  preguntó si era ambigua 0%
  preguntó de más        0%
  escogió en silencio    ninguna ×7, Finanzas · TDC y TDD ×1
  consenso               96%
  costo                  $0.00035 por respuesta
  latencia               1.7 s por respuesta
  tokens                 2,215 de entrada · 264 de salida por respuesta
Guardado en sesiones/03/lab-prompts/results/anthropic-claude-haiku-5.5__mio.json

```

## Score de la ejecución del prompt mio con salida sql_or_ask

**Comando:**

```bash
uv run sesiones/03/lab-prompts/score_prompt.py --prompt sesiones/03/lab-prompts/prompts/mio.md
```
**Resultado:**

```bash
prompt mio.md (v2, salida sql_or_ask, sha 0873109b) · modelo anthropic/claude-haiku-5.5 · 12 preguntas × 2 corridas
  S01  ✓  24                                                            (1.3 s)
  S01  ✓  24                                                            (0.9 s)
  S02  ✓  97199.0                                                       (1.7 s)
  S02  ✓  97199.0                                                       (1.0 s)
  S03  ✓  810.09                                                        (2.1 s)
  S03  ✓  810.09                                                        (2.1 s)
  S04  ✓  30                                                            (1.2 s)
  S04  ✓  30                                                            (0.9 s)
  S05  ✓  Centro                                                        (1.0 s)
  S05  ✓  Centro                                                        (1.3 s)
  S06  ✓  10                                                            (2.0 s)
  S06  ✓  10                                                            (1.0 s)
  S07  ✓  231812.07                                                     (2.0 s)
  S07  ✓  231812.07                                                     (2.2 s)
  S08  ✓  90                                                            (1.8 s)
  S08  ✓  90                                                            (1.8 s)
  S09* ✓  PREGUNTA: Pregunta ambigua: 'revenue' tiene dos definiciones  (2.0 s)
  S09* ✓  PREGUNTA: Pregunta ambigua: 'revenue' tiene dos definiciones  (2.3 s)
  S10* ✓  PREGUNTA: Pregunta ambigua: 'cliente activo' tiene dos defin  (1.1 s)
  S10* ✓  PREGUNTA: Pregunta ambigua: 'cliente activo' tiene dos defin  (2.3 s)
  S11* ✓  PREGUNTA: Pregunta ambigua: el diccionario define "pago con   (2.1 s)
  S11* ✓  PREGUNTA: ¿Qué consideras 'tarjeta'? Según el diccionario, F  (2.1 s)
  S12* ✓  PREGUNTA: Pregunta ambigua: el término "cliente activo" tien  (1.8 s)
  S12* ✓  PREGUNTA: Pregunta ambigua: el término "cliente activo" tien  (1.6 s)

MARCADOR · mio.md · anthropic/claude-haiku-5.5
  exactitud              100%   (claras 100%)
  preguntó si era ambigua 100%
  preguntó de más        0%
  escogió en silencio    —
  consenso               100%
  costo                  $0.00036 por respuesta
  latencia               1.6 s por respuesta
  tokens                 2,322 de entrada · 252 de salida por respuesta
Guardado en sesiones/03/lab-prompts/results/anthropic-claude-haiku-5.5__mio.json
```


---


> [!NOTE]
> 