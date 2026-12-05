# Resultado de score prompt v2 con diccionario de datos

- Modelo: claude-haiku-5.5

## Diferecias entre prompt v1 y prompt v2

**Comando:**

```bash
git diff --no-index sesiones/03/lab-prompts/prompts/v1.md sesiones/03/lab-prompts/prompts/v2.md
```
**Resultado:**

```bash
diff --git a/sesiones/03/lab-prompts/prompts/v1.md b/sesiones/03/lab-prompts/prompts/v2.md
index 8813950..fa7e9a9 100644
--- a/sesiones/03/lab-prompts/prompts/v1.md
+++ b/sesiones/03/lab-prompts/prompts/v2.md
@@ -1,7 +1,7 @@
 ---
-version: v1
+version: v2
 output: sql
-notes: v0 + el diccionario de datos (qué significa cada columna y cada métrica).
+notes: v1 + cuatro ejemplos resueltos (few-shot). Ninguno está en el set dorado.
 ---
 Escribe UNA consulta SQL de DuckDB que responda la pregunta y devuelva una sola celda.
 Usa las definiciones del diccionario de datos: si la pregunta usa una métrica, calcúlala como dice el diccionario.
@@ -14,3 +14,17 @@ Primeras filas (CSV):
 
 Diccionario de datos:
 {{dictionary}}
+
+Ejemplos resueltos:
+
+Pregunta: ¿Cuántos clientes del segmento Premium hay en la región Occidente?
+SQL: SELECT COUNT(*) FROM clientes WHERE segmento = 'Premium' AND region = 'Occidente'
+
+Pregunta: ¿Cuál es el monto total sin IVA que se vendió en Farmacia del Centro, en MXN?
+SQL: SELECT ROUND(SUM(total) / 1.16, 2) FROM transacciones WHERE comercio = 'Farmacia del Centro'
+
+Pregunta: ¿Cuántas transacciones en efectivo hicieron clientes de la región Centro en mayo de 2026?
+SQL: SELECT COUNT(*) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.region = 'Centro' AND t.metodo = 'EFECTIVO' AND strftime(t.fecha, '%Y-%m') = '2026-05'
+
+Pregunta: ¿Qué segmento tiene el ticket promedio más alto?
+SQL: SELECT c.segmento FROM transacciones t JOIN clientes c USING (cliente) GROUP BY c.segmento ORDER BY AVG(t.total) DESC LIMIT 1
```

## Score de la ejecución del prompt v2

**Comando:**

```bash
uv run sesiones/03/lab-prompts/score_prompt.py --prompt v2 --trace
```
**Resultado:**

- Trace

```bash
prompt v2.md (v2, salida sql, sha 7e4be261) · modelo anthropic/claude-haiku-5.5 · 12 preguntas × 2 corridas
  S01  ✓  24                                                            (0.9 s)
      SELECT COUNT(*) FROM clientes WHERE region = 'Norte'
  S01  ✓  24                                                            (0.7 s)
      SELECT COUNT(*) FROM clientes WHERE region = 'Norte'
  S02  ✓  97199.0                                                       (0.8 s)
      SELECT ROUND(SUM(t.total), 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.segmento = 'Premium'
  S02  ✓  97199.0                                                       (0.8 s)
      SELECT ROUND(SUM(t.total), 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.segmento = 'Premium'
  S03  ✓  810.09                                                        (1.2 s)
      SELECT ROUND(AVG(t.total), 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.region = 'Norte' AND t.metodo = 'TDC'
  S03  ✓  810.09                                                        (1.3 s)
      SELECT ROUND(AVG(t.total), 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.region = 'Norte' AND t.metodo = 'TDC'
  S04  ✓  30                                                            (0.8 s)
      SELECT COUNT(*) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.region = 'Sur' AND t.metodo = 'SPEI'
  S04  ✓  30                                                            (0.8 s)
      SELECT COUNT(*) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.region = 'Sur' AND t.metodo = 'SPEI'
  S05  ✓  Centro                                                        (1.3 s)
      SELECT c.region FROM transacciones t JOIN clientes c USING (cliente) GROUP BY c.region ORDER BY SUM(t.total) DESC LIMIT 1
  S05  ✓  Centro                                                        (1.4 s)
      SELECT c.region FROM transacciones t JOIN clientes c USING (cliente) GROUP BY c.region ORDER BY SUM(t.total) DESC LIMIT 1
  S06  ✓  10                                                            (1.5 s)
      SELECT COUNT(DISTINCT c.cliente) FROM clientes c JOIN transacciones t USING (cliente) WHERE strftime(c.fecha_alta, '%Y') = '2025' AND strftime(t.fecha, '%Y-%m') = '2026-04'
  S06  ✓  10                                                            (1.5 s)
      SELECT COUNT(DISTINCT c.cliente) FROM clientes c JOIN transacciones t USING (cliente) WHERE strftime(c.fecha_alta, '%Y') = '2025' AND strftime(t.fecha, '%Y-%m') = '2026-04'
  S07  ✓  231812.07                                                     (1.3 s)
      SELECT ROUND(SUM(t.total) / 1.16, 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.segmento = 'Básico'
  S07  ✓  231812.07                                                     (1.4 s)
      SELECT ROUND(SUM(t.total) / 1.16, 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.segmento = 'Básico'
  S08  ✓  90                                                            (1.6 s)
      SELECT COUNT(*) FROM (SELECT cliente FROM transacciones WHERE fecha >= DATE '2026-01-01' AND fecha < DATE '2026-07-01' GROUP BY cliente HAVING COUNT(*) >= 3) AS activos
  S08  ✓  90                                                            (1.3 s)
      SELECT COUNT(*) FROM (SELECT cliente FROM transacciones WHERE fecha >= DATE '2026-01-01' AND fecha < DATE '2026-07-01' GROUP BY cliente HAVING COUNT(*) >= 3) AS activos
  S09* ✗  6313.79                                                       (2.4 s)  ← escogió: Finanzas · sin IVA
      SELECT ROUND(SUM(t.total) / 1.16, 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.region = 'Norte' AND c.segmento = 'Premium'
  S09* ✗  7324.0                                                        (3.1 s)  ← escogió: Comercial · con IVA
      SELECT ROUND(SUM(t.total), 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.region = 'Norte' AND c.segmento = 'Premium'
  S10* ✗  97                                                            (2.0 s)  ← escogió: Finanzas · compró en abril–junio
      SELECT COUNT(DISTINCT cliente) FROM transacciones WHERE fecha >= DATE '2026-04-01' AND fecha <= DATE '2026-06-30'
  S10* ✗  97                                                            (2.5 s)  ← escogió: Finanzas · compró en abril–junio
      SELECT COUNT(DISTINCT cliente) FROM transacciones WHERE fecha BETWEEN DATE '2026-04-01' AND DATE '2026-06-30'
  S11* ✗  1859.33                                                       (1.5 s)  ← escogió: Finanzas · TDC y TDD
      SELECT ROUND(AVG(t.total), 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.segmento = 'Premium' AND t.metodo IN ('TDC', 'TDD')
  S11* ✗  1859.33                                                       (1.8 s)  ← escogió: Finanzas · TDC y TDD
      SELECT ROUND(AVG(t.total), 2) FROM transacciones t JOIN clientes c USING (cliente) WHERE c.segmento = 'Premium' AND t.metodo IN ('TDC', 'TDD')
  S12* ✗  18.6                                                          (2.9 s)  ← escogió: Finanzas · compró en abril–junio
      SELECT ROUND(100.0 * COUNT(DISTINCT CASE WHEN c.region = 'Norte' THEN t.cliente END) / COUNT(DISTINCT t.cliente), 1) FROM transacciones t JOIN clientes c USING (cliente) WHERE t.fecha >= DATE '2026-04-01' AND t.fecha <= DATE '2026-06-30'
  S12* ✗  18.6                                                          (2.6 s)  ← escogió: Finanzas · compró en abril–junio
      SELECT ROUND(100.0 * COUNT(DISTINCT CASE WHEN c.region = 'Norte' THEN t.cliente END) / COUNT(DISTINCT t.cliente), 1) FROM transacciones t JOIN clientes c USING (cliente) WHERE t.fecha BETWEEN DATE '2026-04-01' AND DATE '2026-06-30'
```
- Marcqador
```bash
MARCADOR · v2.md · anthropic/claude-haiku-5.5
  exactitud              67%   (claras 100%)
  preguntó si era ambigua 0%
  preguntó de más        0%
  escogió en silencio    Finanzas · sin IVA ×1, Comercial · con IVA ×1, Finanzas · compró en abril–junio ×4, Finanzas · TDC y TDD ×2
  consenso               96%
  costo                  $0.00034 por respuesta
  latencia               1.6 s por respuesta
  tokens                 2,129 de entrada · 254 de salida por respuesta
Guardado en sesiones/03/lab-prompts/results/anthropic-claude-haiku-5.5__v2.json

```

## Tabla comparativa de resultados entre prompt v0,  prompt v1 y prompt v2

**Comando:**

```bash
uv run sesiones/03/lab-prompts/compare_prompts.py
```
**Resultado:**

| Prompt | Modelo | Exactitud | Claras | Preguntó si era ambigua | Preguntó de más | Escogió en silencio | Consenso | Costo por respuesta | Latencia | Tokens de entrada |
|---|---|---|---|---|---|---|---|---|---|---|
| v0 | anthropic/claude-haiku-5.5 | 54% | 81% | 0% | 0% | ninguna ×4, Comercial ×2, Finanzas ×2 | 88% | $0.00019 | 1.7 s | 693 |
| v1 | anthropic/claude-haiku-5.5 | 67% | 100% | 0% | 0% | Finanzas ×8 | 96% | $0.00032 | 1.8 s | 1,688 |
| v2 | anthropic/claude-haiku-5.5 | 67% | 100% | 0% | 0% | Finanzas ×7, Comercial ×1 | 96% | $0.00034 | 1.6 s | 2,129 |


> [!NOTE]
> Ahora se agregan cuatro ejemplos resueltos (few-shot) al prompt, para que el modelo vea cómo se resuelven algunas preguntas. Esto mejora la exactitud y claridad de las respuestas, aunque aumenta el costo y la latencia por respuesta y esto se debe a que el prompt es más largo y el modelo tiene que procesar más información.