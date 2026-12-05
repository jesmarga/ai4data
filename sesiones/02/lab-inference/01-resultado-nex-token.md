# Resultado de next-token en modelo local

- Modelo: bonsai-2:9b

**Comando:**

```bash
uv run sesiones/02/lab-inference/next_token.py
```
**Resultado:**

```bash
number of parameters: 0.79M
entra: '23+45=' → 7 tokens [0, 4, 5, 1, 6, 7, 12]

1 · paso a paso (greedy: siempre el más probable)
  paso 1  ya va: 23+45=
     6   97.7%  ███████████████████████████████████████
     5    1.3%  █
     7    0.9%  
     +    0.0%  
     ⏎    0.0%  
  paso 2  ya va: 23+45=6
     8   94.5%  ██████████████████████████████████████
     7    5.2%  ██
     9    0.2%  
     ⏎    0.0%  
     2    0.0%  
  paso 3  ya va: 23+45=68
     ⏎  100.0%  ████████████████████████████████████████
     +    0.0%  
     =    0.0%  
     8    0.0%  
     7    0.0%  

  respuesta greedy: 23+45=68  (es 68)

2 · la misma suma 10 veces, muestreando
  temperatura 0    1 distintas · '68'×10
  temperatura 0.7  1 distintas · '68'×10
  temperatura 1.5  3 distintas · '68'×8 · '69'×1 · '67'×1
```
---

**Comando:**

```bash
uv run sesiones/02/lab-inference/next_token.py --prompt "359+481="
```
**Resultado:**

```bash
number of parameters: 0.79M
entra: '359+481=' → 9 tokens [0, 5, 7, 11, 1, 6, 10, 3, 12]

1 · paso a paso (greedy: siempre el más probable)
  paso 1  ya va: 359+481=
     1   96.7%  ███████████████████████████████████████
     9    3.2%  █
     2    0.1%  
     8    0.0%  
     0    0.0%  
  paso 2  ya va: 359+481=1
     0   99.4%  ████████████████████████████████████████
     1    0.5%  
     9    0.0%  
     =    0.0%  
     +    0.0%  
  paso 3  ya va: 359+481=10
     9   87.9%  ███████████████████████████████████
     0   10.1%  ████
     1    0.8%  
     3    0.5%  
     2    0.3%  
  paso 4  ya va: 359+481=109
     ⏎  100.0%  ████████████████████████████████████████
     +    0.0%  
     =    0.0%  
     6    0.0%  
     5    0.0%  

  respuesta greedy: 359+481=109  (es 840)

2 · la misma suma 10 veces, muestreando
  temperatura 0    1 distintas · '109'×10
  temperatura 0.7  2 distintas · '109'×9 · '99'×1
  temperatura 1.5  3 distintas · '109'×7 · '100'×2 · '103'×1

```

---

**Comando:**

```bash
uv run sesiones/02/lab-inference/next_token.py --prompt "99+99="
```
**Resultado:**

```bash
number of parameters: 0.79M
entra: '99+99=' → 7 tokens [0, 11, 11, 1, 11, 11, 12]

1 · paso a paso (greedy: siempre el más probable)
  paso 1  ya va: 99+99=
     1   99.9%  ████████████████████████████████████████
     2    0.0%  
     5    0.0%  
     6    0.0%  
     0    0.0%  
  paso 2  ya va: 99+99=1
     8   63.2%  █████████████████████████
     9   35.7%  ██████████████
     2    0.6%  
     3    0.2%  
     ⏎    0.1%  
  paso 3  ya va: 99+99=18
     8   93.5%  █████████████████████████████████████
     7    5.7%  ██
     2    0.7%  
     9    0.1%  
     1    0.0%  
  paso 4  ya va: 99+99=188
     ⏎  100.0%  ████████████████████████████████████████
     +    0.0%  
     =    0.0%  
     0    0.0%  
     5    0.0%  

  respuesta greedy: 99+99=188  (es 198)

2 · la misma suma 10 veces, muestreando
  temperatura 0    1 distintas · '188'×10
  temperatura 0.7  2 distintas · '188'×8 · '198'×2
  temperatura 1.5  3 distintas · '188'×6 · '198'×3 · '197'×1
```


> [!NOTE]
> 