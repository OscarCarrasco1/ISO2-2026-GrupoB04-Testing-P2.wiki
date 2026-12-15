# Paso 3: pruebas JUnit

**Hecho por la pareja 1:** Óscar Carrasco Ramírez y Carla Dacuña Fernández. Código en la rama [`hotfix`](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2/tree/hotfix/src/test/java/es/uclm/esi/iso2/becas).

## Herramientas

| Herramienta | Versión | Para qué |
|---|---|---|
| JUnit Jupiter | 5.10.2 | Tests y tests parametrizados |
| Maven Surefire | 3.2.5 | Ejecución e informe de los tests |
| JaCoCo | 0.8.12 | Medida de la cobertura |
| Java | 17 | Versión de compilación |

## Qué test implementa cada caso

| Clase de test | Método | Casos del PDF | Tests |
|---|---|---|---|
| `EvaluadorBecasEstandarTest` | `eachUse` | EU01 a EU13 | 13 |
| `EvaluadorBecasEstandarTest` | `estudianteNulo` | EU34, DC01 y MC25 | 1 |
| `EvaluadorBecasEstandarTest` | `pairwiseClasesValidas` | PW01 a PW16 | 16 |
| `EvaluadorBecasEstandarTest` | `pairwiseCompletoCsv` | PC001 a PC143 | 143 |
| `EvaluadorBecasEstandarTest` | `coberturaDecisiones` | DC02 a DC06 | 5 |
| `EvaluadorBecasEstandarTest` | `coberturaMcdc` | MC01 a MC14 | 14 |
| `EstudianteTest` | `eachUseNotaInvalida` | EU14 a EU18 | 5 |
| `EstudianteTest` | `eachUseRentaInvalidaDouble` | EU19 a EU22 | 4 |
| `EstudianteTest` | `eu23RentaNula` | EU23 | 1 |
| `EstudianteTest` | `eachUseDistanciaInvalida` | EU24 a EU27 | 4 |
| `EstudianteTest` | `eachUseDiscapacidadInvalida` | EU28 a EU31 | 4 |
| `EstudianteTest` | `eachUseHermanosInvalidos` | EU32 y EU33 | 2 |
| `EstudianteTest` | `dc07Mc15…` a `dc13Mc24…`, `mc16…`, `mc20…` y `mc22…` | DC07 a DC13 y MC15 a MC24 | 10 |
| `EstudianteTest` | `estudianteValidoGuardaDatos`, `equalsYHashCode`, `toStringContieneDatos` | Comprobaciones adicionales | 3 |
| `TipoBecaTest` | `formatoDeCadaTipo`, `valoresEsperados` | Comprobaciones adicionales | 6 |
| `LectorConsolaTest` | Seis métodos | Lectura de datos por teclado | 12 |
| `PantallaConsolaTest` | Cuatro métodos | Mensajes por pantalla | 4 |
| `ControladorBecasTest` | Tres métodos | Flujo completo del programa | 3 |
| `MainTest` | `arrancaEvaluaYTermina` | Arranque del programa | 1 |
| **Total** | | | **251** |

Los apartados 5 a 8 del ejercicio quedan así:

| Apartado | Dónde se comprueba |
|---|---|
| 5. Combinatoria | Es un cálculo (207.361 casos); no se implementan todos |
| 6. Each use | EU01 a EU34 |
| 7. Pairwise | PW01 a PW16 y PC001 a PC143 |
| 8. Decisiones | DC01 a DC13 |
| 9. MC/DC (adicional) | MC01 a MC25 |

## Cómo están hechos

- Los casos son filas de un `@CsvSource`, con el identificador del PDF en el nombre del test.
- Los 143 casos del anexo se leen del CSV con `@CsvFileSource`, sin copiarlos en el código.
- Las excepciones se comprueban con `assertThrows`.
- El teclado y la pantalla se simulan con flujos en memoria.

```java
@ParameterizedTest(name = "{0}: nota={1}, renta={2}, dist={3}, disc={4}, herm={5} -> {6}")
@DisplayName("Cobertura de decisiones (DC02-DC06)")
@CsvSource({
    "DC02, 9.25, 7500,  25,  15, 1, EXCELENCIA",
    "DC03, 7.5,  17500, 120, 15, 1, RESIDENCIA",
    "DC04, 5.75, 45000, 25,  65, 1, INCLUSION",
    "DC05, 5.75, 7500,  25,  15, 5, FAMILIA_NUMEROSA",
    "DC06, 2.5,  7500,  25,  15, 1, SIN_BECA"
})
void coberturaDecisiones(String caso, double nota, double renta, double distancia,
                         int discapacidad, int hermanos, TipoBeca esperado) {
    comprobarDouble(nota, renta, distancia, discapacidad, hermanos, esperado);
}
```

## Cómo ejecutarlas

```bash
git clone https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2.git
cd ISO2-2026-GrupoB04-Testing-P2
git checkout hotfix
mvn clean test surefire-report:report-only
```

- Informe de JaCoCo: `target/site/jacoco/index.html`
- Informe de Surefire: `target/reports/surefire.html`

Con Java 25, JaCoCo 0.8.12 muestra avisos al instrumentar clases del propio JDK. Los tests pasan y la cobertura es la misma.
