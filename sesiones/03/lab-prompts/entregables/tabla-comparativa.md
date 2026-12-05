# Tabla comparativa de resultados entre prompt v0, v1, v2 y v3

| Prompt | Modelo | Exactitud | Claras | Preguntó si era ambigua | Preguntó de más | Escogió en silencio | Consenso | Costo por respuesta | Latencia | Tokens de entrada |
|---|---|---|---|---|---|---|---|---|---|---|
| v0 | anthropic/claude-haiku-5.5 | 54% | 81% | 0% | 0% | ninguna ×4, Comercial ×2, Finanzas ×2 | 88% | $0.00019 | 1.7 s | 693 |
| v1 | anthropic/claude-haiku-5.5 | 67% | 100% | 0% | 0% | Finanzas ×8 | 96% | $0.00032 | 1.8 s | 1,688 |
| v2 | anthropic/claude-haiku-5.5 | 67% | 100% | 0% | 0% | Finanzas ×7, Comercial ×1 | 96% | $0.00034 | 1.6 s | 2,129 |
| v2 - mio | anthropic/claude-haiku-5.5 | 100% | 100% | 100% | 0% | — | 100% | $0.00036 | 1.7 s | 2,322 |
| v3 | anthropic/claude-haiku-5.5 | 100% | 100% | 100% | 0% | — | 100% | $0.00035 | 1.5 s | 2,537 |
| v3 | anthropic/claude-haiku-5.5 | 83% | 100% | 67% | 0% | Por monto ×3 | 100% | $0.00037 | 1.6 s | 2,534