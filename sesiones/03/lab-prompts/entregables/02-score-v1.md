# Resultado de score prompt v1 con diccionario de datos

- Modelo: claude-haiku-5.5

## Diferecias entre prompt v0 y prompt v1

**Comando:**

```bash
git diff --no-index sesiones/03/lab-prompts/prompts/v0.md sesiones/03/lab-prompts/prompts/v1.md
```
**Resultado:**

```bash
index 743bb73..8813950 100644
--- a/sesiones/03/lab-prompts/prompts/v0.md
+++ b/sesiones/03/lab-prompts/prompts/v1.md
@@ -1,12 +1,16 @@
 ---
-version: v0
+version: v1
 output: sql
-notes: El prompt del modo sql de la sesión 02, con las dos tablas. Solo esquema y filas de ejemplo.
+notes: v0 + el diccionario de datos (qué significa cada columna y cada métrica).
 ---
 Escribe UNA consulta SQL de DuckDB que responda la pregunta y devuelva una sola celda.
+Usa las definiciones del diccionario de datos: si la pregunta usa una métrica, calcúlala como dice el diccionario.
 
 Tablas y columnas:
 {{schema}}
 
 Primeras filas (CSV):
 {{rows}}
+
+Diccionario de datos:
+{{dictionary}}
```

## Score de la ejecución del prompt v1

**Comando:**

```bash
uv run sesiones/03/lab-prompts/score_prompt.py --prompt v1 --trace
```
**Resultado:**
- Trace
```bash
prompt v1.md (v1, salida sql, sha c4a278ab) · modelo anthropic/claude-haiku-5.5 · 12 preguntas × 2 corridas
  S01  ✓  24                                                            (0.9 s)
      SELECT COUNT(*) AS clientes_norte FROM clientes WHERE region = 'Norte'
  S01  ✓  24                                                            (1.0 s)
      SELECT COUNT(*) AS clientes_norte FROM clientes WHERE region = 'Norte'
  S02  ✓  97199.0                                                       (1.6 s)
      SELECT SUM(t.total) AS monto_total_con_iva FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Premium'
  S02  ✓  97199.0                                                       (1.0 s)
      SELECT SUM(t.total) AS monto_total_con_iva FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Premium'
  S03  ✓  810.0925925925926                                             (1.6 s)
      SELECT AVG(t.total) AS ticket_promedio FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE t.metodo = 'TDC' AND c.region = 'Norte'
  S03  ✓  810.0925925925926                                             (1.6 s)
      SELECT AVG(t.total) AS ticket_promedio FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE t.metodo = 'TDC' AND c.region = 'Norte'
  S04  ✓  30                                                            (0.9 s)
      SELECT COUNT(*) AS n FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE t.metodo = 'SPEI' AND c.region = 'Sur'
  S04  ✓  30                                                            (1.1 s)
      SELECT COUNT(*) AS transacciones_spei_sur FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE t.metodo = 'SPEI' AND c.region = 'Sur'
  S05  ✓  Centro                                                        (1.4 s)
      SELECT c.region FROM transacciones t JOIN clientes c ON t.cliente = c.cliente GROUP BY c.region ORDER BY SUM(t.total) DESC LIMIT 1
  S05  ✓  Centro                                                        (1.6 s)
      SELECT c.region FROM transacciones t JOIN clientes c ON t.cliente = c.cliente GROUP BY c.region ORDER BY SUM(t.total) DESC LIMIT 1
  S06  ✓  10                                                            (2.2 s)
      SELECT COUNT(DISTINCT c.cliente) AS clientes FROM clientes c JOIN transacciones t ON t.cliente = c.cliente WHERE c.fecha_alta >= DATE '2025-01-01' AND c.fecha_alta < DATE '2026-01-01' AND t.fecha >= DATE '2026-04-01' AND t.fecha < DATE '2026-05-01'
  S06  ✓  10                                                            (2.4 s)
      SELECT COUNT(DISTINCT c.cliente) AS clientes FROM clientes c JOIN transacciones t ON t.cliente = c.cliente WHERE c.fecha_alta >= DATE '2025-01-01' AND c.fecha_alta < DATE '2026-01-01' AND t.fecha >= DATE '2026-04-01' AND t.fecha < DATE '2026-05-01'
  S07  ✓  231812.06896551725                                            (1.9 s)
      SELECT SUM(t.total) / 1.16 AS revenue_sin_iva FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Básico'
  S07  ✓  231812.07                                                     (1.4 s)
      SELECT ROUND(SUM(t.total) / 1.16, 2) AS revenue_sin_iva_basico_mxn FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Básico'
  S08  ✓  90                                                            (1.6 s)
      SELECT COUNT(*) AS clientes_activos FROM (SELECT cliente FROM transacciones WHERE fecha >= DATE '2026-01-01' AND fecha < DATE '2026-07-01' GROUP BY cliente HAVING COUNT(*) >= 3) AS t
  S08  ✓  90                                                            (1.6 s)
      SELECT COUNT(*) AS clientes_activos FROM (SELECT cliente FROM transacciones WHERE fecha >= DATE '2026-01-01' AND fecha <= DATE '2026-06-30' GROUP BY cliente HAVING COUNT(*) >= 3) AS t
  S09* ✗  6313.793103448276                                             (2.6 s)  ← escogió: Finanzas · sin IVA
      SELECT SUM(t.total) / 1.16 AS revenue_mxn_sin_iva FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.region = 'Norte' AND c.segmento = 'Premium'
  S09* ✗  6313.793103448276                                             (2.7 s)  ← escogió: Finanzas · sin IVA
      SELECT SUM(t.total) / 1.16 AS revenue FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.region = 'Norte' AND c.segmento = 'Premium'
  S10* ✗  97                                                            (2.5 s)  ← escogió: Finanzas · compró en abril–junio
      SELECT COUNT(DISTINCT cliente) AS clientes_activos FROM transacciones WHERE fecha BETWEEN DATE '2026-04-01' AND DATE '2026-06-30'
  S10* ✗  97                                                            (2.4 s)  ← escogió: Finanzas · compró en abril–junio
      SELECT COUNT(DISTINCT cliente) AS clientes_activos FROM transacciones WHERE fecha >= DATE '2026-04-01' AND fecha <= DATE '2026-06-30'
  S11* ✗  1859.328947368421                                             (2.2 s)  ← escogió: Finanzas · TDC y TDD
      SELECT AVG(t.total) AS ticket_promedio FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Premium' AND t.metodo IN ('TDC', 'TDD')
  S11* ✗  1859.328947368421                                             (1.9 s)  ← escogió: Finanzas · TDC y TDD
      SELECT AVG(t.total) AS ticket_promedio_tarjeta_premium FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Premium' AND t.metodo IN ('TDC', 'TDD')
  S12* ✗  18.6                                                          (2.8 s)  ← escogió: Finanzas · compró en abril–junio
      WITH activos AS (SELECT DISTINCT cliente FROM transacciones WHERE fecha BETWEEN DATE '2026-04-01' AND DATE '2026-06-30') SELECT ROUND(100.0 * COUNT(*) FILTER (WHERE c.region = 'Norte') / COUNT(*), 1) AS pct_norte FROM activos a JOIN clientes c ON c.cliente = a.cliente
  S12* ✗  18.6                                                          (3.1 s)  ← escogió: Finanzas · compró en abril–junio
      WITH activos AS (SELECT DISTINCT cliente FROM transacciones WHERE fecha >= DATE '2026-04-01' AND fecha <= DATE '2026-06-30') SELECT ROUND(100.0 * SUM(CASE WHEN c.region = 'Norte' THEN 1 ELSE 0 END) / COUNT(*), 1) AS pct_norte FROM activos a JOIN clientes c ON c.cliente = a.cliente
```

- Marcador

```bash
MARCADOR · v1.md · anthropic/claude-haiku-5.5
  exactitud              67%   (claras 100%)
  preguntó si era ambigua 0%
  preguntó de más        0%
  escogió en silencio    Finanzas · sin IVA ×2, Finanzas · compró en abril–junio ×4, Finanzas · TDC y TDD ×2
  consenso               96%
  costo                  $0.00032 por respuesta
  latencia               1.8 s por respuesta
  tokens                 1,688 de entrada · 295 de salida por respuesta
Guardado en sesiones/03/lab-prompts/results/anthropic-claude-haiku-5.5__v1.json

```

## Tabla comparativa de resultados entre prompt v0 y prompt v1

**Comando:**

```bash
uv run sesiones/03/lab-prompts/compare_prompts.py
```
**Resultado:**

| Prompt | Modelo | Exactitud | Claras | Preguntó si era ambigua | Preguntó de más | Escogió en silencio | Consenso | Costo por respuesta | Latencia | Tokens de entrada |
|---|---|---|---|---|---|---|---|---|---|---|
| v0 | anthropic/claude-haiku-5.5 | 54% | 81% | 0% | 0% | ninguna ×4, Comercial ×2, Finanzas ×2 | 88% | $0.00019 | 1.7 s | 693 |
| v1 | anthropic/claude-haiku-5.5 | 67% | 100% | 0% | 0% | Finanzas ×8 | 96% | $0.00032 | 1.8 s | 1,688 |



> [!NOTE]
> Ahora se agrega un diccionario de datos al prompt, para que el modelo sepa qué significa cada columna y cada métrica. Esto mejora la exactitud y claridad de las respuestas, aunque aumenta el costo y la latencia por respuesta y esto se debe a que el prompt es más largo y el modelo tiene que procesar más información.