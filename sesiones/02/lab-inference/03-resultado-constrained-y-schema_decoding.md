# Resultado de X en modelo local

- Modelo: modelo de la sesión 01 y bonsai-2:9b


## Modelo de la sesión 01

**Comando:**

```bash
uv run sesiones/02/lab-inference/constrained_decoding.py
```

**Resultado:**

```bash
number of parameters: 0.79M
generando 200 filas · libre…
generando 200 filas · restringida…

regla                           libre  restringida
  forma                        100.0%       100.0%
  cliente existe                99.5%       100.0%
  comercio existe              100.0%       100.0%
  método válido                100.0%       100.0%
  fecha válida                  97.5%       100.0%
  total = cantidad × precio     97.5%        98.0%
  pasa TODAS                    95.0%        98.0%

Restringidas que se ven perfectas y no lo son:
  2026-03-16,CLI-0269,Taller Mecánico Ruiz,EFECTIVO,3,1369.50,4009.50  <- total = cantidad × precio
  2026-01-30,CLI-0102,Librería Mar Abierto,TDD,3,784.00,2252.00  <- total = cantidad × precio
  2026-02-24,CLI-0129,Librería Mar Abierto,TDC,4,575.00,2200.00  <- total = cantidad × precio
  2026-01-04,CLI-0144,Librería Mar Abierto,SPEI,2,418.00,826.00  <- total = cantidad × precio
```

## Modelo bonsai, con JSON Schema

**Comando:**

```bash
uv run sesiones/02/lab-inference/schema_decoding.py
```

**Resultado:**

```bash
modelo bonsai-2:9b

1 · EL JSON SCHEMA QUE LE MANDAMOS (las listas largas, resumidas)
    Ollama lo convierte en una gramática. En cada paso, antes de elegir, los tokens que la
    romperían quedan con probabilidad cero. Eso es la máscara.

    {
      "type": "object",
      "required": [
        "filas"
      ],
      "additionalProperties": false,
      "properties": {
        "filas": {
          "type": "array",
          "minItems": 10,
          "maxItems": 10,
          "items": {
            "type": "object",
            "required": [
              "fecha",
              "cliente",
              "comercio",
              "metodo",
              "cantidad",
              "precio_unitario",
              "total"
            ],
            "additionalProperties": false,
            "properties": {
              "fecha": {
                "type": "string",
                "pattern": "^2026-0[1-6]-(0[1-9]|[12][0-9]|3[01])$"
              },
              "cliente": {
                "type": "string",
                "enum": [
                  "CLI-0001",
                  "CLI-0002",
                  "CLI-0003",
                  "… 117 valores en total",
                  "CLI-0120"
                ]
              },
              "comercio": {
                "type": "string",
                "enum": [
                  "Abarrotes La Esperanza",
                  "Café Tres Volcanes",
                  "Farmacia del Centro",
                  "… 12 valores en total",
                  "Óptica Visión Clara"
                ]
              },
              "metodo": {
                "type": "string",
                "enum": [
                  "EFECTIVO",
                  "SPEI",
                  "TDC",
                  "TDD"
                ]
              },
              "cantidad": {
                "type": "integer",
                "minimum": 1,
                "maximum": 5
              },
              "precio_unitario": {
                "type": "number"
              },
              "total": {
                "type": "number"
              }
            }
          }
        }
      }
    }

2 · LIBRE CONTRA RESTRINGIDA · 10 filas por modo · temperatura 1.3
    generando · libre…
    generando · restringida (JSON Schema)…

    regla                           libre  restringida
      forma                         10/10        10/10
      cliente existe                10/10        10/10
      comercio existe                7/10        10/10
      método válido                  7/10        10/10
      fecha válida                  10/10        10/10
      total = cantidad × precio     10/10        10/10
      pasa TODAS                     5/10        10/10

    Libres que rompen alguna regla:
      2026-01-05,CLI-0078,Mercado Central,FONDO,2,120.00,240.00  <- comercio existe, método válido
      2026-02-02,CLI-0045,Óptica Visión Clara,ELETRONICO,1,1150.00,1150.00  <- método válido
      2026-02-14,CLI-0099,Supermercado Urbano,EFECTIVO,3,28.50,85.50  <- comercio existe

3 · PASO A PASO · una fila a temperatura 0, con el mismo schema
    A temperatura 0 el modelo escribe el token PERMITIDO más probable. Así que toda opción más
    probable que la que escribió estaba prohibida: la máscara la quitó. Las probabilidades son
    las del modelo, antes de la máscara (sus 10 opciones más probables).

    paso  ya escrito (final)           escribe       su prob.   la máscara le quitó
       1  …                            '{'           0.00066%   ████████████████████ 98.4%  quería 'Aqu' 69.4%, '2' 18.5%
       5  …{⏎  "                       'fi'            0.026%   █████████████████    87.0%  quería 'trans' 32.4%, 'fecha' 22.3%
       6  …{⏎  "fi                     'la'          0.00054%   ██████████████████   88.7%  quería '":' 34.9%, 'esta' 31.4%
       7  …{⏎  "fila                   's'           0.00022%   ███████████████████  95.6%  quería '":' 82.4%, '_id' 4.4%
      41  …⏎      "cliente": "CLI-008  '8'              33.5%   ████████             38.0%  quería '7' 38.0%
      52  …088",⏎      "comercio": "T  'aller'          26.0%   █████████████        63.5%  quería 'ecn' 63.5%
      55  …omercio": "Taller Mecánico  ' R'              3.1%   ████████████         62.4%  quería ' El' 26.0%, ' Central' 17.7%
      56  …ercio": "Taller Mecánico R  'u'           1.9e-06%   ████████████████████ 99.7%  quería 'áp' 99.5%, 'á' 0.053%
    (más 104 pasos donde la máscara quitó menos de 1%: el modelo ya quería un token válido; --all-steps los imprime)

    DE CERCA · los 3 pasos donde la máscara quitó más

    paso 56 · ya escrito: …8",⏎      "comercio": "Taller Mecánico R
      ✗ fuera   'áp'             ██████████████████████████████ 99.5%
      ✗ fuera   'á'                                             0.053%
      ✗ fuera   'aps'                                           0.019%
      ✗ fuera   'Á'                                             0.019%
      ✗ fuera   'aton'                                          0.016%
      ✗ fuera   'aptor'                                         0.015%
      ✓ escrito 'u'                                             1.9e-06%

    paso 1 · ya escrito: …
      ✗ fuera   'Aqu'            █████████████████████          69.4%
      ✗ fuera   '2'              ██████                         18.5%
      ✗ fuera   'Bas'            █                              5.0%
      ✗ fuera   'Cl'             █                              1.8%
      ✗ fuera   '**'                                            1.7%
      ✗ fuera   'A'                                             1.2%
      ✓ escrito '{'                                             0.00066%

    paso 7 · ya escrito: …{⏎  "fila
      ✗ fuera   '":'             █████████████████████████      82.4%
      ✗ fuera   '_id'            █                              4.4%
      ✗ fuera   '_n'             █                              4.2%
      ✗ fuera   '_'              █                              3.0%
      ✗ fuera   '1'                                             0.3%
      ✗ fuera   '_an'                                           0.3%
      ✓ escrito 's'                                             0.00022%
      (✗ fuera: la máscara lo quitó · ¿?: menos probable que el escrito, no sabemos si estaba permitido)

    RESUMEN POR PARTE DEL JSON
    parte               pasos   la máscara intervino (>1%)   prob. quitada, promedio
    estructura             57                            4                     6.5%
    fecha                  12                            0                     0.0%
    cliente                 8                            1                     4.7%
    comercio                9                            3                    25.1%
    metodo                  5                            0                     0.0%
    cantidad                3                            0                     0.0%
    precio_unitario         8                            0                     0.0%
    total                  10                            0                     0.0%

    la fila que salió: { "filas": [ { "fecha": "2026-03-15", "cliente": "CLI-0088", "comercio": "Taller Mecánico Ruiz", "metodo": "EFECTIVO", "cantidad": 2, "precio_unitario": 150.00,

4 · EN LAS 10 FILAS DE LA PARTE 2 · temperatura 1.3
    9 de 978 tokens no eran la primera opción del modelo. Los más forzados:
      después de …''
        quería 'Aqu' (90.6%) · el schema le hizo escribir '{' (3.1e-05%)
      después de …'{   "'
        quería 'trans' (56.4%) · el schema le hizo escribir 'fil' (0.012%)
      después de …'      "precio_unitario": 95.'
        quería '0' (82.7%) · el schema le hizo escribir '7' (1.7%)
      después de …'    {       "fecha": "2026-0'
        quería '6' (97.1%) · el schema le hizo escribir '5' (2.3%)
      después de …'     "precio_unitario": 420.'
        quería '0' (96.7%) · el schema le hizo escribir '5' (3.3%)

    libre, primera línea: '2026-01-05,CLI-0078,Mercado Central,FONDO,2,120.00,240.00'
```


> [!NOTE]
> 