# Paso 1: programa

**Hecho por la pareja 2:** Héctor Espinosa Navarro y Pablo Pardo Sánchez. Código en la rama [`develop`](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2/tree/develop/src/main/java/es/uclm/esi/iso2/becas).

## Qué pide el enunciado

| Beca | Requisitos | Ayuda |
|---|---|---|
| Excelencia | Nota ≥ 8,5 y renta < 30.000 € | Exención de tasas y 1.000 € |
| Residencia | Nota entre 6,5 y 8,4, renta < 20.000 € y distancia > 50 km | Exención de tasas y ayuda de alojamiento |
| Familia Numerosa | Nota ≥ 5,0, renta < 15.000 € y 3 o más hermanos | Exención de tasas |
| Inclusión | Discapacidad ≥ 33 % y nota ≥ 5,0 | Exención de tasas y apoyo tecnológico |

El enunciado pide documentar las suposiciones si hay ambigüedades entre becas.

## Estructura

```text
es.uclm.esi.iso2.becas
├── Main                              monta las piezas y arranca
├── dominio
│   ├── TipoBeca                      enumerado con las cuatro becas y SIN_BECA
│   ├── Estudiante                    datos del estudiante; valida en el constructor
│   ├── EvaluadorBecas                interfaz: evaluar(Estudiante)
│   └── EvaluadorBecasEstandar        reglas de negocio y prioridad
├── excepciones
│   ├── EstudianteInvalidoException   excepción base; también renta nula
│   ├── NotaInvalidaException         nota fuera de [0, 10]
│   ├── DatoNegativoException         renta, distancia o hermanos no válidos
│   └── DiscapacidadInvalidaException discapacidad fuera de [0, 100]
└── ui
    ├── LectorConsola                 lee números del teclado
    ├── PantallaConsola               escribe en pantalla
    ├── ControladorBecas              une la interfaz con el dominio
    └── FinDeEntradaException         la entrada se ha agotado
```

El paquete `dominio` no depende de `ui`. La consola recibe sus flujos por constructor, así que se prueba sin teclado ni pantalla.

## Reglas y prioridad

Un estudiante puede cumplir varias becas a la vez. Se concede una sola, la primera que se cumpla en este orden:

| Orden | Resultado | Condición |
|---|---|---|
| 1 | `EXCELENCIA` | Nota ≥ 8,5 y renta < 30.000 |
| 2 | `RESIDENCIA` | 6,5 ≤ nota < 8,5, renta < 20.000 y distancia > 50 |
| 3 | `INCLUSION` | Discapacidad ≥ 33 y nota ≥ 5,0 |
| 4 | `FAMILIA_NUMEROSA` | Nota ≥ 5,0, renta < 15.000 y hermanos ≥ 3 |
| 5 | `SIN_BECA` | Ninguna de las anteriores |

## Decisiones de diseño

1. **Validación en el constructor.** Si existe un `Estudiante`, sus datos son correctos. La clase es inmutable.
2. **Una sola beca, por prioridad.** Las tres primeras añaden una ayuda a la exención de tasas. Familia Numerosa solo da la exención, por eso va la última.
3. **«Entre 6,5 y 8,4» es 6,5 ≤ nota < 8,5.** Así una nota de 8,45 no queda sin regla.
4. **Comparaciones literales.** Renta estrictamente menor, distancia estrictamente mayor, y nota, hermanos y discapacidad mayor o igual.
5. **Renta en `BigDecimal`**, para que los límites como 29.999,99 € sean exactos. Hay otro constructor que la recibe como `double`.
6. **Estudiante nulo.** `evaluar(null)` lanza `IllegalArgumentException`.
7. **Excepciones no comprobadas.** Todas las de validación heredan de `EstudianteInvalidoException`. También se rechazan NaN e infinito.

## Ejemplos

| Nota | Renta (€) | Distancia (km) | Discapacidad (%) | Hermanos | Resultado |
|---|---|---|---|---|---|
| 8,5 | 29.999,99 | 10 | 0 | 0 | `EXCELENCIA` |
| 8,5 | 30.000 | 10 | 0 | 0 | `SIN_BECA` |
| 7,0 | 19.999,99 | 51 | 0 | 1 | `RESIDENCIA` |
| 7,0 | 19.999,99 | 50 | 0 | 1 | `SIN_BECA` |
| 5,0 | 14.999,99 | 5 | 0 | 3 | `FAMILIA_NUMEROSA` |
| 5,0 | 45.000 | 2 | 33 | 0 | `INCLUSION` |
| 9,2 | 12.000 | 80 | 40 | 4 | `EXCELENCIA` (por prioridad) |
| 7,0 | 12.000 | 80 | 40 | 4 | `RESIDENCIA` (por prioridad) |
| 6,0 | 12.000 | 80 | 40 | 4 | `INCLUSION` (por prioridad) |

## Cómo compilarlo y ejecutarlo

Hace falta Java 17 o superior y Maven.

```bash
git clone https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2.git
cd ISO2-2026-GrupoB04-Testing-P2
git checkout develop
mvn clean package
java -jar target/ISO2-2026-GrupoB04-Testing-P2-1.0.0.jar
```

Ejemplo de ejecución:

```text
=== Asignación de becas universitarias ===
Nota media (0-10): 8,7
Renta familiar (EUR): 24500
Distancia al campus (km): 15
Grado de discapacidad (%): 0
Número de hermanos: 1
Beca asignada: Beca de Excelencia (exención total de tasas + dotación de 1.000 EUR)
¿Evaluar otro estudiante? (s/n): n
Fin del programa.
```
