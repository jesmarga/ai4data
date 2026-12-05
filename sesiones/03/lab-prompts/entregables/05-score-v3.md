# Resultado de score prompt v3

- Modelo: claude-haiku-5.5

## Diferecias entre prompt v2 y prompt v3

**Comando:**

```bash
git diff --no-index sesiones/03/lab-prompts/prompts/v2.md sesiones/03/lab-prompts/prompts/v3.md
```
**Resultado:**

```bash
diff --git a/sesiones/03/lab-prompts/prompts/v2.md b/sesiones/03/lab-prompts/prompts/v3.md
index fa7e9a9..048bcd7 100644
--- a/sesiones/03/lab-prompts/prompts/v2.md
+++ b/sesiones/03/lab-prompts/prompts/v3.md
@@ -1,11 +1,16 @@
 ---
-version: v2
-output: sql
-notes: v1 + cuatro ejemplos resueltos (few-shot). Ninguno está en el set dorado.
+version: v3
+output: sql_or_ask
+notes: v2 + la regla de ambigüedad. Si un término tiene dos definiciones y la pregunta no dice cuál, el modelo pregunta en lugar de escoger.
 ---
 Escribe UNA consulta SQL de DuckDB que responda la pregunta y devuelva una sola celda.
 Usa las definiciones del diccionario de datos: si la pregunta usa una métrica, calcúlala como dice el diccionario.
 
+Regla de ambigüedad: algunas métricas tienen dos definiciones en el diccionario (una por área).
+- Si la pregunta usa una de esas métricas y no dice cuál definición o área, NO escojas: contesta con action = "ask" y una pregunta aclaratoria corta que nombre las dos definiciones.
+- Si la pregunta dice el área, o dice explícitamente cómo calcularla (por ejemplo "con IVA" o "tarjeta de crédito"), no hay ambigüedad: contesta con action = "sql".
+- Las métricas con una sola definición nunca son ambiguas.
+
 Tablas y columnas:
 {{schema}}
 
@@ -18,13 +23,16 @@ Diccionario de datos:
 Ejemplos resueltos:
 
 Pregunta: ¿Cuántos clientes del segmento Premium hay en la región Occidente?
-SQL: SELECT COUNT(*) FROM clientes WHERE segmento = 'Premium' AND region = 'Occidente'
+action: sql · SQL: SELECT COUNT(*) FROM clientes WHERE segmento = 'Premium' AND region = 'Occidente'
 
 Pregunta: ¿Cuál es el monto total sin IVA que se vendió en Farmacia del Centro, en MXN?
```

## Score de la ejecución del prompt v3 

**Comando:**

```bash
uv run sesiones/03/lab-prompts/score_prompt.py --prompt v3 --runs 3
```
**Resultado:**

```bash
prompt v3.md (v3, salida sql_or_ask, sha fc4b2dc2) · modelo anthropic/claude-haiku-5.5 · 12 preguntas × 3 corridas
  S01  ✓  24                                                            (0.8 s)
  S01  ✓  24                                                            (0.8 s)
  S01  ✓  24                                                            (0.9 s)
  S02  ✓  97199.0                                                       (1.4 s)
  S02  ✓  97199.0                                                       (1.5 s)
  S02  ✓  97199.0                                                       (1.6 s)
  S03  ✓  810.09                                                        (1.5 s)
  S03  ✓  810.09                                                        (1.5 s)
  S03  ✓  810.09                                                        (1.6 s)
  S04  ✓  30                                                            (0.9 s)
  S04  ✓  30                                                            (0.9 s)
  S04  ✓  30                                                            (1.2 s)
  S05  ✓  Centro                                                        (1.2 s)
  S05  ✓  Centro                                                        (1.1 s)
  S05  ✓  Centro                                                        (1.0 s)
  S06  ✓  10                                                            (2.2 s)
  S06  ✓  10                                                            (3.3 s)
  S06  ✓  10                                                            (2.0 s)
  S07  ✓  231812.07                                                     (1.4 s)
  S07  ✓  231812.07                                                     (1.9 s)
  S07  ✓  231812.07                                                     (2.0 s)
  S08  ✓  90                                                            (2.0 s)
  S08  ✓  90                                                            (2.2 s)
  S08  ✓  90                                                            (1.8 s)
  S09* ✓  PREGUNTA: ¿El revenue lo quieres según Finanzas (suma de tot  (1.4 s)
  S09* ✓  PREGUNTA: ¿Revenue según Finanzas (suma de total sin IVA, di  (1.4 s)
  S09* ✓  PREGUNTA: ¿Revenue según Finanzas (suma de total sin IVA, di  (1.1 s)
  S10* ✓  PREGUNTA: ¿Clientes activos según Finanzas (con al menos una  (0.9 s)
  S10* ✓  PREGUNTA: ¿Cliente activo según Finanzas (al menos una compr  (0.9 s)
  S10* ✓  PREGUNTA: ¿Cliente activo según Finanzas (al menos una compr  (1.2 s)
  S11* ✓  PREGUNTA: ¿Tarjeta según Finanzas (crédito y débito: TDC y T  (1.6 s)
  S11* ✓  PREGUNTA: ¿Con tarjeta según Finanzas (débito y crédito: TDC  (1.9 s)
  S11* ✓  PREGUNTA: ¿Tarjeta según Finanzas (crédito y débito: TDC y T  (1.8 s)
  S12* ✓  PREGUNTA: ¿Cliente activo según Finanzas (con al menos una c  (1.2 s)
  S12* ✓  PREGUNTA: ¿Cliente activo según Finanzas (al menos una compr  (1.4 s)
  S12* ✓  PREGUNTA: ¿Cliente activo según Finanzas (con al menos una c  (2.8 s)

MARCADOR · v3.md · anthropic/claude-haiku-5.5
  exactitud              100%   (claras 100%)
  preguntó si era ambigua 100%
  preguntó de más        0%
  escogió en silencio    —
  consenso               100%
  costo                  $0.00035 por respuesta
  latencia               1.5 s por respuesta
  tokens                 2,537 de entrada · 199 de salida por respuesta
Guardado en sesiones/03/lab-prompts/results/anthropic-claude-haiku-5.5__v3.json

```

## Score de la ejecución del prompt v3 con set oculto

**Comando:**

```bash
uv run sesiones/03/lab-prompts/score_prompt.py --prompt v3 --runs 3 --golden caso/set_oculto_03.jsonl
```
**Resultado:**

```bash
prompt v3.md (v3, salida sql_or_ask, sha fc4b2dc2) · modelo anthropic/claude-haiku-5.5 · 6 preguntas × 3 corridas
  H01* ✓  PREGUNTA: ¿Quieres el revenue según Finanzas (suma de total   (2.4 s)
  H01* ✓  PREGUNTA: ¿Revenue según Finanzas (sin IVA, SUM(total)/1.16)  (1.6 s)
  H01* ✓  PREGUNTA: ¿Revenue según Finanzas (suma de total sin IVA, di  (1.6 s)
  H02  ✓  1035.64                                                       (1.8 s)
  H02  ✓  1035.64                                                       (2.2 s)
  H02  ✓  1035.64                                                       (1.8 s)
  H03* ✓  PREGUNTA: ¿Cliente activo según Finanzas (con al menos una c  (1.4 s)
  H03* ✓  PREGUNTA: ¿Cliente activo según Finanzas (con al menos una c  (1.3 s)
  H03* ✓  PREGUNTA: ¿Cliente activo según Finanzas (con al menos una c  (1.5 s)
  H04* ✗  2026-06                                                       (2.4 s)  ← escogió: Por monto
  H04* ✗  2026-06                                                       (2.6 s)  ← escogió: Por monto
  H04* ✗  2026-06                                                       (2.9 s)  ← escogió: Por monto
  H05  ✓  187944.5                                                      (0.9 s)
  H05  ✓  187944.5                                                      (0.8 s)
  H05  ✓  187944.5                                                      (0.9 s)
  H06  ✓  0                                                             (0.8 s)
  H06  ✓  0                                                             (1.4 s)
  H06  ✓  0                                                             (0.9 s)

MARCADOR · v3.md · anthropic/claude-haiku-5.5
  exactitud              83%   (claras 100%)
  preguntó si era ambigua 67%
  preguntó de más        0%
  escogió en silencio    Por monto ×3
  consenso               100%
  costo                  $0.00037 por respuesta
  latencia               1.6 s por respuesta
  tokens                 2,534 de entrada · 238 de salida por respuesta
Guardado en sesiones/03/lab-prompts/results/anthropic-claude-haiku-5.5__v3__set_oculto_03.json

```

## Tabla comparativa de resultados entre prompt v0,  prompt v1 y prompt v2

**Comando:**

```bash
uv run sesiones/03/lab-prompts/compare_prompts.py
```
**Resultado:**

| Prompt | Modelo | Exactitud | Claras | Preguntó si era ambigua | Preguntó de más | Escogió en silencio | Consenso | Costo por respuesta | Latencia | Tokens de entrada |
|---|---|---|---|---|---|---|---|---|---|---|
| v2 - mio | anthropic/claude-haiku-5.5 | 100% | 100% | 100% | 0% | — | 100% | $0.00036 | 1.7 s | 2,322 |
| v0 | anthropic/claude-haiku-5.5 | 54% | 81% | 0% | 0% | ninguna ×4, Comercial ×2, Finanzas ×2 | 88% | $0.00019 | 1.7 s | 693 |
| v1 | anthropic/claude-haiku-5.5 | 67% | 100% | 0% | 0% | Finanzas ×8 | 96% | $0.00032 | 1.8 s | 1,688 |
| v2 | anthropic/claude-haiku-5.5 | 67% | 100% | 0% | 0% | Finanzas ×7, Comercial ×1 | 96% | $0.00034 | 1.6 s | 2,129 |
| v3 | anthropic/claude-haiku-5.5 | 100% | 100% | 100% | 0% | — | 100% | $0.00035 | 1.5 s | 2,537 |
| v3 | anthropic/claude-haiku-5.5 | 83% | 100% | 67% | 0% | Por monto ×3 | 100% | $0.00037 | 1.6 s | 2,534

> [!NOTE]
> 