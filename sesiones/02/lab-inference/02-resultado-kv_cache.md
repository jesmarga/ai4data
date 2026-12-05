# Resultado de kv-cache en modelo local

- Modelo: bonsai-2:9b

**Comando:**

```bash
uv run sesiones/02/lab-inference/kv_cache.py
```
**Resultado:**

```bash
modelo bonsai-2:9b · 20 filas del caso en el prompt

                                  tokens leídos  del caché   prefill  tokens escritos   decode
1 · en frío                               1,090          0   205.32s               83   23.18s
2 · mismo prompt                          1,090      1,086     0.76s               83   17.80s
3 · otra pregunta al final                1,094        578    81.95s                8    1.58s
4 · cambia el primer carácter             1,090          0   173.81s               83   18.84s

velocidad, en frío:
  prefill      5.3 tokens/s leídos   (1,090 tokens en 205.3 s)
  decode       3.6 tokens/s escritos (83 tokens en 23.2 s)
  (cargar el modelo en memoria tomó 3.9 s más, aparte)

con caché, el mismo prompt se leyó en 0.76 s en lugar de 205.3 s; escribir tardó igual (17.8 s):
  el caché ahorra leer, no escribir.
otra pregunta al final: se reusaron 578 de 1,094 tokens; el resto se volvió a leer.
un carácter distinto al principio: 0 del caché. El caché sirve solo para un prefijo idéntico.
```

> [!NOTE]
> Como se puede notar el modelo local tarda mucho en  leer los tokens por primera vez y esto se debe tambien a que mi hardware no es suficientemente potente para que el modelo pueda correr con un mejor rendimiento. Sin embargo, el uso del kv-cache permite que las siguientes inferencias sean mucho más rápidas, ya que se reutilizan los tokens previamente leídos, siempre y cuando el prefijo del prompt sea idéntico.