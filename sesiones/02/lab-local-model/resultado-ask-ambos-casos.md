# Resultado de ask en modelo local

- Modelo: bonsai-2:9b

## Razonamiento activado
**Comando:**
```bash
uv run sesiones/02/lab-local-model/ask.py
```
**Resultado:**
```bash
modelo bonsai-2:9b · en tu laptop · http://localhost:11434/v1
pregunta: En una frase: ¿qué es un token para un modelo de lenguaje?

Un token es un pedazo de texto
Un token es la unidad mínima de texto que el modelo divide y procesa para comprender y generar lenguaje.

tokens   25 de entrada · 1263 de salida
tiempo   502.8 s
velocidad 2.5 tokens de salida por segundo
costo    $0: corre en tu máquina (pagas en luz, memoria y paciencia)
```
---
## Razonamiento desactivado
**Comando:**
```bash
uv run sesiones/02/lab-local-model/ask.py --no-thinking
```

**Resultado:**
```bash
modelo bonsai-2:9b · en tu laptop · http://localhost:11434/v1
pregunta: En una frase: ¿qué es un token para un modelo de lenguaje?

Un token en un modelo de lenguaje es la unidad básica de representación utilizada por el sistema para procesar y comprender el lenguaje, donde puede ser una palabra completa, un prefijo, una sufijo o un símbolo único.

tokens   27 de entrada · 45 de salida
tiempo   16.4 s
velocidad 2.7 tokens de salida por segundo
costo    $0: corre en tu máquina (pagas en luz, memoria y paciencia)
```