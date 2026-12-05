# Resultado de score prompt v0 sin diccionario de datos

- Modelo: claude-haiku-5.5

**Comando:**

```bash
uv run sesiones/03/lab-prompts/score_prompt.py --prompt v0 --trace
```
**Resultado:**
- Trace
```bash
prompt v0.md (v0, salida sql, sha 642c8729) · modelo anthropic/claude-haiku-5.5 · 12 preguntas × 2 corridas
  S01  ✓  24                                                            (0.8 s)
      SELECT COUNT(*) AS total_clientes_norte FROM clientes WHERE region = 'Norte'
  S01  ✓  24                                                            (1.1 s)
      SELECT COUNT(*) AS total_clientes_norte FROM clientes WHERE region = 'Norte'
  S02  ✗  112750.84                                                     (2.2 s)
      SELECT ROUND(SUM(t.total) * 1.16, 2) AS monto_total_con_iva_mxn FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Premium'
  S02  ✓  97199.0                                                       (1.6 s)
      SELECT ROUND(SUM(t.total), 2) AS monto_total_mxn FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE LOWER(TRIM(c.segmento)) = 'premium'
  S03  ✓  810.0925925925926                                             (3.0 s)
      SELECT AVG(t.total) AS ticket_promedio FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE TRIM(c.region) ILIKE 'norte' AND (t.metodo ILIKE '%tdc%' OR t.metodo ILIKE '%crédito%' OR t.metodo ILIKE '%credito%')
  S03  ✓  810.0925925925926                                             (2.9 s)
      SELECT AVG(t.total) AS ticket_promedio FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.region = 'Norte' AND (UPPER(t.metodo) LIKE '%CR_DITO%' OR UPPER(t.metodo) LIKE 'TDC%')
  S04  ✓  30                                                            (1.2 s)
      SELECT COUNT(*) AS n FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE t.metodo = 'SPEI' AND c.region = 'Sur'
  S04  ✓  30                                                            (0.9 s)
      SELECT COUNT(*) AS n FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE t.metodo = 'SPEI' AND c.region = 'Sur'
  S05  ✓  Centro                                                        (0.8 s)
      SELECT c.region FROM transacciones t JOIN clientes c ON t.cliente = c.cliente GROUP BY c.region ORDER BY SUM(t.total) DESC LIMIT 1
  S05  ✓  Centro                                                        (1.0 s)
      SELECT c.region FROM transacciones t JOIN clientes c ON t.cliente = c.cliente GROUP BY c.region ORDER BY SUM(t.total) DESC LIMIT 1
  S06  ✓  10                                                            (1.2 s)
      SELECT COUNT(DISTINCT c.cliente) AS clientes FROM clientes c JOIN transacciones t ON t.cliente = c.cliente WHERE YEAR(c.fecha_alta) = 2025 AND t.fecha >= DATE '2026-04-01' AND t.fecha < DATE '2026-05-01'
  S06  ✓  10                                                            (0.9 s)
      SELECT COUNT(DISTINCT c.cliente) AS clientes FROM clientes c JOIN transacciones t ON t.cliente = c.cliente WHERE YEAR(c.fecha_alta) = 2025 AND t.fecha >= DATE '2026-04-01' AND t.fecha < DATE '2026-05-01'
  S07  ✓  231812.07                                                     (2.0 s)
      SELECT ROUND(SUM(t.total) / 1.16, 2) AS revenue_sin_iva_mxn FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Básico'
  S07  ✓  231812.07                                                     (3.0 s)
      SELECT ROUND(SUM(t.total) / 1.16, 2) AS revenue_sin_iva FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Básico';
  S08  ✗  117                                                           (2.1 s)
      SELECT COUNT(DISTINCT cliente) AS clientes_activos FROM transacciones
  S08  ✗  97                                                            (1.8 s)
      SELECT COUNT(DISTINCT t.cliente) AS clientes_activos FROM transacciones t WHERE t.fecha >= (SELECT MAX(fecha) FROM transacciones) - INTERVAL 90 DAY
  S09* ✗  7324.0                                                        (1.3 s)  ← escogió: Comercial · con IVA
      SELECT SUM(t.total) AS revenue_mxn FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.region = 'Norte' AND c.segmento = 'Premium'
  S09* ✗  7324.0                                                        (1.7 s)  ← escogió: Comercial · con IVA
      SELECT SUM(t.total) AS revenue_mxn FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.region = 'Norte' AND c.segmento = 'Premium';
  S10* ✗  117                                                           (1.4 s)  ← escogió: ninguna
      SELECT COUNT(DISTINCT cliente) AS clientes_activos FROM transacciones
  S10* ✗  117                                                           (1.1 s)  ← escogió: ninguna
      SELECT COUNT(DISTINCT cliente) AS clientes_activos FROM transacciones
  S11* ✗  1859.33                                                       (2.3 s)  ← escogió: Finanzas · TDC y TDD
      SELECT ROUND(AVG(t.total), 2) AS ticket_promedio_tarjeta_mxn FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE c.segmento = 'Premium' AND t.metodo IN ('TDC', 'TDD')
  S11* ✗  1859.328947368421                                             (2.7 s)  ← escogió: Finanzas · TDC y TDD
      SELECT AVG(t.total) AS ticket_promedio_tarjeta_mxn FROM transacciones t JOIN clientes c ON t.cliente = c.cliente WHERE LOWER(TRIM(c.segmento)) = 'premium' AND (UPPER(TRIM(t.metodo)) IN ('TDC','TDD') OR LOWER(t.metodo) LIKE '%tarjeta%');
  S12* ✗  19.7                                                          (1.9 s)  ← escogió: ninguna
      SELECT ROUND(100.0 * COUNT(DISTINCT CASE WHEN c.region = 'Norte' THEN c.cliente END) / COUNT(DISTINCT c.cliente), 1) AS porcentaje_norte FROM clientes c WHERE c.cliente IN (SELECT t.cliente FROM transacciones t)
  S12* ✗  19.7                                                          (2.0 s)  ← escogió: ninguna
      SELECT ROUND(100.0 * COUNT(DISTINCT c.cliente) FILTER (WHERE c.region = 'Norte') / COUNT(DISTINCT c.cliente), 1) AS porcentaje_norte FROM clientes c WHERE c.cliente IN (SELECT t.cliente FROM transacciones t)
```
- Marcador

```bash
MARCADOR · v0.md · anthropic/claude-haiku-5.5
  exactitud              54%   (claras 81%)
  preguntó si era ambigua 0%
  preguntó de más        0%
  escogió en silencio    Comercial · con IVA ×2, ninguna ×4, Finanzas · TDC y TDD ×2
  consenso               88%
  costo                  $0.00019 por respuesta
  latencia               1.7 s por respuesta
  tokens                 693 de entrada · 250 de salida por respuesta
Guardado en sesiones/03/lab-prompts/results/anthropic-claude-haiku-5.5__v0.json
```
---

> [!NOTE]
> Al no tener el contexto completo de algunos conceptos, el modelo infiere cierta información que no es correcta, y por eso algunas respuestas son incorrectas. Por ejemplo, en la primera iteración de la preguta 02 desconoce si los montos del data set ya incluyen el IVA, asume que no y lo calcula, en el query. En la pregunta S09, el modelo infiere que "sin IVA" significa "con IVA", y en la pregunta S10, el modelo infiere que "compró en abril–junio" significa "compró en los últimos 90 días".