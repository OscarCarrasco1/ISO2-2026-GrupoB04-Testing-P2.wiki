# Paso 2: diseño de los casos de prueba

**Hecho por la pareja 3:** Alberto Calvo de Mora Riballo y Álvaro Braojos Martín. El documento completo, con todas las justificaciones, es [ISO2-2026-GrupoB04-Testing-P2.pdf](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2/blob/develop/ISO2-2026-GrupoB04-Testing-P2.pdf). Esta página resume sus diez apartados.

## Suposiciones

| Id | Duda del enunciado | Decisión |
|---|---|---|
| S1 | No hay rangos válidos | Nota en [0, 10], renta y distancia ≥ 0, discapacidad en [0, 100] y hermanos ≥ 0 |
| S2 | Dato fuera de rango | El constructor de `Estudiante` lanza una excepción |
| S3 | Residencia llega a 8,4 y Excelencia empieza en 8,5 | Residencia es 6,5 ≤ nota < 8,5 |
| S4 | Se pueden cumplir varias becas | Una sola: Excelencia, Residencia, Inclusión y Familia Numerosa, en ese orden |
| S5 | No se cumple ninguna | `SIN_BECA`; no es un error |
| S6 | Operadores de comparación | Lectura literal del enunciado |
| S7 | Estudiante nulo | `evaluar(null)` lanza `IllegalArgumentException` |

## 1. Pseudocódigo

Las etiquetas C1 a C7 y D0 a D4 se usan en los apartados 8 y 9.

```text
Estudiante(nota, renta: BigDecimal, distancia, discapacidad, hermanos)
  SI NO (nota >= 0 Y nota <= 10)         LANZAR NotaInvalidaException          // C1
  SI renta = NULO                        LANZAR EstudianteInvalidoException    // C2
  SI renta < 0                           LANZAR DatoNegativoException          // C3
  SI NO (distancia >= 0) O es infinita   LANZAR DatoNegativoException          // C4
  SI discapacidad < 0 O > 100            LANZAR DiscapacidadInvalidaException  // C5
  SI hermanos < 0                        LANZAR DatoNegativoException          // C6

Estudiante(nota, renta: double, distancia, discapacidad, hermanos)
  SI renta no es finita                  LANZAR DatoNegativoException          // C7
  llamar al constructor anterior

evaluar(e)
  SI e = NULO                            LANZAR IllegalArgumentException       // D0
  SI nota >= 8,5 Y renta < 30000         DEVOLVER EXCELENCIA                   // D1
  SI nota >= 6,5 Y nota < 8,5 Y renta < 20000 Y distancia > 50
                                         DEVOLVER RESIDENCIA                   // D2
  SI discapacidad >= 33 Y nota >= 5      DEVOLVER INCLUSION                    // D3
  SI nota >= 5 Y renta < 15000 Y hermanos >= 3
                                         DEVOLVER FAMILIA_NUMEROSA             // D4
  DEVOLVER SIN_BECA
```

C1 se escribe en negativo para rechazar también NaN, con el que cualquier comparación es falsa.

## 2. Unidades de prueba

| Unidad | Método | Qué se comprueba |
|---|---|---|
| U1 | Los dos constructores de `Estudiante` | Aceptan datos dentro de rango y lanzan la excepción adecuada con los demás |
| U2 | `EvaluadorBecasEstandar.evaluar` | Devuelve la beca correcta según las reglas y la prioridad |

La interfaz de consola y el enumerado no tienen lógica de negocio y quedan fuera del diseño. Aun así, el Paso 3 los prueba.

## 3. Variables

| Variable | Tipo | Dominio válido | Límites de negocio |
|---|---|---|---|
| nota | `double` | [0, 10] | 5,0 · 6,5 · 8,5 |
| renta | `BigDecimal` o `double` (€) | ≥ 0, no nula | 15.000 · 20.000 · 30.000 |
| distancia | `double` (km) | ≥ 0, finita | 50 |
| discapacidad | `int` (%) | [0, 100] | 33 |
| hermanos | `int` | ≥ 0 | 3 |
| estudiante | Referencia | No nulo | |

## 4. Valores de prueba

Técnicas: **CE** = clases de equivalencia, **VL** = valores límite, **CJ** = conjetura de errores. Son **61 valores** (41 válidos y 20 inválidos) más el estudiante nulo.

| Variable | CE | VL | CJ | Total |
|---|---|---|---|---|
| nota | −3 · 2,5 · 5,75 · 7,5 · 9,25 · 12 | −0,01 · 0 · 4,99 · 5 · 6,49 · 6,5 · 8,49 · 8,5 · 10 · 10,01 | 8,45 · NaN | 18 |
| renta (€) | −500 · 7.500 · 17.500 · 25.000 · 45.000 | −0,01 · 0 · 14.999,99 · 15.000 · 19.999,99 · 20.000 · 29.999,99 · 30.000 | NaN · +∞ · `null` | 16 |
| distancia (km) | −10 · 25 · 120 | −0,01 · 0 · 50 · 50,01 | NaN · +∞ | 9 |
| discapacidad (%) | −10 · 15 · 65 · 150 | −1 · 0 · 32 · 33 · 100 · 101 | | 10 |
| hermanos | −2 · 1 · 5 | −1 · 0 · 2 · 3 | 2.147.483.647 | 8 |
| estudiante | | | `null` | 1 |

Clases de equivalencia:

| Variable | Clases válidas | Clases inválidas |
|---|---|---|
| nota | [0, 5) · [5, 6,5) · [6,5, 8,5) · [8,5, 10] | < 0 · > 10 |
| renta | [0, 15.000) · [15.000, 20.000) · [20.000, 30.000) · ≥ 30.000 | < 0 · no numérica o nula |
| distancia | [0, 50] · > 50 | < 0 |
| discapacidad | [0, 33) · [33, 100] | < 0 · > 100 |
| hermanos | [0, 3) · ≥ 3 | < 0 |

## 5. Número máximo de casos

18 × 16 × 9 × 10 × 8 + 1 = **207.361 casos**. El último es el estudiante nulo, que no se combina con nada.

Solo 13 × 11 × 5 × 6 × 6 = 25.740 combinaciones son totalmente válidas. Las otras 181.620 (el 88 %) terminan en una excepción del constructor.

## 6. Each use

Son **34 casos**: 13 con los valores válidos, 20 con un solo valor inválido cada uno y el estudiante nulo. Poner varios valores inválidos juntos escondería errores, porque la excepción salta con el primero.

**Valores válidos**

| Caso | Nota | Renta (€) | Distancia (km) | Discapacidad (%) | Hermanos | Resultado esperado |
| --- | --- | --- | --- | --- | --- | --- |
| EU01 | 0 | 45.000 | 0 | 0 | 0 | `SIN_BECA` |
| EU02 | 2,5 | 30.000 | 25 | 15 | 1 | `SIN_BECA` |
| EU03 | 4,99 | 7.500 | 50 | 100 | 5 | `SIN_BECA` |
| EU04 | 5 | 14.999,99 | 120 | 0 | 3 | `FAMILIA_NUMEROSA` |
| EU05 | 5,75 | 0 | 25 | 33 | 2.147.483.647 | `INCLUSION` |
| EU06 | 6,49 | 19.999,99 | 120 | 32 | 2 | `SIN_BECA` |
| EU07 | 6,5 | 17.500 | 50,01 | 15 | 0 | `RESIDENCIA` |
| EU08 | 7,5 | 20.000 | 120 | 0 | 1 | `SIN_BECA` |
| EU09 | 8,45 | 15.000 | 50,01 | 65 | 2 | `RESIDENCIA` |
| EU10 | 8,49 | 25.000 | 0 | 32 | 5 | `SIN_BECA` |
| EU11 | 8,5 | 29.999,99 | 25 | 100 | 3 | `EXCELENCIA` |
| EU12 | 9,25 | 30.000 | 120 | 15 | 0 | `SIN_BECA` |
| EU13 | 10 | 7.500 | 0 | 33 | 5 | `EXCELENCIA` |

**Un valor inválido por caso.** El resto de datos son los del estudiante base: nota 7,5, renta 17.500 €, distancia 120 km, discapacidad 0 % y 1 hermano.

| Casos | Variable | Valores | Resultado esperado |
|---|---|---|---|
| EU14 a EU18 | nota | −3 · 12 · −0,01 · 10,01 · NaN | `NotaInvalidaException` |
| EU19 a EU22 | renta | −500 · −0,01 · NaN · +∞ | `DatoNegativoException` |
| EU23 | renta | `null` | `EstudianteInvalidoException` |
| EU24 a EU27 | distancia | −10 · −0,01 · NaN · +∞ | `DatoNegativoException` |
| EU28 a EU31 | discapacidad | −10 · 150 · −1 · 101 | `DiscapacidadInvalidaException` |
| EU32 y EU33 | hermanos | −2 · −1 | `DatoNegativoException` |
| EU34 | estudiante | `null` | `IllegalArgumentException` |

## 7. Pairwise

Se trabaja en dos niveles. Los valores inválidos no se combinan: se prueban uno a uno en EU14 a EU33.

**A mano, con un representante de cada clase válida: 16 casos.** Cubren las **76 parejas** posibles. Algoritmo de clase:

1. Se ordenan las variables por número de valores: nota (4), renta (4), distancia (2), discapacidad (2) y hermanos (2).
2. Se combinan las dos primeras: 4 × 4 = 16 filas, el mínimo posible.
3. Se añaden las demás variables eligiendo el valor que cubre más parejas nuevas.
4. Se comprueba que no queda ninguna pareja sin cubrir.
5. Se aprovechan los valores libres: en PW05 se pone hermanos = 5 para que aparezca Familia Numerosa.

| Caso | Nota | Renta (€) | Distancia (km) | Discapacidad (%) | Hermanos | Resultado esperado |
| --- | --- | --- | --- | --- | --- | --- |
| PW01 | 2,5 | 7.500 | 25 | 15 | 1 | `SIN_BECA` |
| PW02 | 2,5 | 17.500 | 120 | 65 | 5 | `SIN_BECA` |
| PW03 | 2,5 | 25.000 | 25 | 65 | 1 | `SIN_BECA` |
| PW04 | 2,5 | 45.000 | 25 | 15 | 5 | `SIN_BECA` |
| PW05 | 5,75 | 7.500 | 120 | 15 | 5 | `FAMILIA_NUMEROSA` |
| PW06 | 5,75 | 17.500 | 25 | 15 | 1 | `SIN_BECA` |
| PW07 | 5,75 | 25.000 | 120 | 15 | 5 | `SIN_BECA` |
| PW08 | 5,75 | 45.000 | 120 | 65 | 1 | `INCLUSION` |
| PW09 | 7,5 | 7.500 | 25 | 65 | 5 | `INCLUSION` |
| PW10 | 7,5 | 17.500 | 120 | 15 | 1 | `RESIDENCIA` |
| PW11 | 7,5 | 25.000 | 25 | 15 | 1 | `SIN_BECA` |
| PW12 | 7,5 | 45.000 | 25 | 15 | 1 | `SIN_BECA` |
| PW13 | 9,25 | 7.500 | 25 | 15 | 1 | `EXCELENCIA` |
| PW14 | 9,25 | 17.500 | 120 | 65 | 5 | `EXCELENCIA` |
| PW15 | 9,25 | 25.000 | 25 | 15 | 1 | `EXCELENCIA` |
| PW16 | 9,25 | 45.000 | 25 | 15 | 1 | `SIN_BECA` |

PW09 y PW14 también prueban la prioridad entre becas.

**Con los 41 valores válidos: 143 casos**, el mínimo posible (13 notas × 11 rentas). Cubren las **647 parejas**. Están en el [anexo](Anexo-pairwise).

La cobertura de las parejas está comprobada con un script. El PDF incluye el modelo para PICT, pero no se ha contrastado el resultado con ese programa.

## 8. Cobertura de decisiones

Con **13 casos** cada decisión sale verdadera y falsa al menos una vez. Un guion indica que la decisión no se llega a evaluar.

| Caso | Nota | Renta (€) | Distancia (km) | Discapacidad (%) | Hermanos | D0 | D1 | D2 | D3 | D4 | Resultado esperado |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DC01 | Estudiante nulo | | | | | V | – | – | – | – | `IllegalArgumentException` |
| DC02 | 9,25 | 7.500 | 25 | 15 | 1 | F | V | – | – | – | `EXCELENCIA` |
| DC03 | 7,5 | 17.500 | 120 | 15 | 1 | F | F | V | – | – | `RESIDENCIA` |
| DC04 | 5,75 | 45.000 | 25 | 65 | 1 | F | F | F | V | – | `INCLUSION` |
| DC05 | 5,75 | 7.500 | 25 | 15 | 5 | F | F | F | F | V | `FAMILIA_NUMEROSA` |
| DC06 | 2,5 | 7.500 | 25 | 15 | 1 | F | F | F | F | F | `SIN_BECA` |

En las decisiones de los constructores, el caso falso lo da cualquier estudiante válido. El verdadero, uno de estos, con el resto de datos del estudiante base:

| Caso | Decisión verdadera | Dato | Resultado esperado |
|---|---|---|---|
| DC07 | C1 | nota = −3 | `NotaInvalidaException` |
| DC08 | C2 | renta = `null` | `EstudianteInvalidoException` |
| DC09 | C3 | renta = −500 | `DatoNegativoException` |
| DC10 | C4 | distancia = −10 | `DatoNegativoException` |
| DC11 | C5 | discapacidad = −10 | `DiscapacidadInvalidaException` |
| DC12 | C6 | hermanos = −2 | `DatoNegativoException` |
| DC13 | C7 | renta = NaN | `DatoNegativoException` |

## 9. Cobertura MC/DC

Son **25 casos**. En una decisión con condiciones unidas por «y», se parte de un caso con todas verdaderas y se pone a falso una cada vez. La columna de condiciones sigue el orden del pseudocódigo.

| Caso | Decisión | Condiciones | Nota | Renta (€) | Distancia (km) | Discapacidad (%) | Hermanos | Resultado esperado |
|---|---|---|---|---|---|---|---|---|
| MC01 | D1 | V V | 9,25 | 7.500 | 25 | 15 | 1 | `EXCELENCIA` |
| MC02 | D1 | F V | 7,5 | 7.500 | 25 | 15 | 1 | `SIN_BECA` |
| MC03 | D1 | V F | 9,25 | 45.000 | 25 | 15 | 1 | `SIN_BECA` |
| MC04 | D2 | V V V V | 7,5 | 17.500 | 120 | 15 | 1 | `RESIDENCIA` |
| MC05 | D2 | F V V V | 2,5 | 17.500 | 120 | 15 | 1 | `SIN_BECA` |
| MC06 | D2 | V V F V | 7,5 | 25.000 | 120 | 15 | 1 | `SIN_BECA` |
| MC07 | D2 | V V V F | 7,5 | 17.500 | 25 | 15 | 1 | `SIN_BECA` |
| MC08 | D3 | V V | 5,75 | 45.000 | 25 | 65 | 1 | `INCLUSION` |
| MC09 | D3 | F V | 5,75 | 45.000 | 25 | 15 | 1 | `SIN_BECA` |
| MC10 | D3 | V F | 2,5 | 45.000 | 25 | 65 | 1 | `SIN_BECA` |
| MC11 | D4 | V V V | 5,75 | 7.500 | 25 | 15 | 5 | `FAMILIA_NUMEROSA` |
| MC12 | D4 | F V V | 2,5 | 7.500 | 25 | 15 | 5 | `SIN_BECA` |
| MC13 | D4 | V F V | 5,75 | 17.500 | 25 | 15 | 5 | `SIN_BECA` |
| MC14 | D4 | V V F | 5,75 | 7.500 | 25 | 15 | 1 | `SIN_BECA` |

Validación de los datos, sobre el estudiante base:

| Caso | Decisión | Dato | Resultado esperado |
|---|---|---|---|
| MC15 | C1, nota < 0 | nota = −3 | `NotaInvalidaException` |
| MC16 | C1, nota > 10 | nota = 12 | `NotaInvalidaException` |
| MC17 | C2 | renta = `null` | `EstudianteInvalidoException` |
| MC18 | C3 | renta = −500 | `DatoNegativoException` |
| MC19 | C4, distancia negativa | distancia = −10 | `DatoNegativoException` |
| MC20 | C4, distancia infinita | distancia = +∞ | `DatoNegativoException` |
| MC21 | C5, menor que 0 | discapacidad = −10 | `DiscapacidadInvalidaException` |
| MC22 | C5, mayor que 100 | discapacidad = 150 | `DiscapacidadInvalidaException` |
| MC23 | C6 | hermanos = −2 | `DatoNegativoException` |
| MC24 | C7 | renta = NaN | `DatoNegativoException` |
| MC25 | D0 | estudiante = `null` | `IllegalArgumentException` |

**Excepción justificada.** La condición «nota < 8,5» de D2 no se puede demostrar con MC/DC. Si la nota es 8,5 o más y la renta es menor de 20.000 €, ya se ha devuelto Excelencia en D1. Es una condición redundante que se mantiene porque hace la regla más clara.

## 10. Comentario de los resultados

| Conjunto | Casos | Qué garantiza |
|---|---|---|
| Todas las combinaciones | 207.361 | Todo, pero es inabordable |
| Each use | 34 | Cada valor se prueba al menos una vez |
| Pairwise a mano | 16 | Cada pareja de clases válidas |
| Pairwise completo | 143 | Cada pareja de valores válidos |
| Decisiones | 13 | Cada decisión, verdadera y falsa |
| MC/DC | 25 | Cada condición influye por sí sola, salvo la excepción justificada |

- **Pairwise no asegura todas las reglas.** Residencia y Familia Numerosa dependen de 3 o 4 variables. En los 143 casos solo aparecen 8 y 3 veces.
- **Decisiones y MC/DC pasan por todas las ramas con pocos casos**, pero no prueban los valores límite. Conviene combinarlos con los del apartado 4.
- **La implementación condiciona el diseño.** El orden de las reglas decide qué beca gana y qué condiciones son alcanzables. Validar en el constructor separa los casos inválidos. Usar `double` obliga a probar NaN e infinito, y usar `BigDecimal`, la renta nula.

Todos los casos dieron el resultado esperado. Los resultados están en el [informe de testing](Informe-de-testing).
