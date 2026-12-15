# Informe de testing

Resultados de las pruebas del Paso 3, hechas por la pareja 1 (Óscar Carrasco Ramírez y Carla Dacuña Fernández), rama `hotfix`, 04/12/2026.

**251 tests, 0 fallos. Cobertura: 100 % de instrucciones y de ramas**, por encima del 80 % exigido.

## Resultado de los tests (Surefire)

| Clase de test | Qué prueba | Tests | Fallos | Errores | Omitidos |
|---|---|---|---|---|---|
| `EvaluadorBecasEstandarTest` | Reglas de las becas (U2) | 192 | 0 | 0 | 0 |
| `EstudianteTest` | Validación de los datos (U1) | 33 | 0 | 0 | 0 |
| `TipoBecaTest` | Enumerado | 6 | 0 | 0 | 0 |
| `LectorConsolaTest` | Lectura por teclado | 12 | 0 | 0 | 0 |
| `PantallaConsolaTest` | Salida por pantalla | 4 | 0 | 0 | 0 |
| `ControladorBecasTest` | Flujo del programa | 3 | 0 | 0 | 0 |
| `MainTest` | Arranque | 1 | 0 | 0 | 0 |
| **Total** | | **251** | **0** | **0** | **0** |

## Cobertura (JaCoCo)

| Métrica | Cubierto | Total | Porcentaje |
| --- | --- | --- | --- |
| Instrucciones | 634 | 634 | 100 % |
| Ramas | 62 | 62 | 100 % |
| Líneas | 163 | 163 | 100 % |
| Complejidad ciclomática | 77 | 77 | 100 % |
| Métodos | 46 | 46 | 100 % |

**Por clase**

| Paquete | Clase | Instrucciones | Ramas | Líneas |
| --- | --- | --- | --- | --- |
| dominio | `Estudiante` | 224 de 224 (100 %) | 34 de 34 (100 %) | 50 de 50 (100 %) |
| dominio | `EvaluadorBecasEstandar` | 93 de 93 (100 %) | 24 de 24 (100 %) | 22 de 22 (100 %) |
| dominio | `TipoBeca` | 66 de 66 (100 %) | – | 13 de 13 (100 %) |
| ui | `ControladorBecas` | 82 de 82 (100 %) | 2 de 2 (100 %) | 25 de 25 (100 %) |
| ui | `FinDeEntradaException` | 4 de 4 (100 %) | – | 2 de 2 (100 %) |
| ui | `LectorConsola` | 92 de 92 (100 %) | 2 de 2 (100 %) | 27 de 27 (100 %) |
| ui | `PantallaConsola` | 29 de 29 (100 %) | – | 11 de 11 (100 %) |
| excepciones | `DatoNegativoException` | 7 de 7 (100 %) | – | 2 de 2 (100 %) |
| excepciones | `DiscapacidadInvalidaException` | 5 de 5 (100 %) | – | 2 de 2 (100 %) |
| excepciones | `EstudianteInvalidoException` | 4 de 4 (100 %) | – | 2 de 2 (100 %) |
| excepciones | `NotaInvalidaException` | 5 de 5 (100 %) | – | 2 de 2 (100 %) |
| raíz | `Main` | 23 de 23 (100 %) | – | 5 de 5 (100 %) |

Todas las clases están cubiertas al 100 %. Esto incluye las reglas de negocio de `EvaluadorBecasEstandar` y la validación de `Estudiante`.

La cobertura de ramas del 100 % no equivale a MC/DC completo: la condición «nota < 8,5» de Residencia no puede cambiar por sí sola el resultado, como se explica en el [Paso 2](Paso-2-Casos-de-prueba).

## Defectos encontrados

Ninguno. Todos los casos diseñados en el Paso 2 dan el resultado esperado.

## Informes completos

- [Carpeta del informe de JaCoCo](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2/tree/hotfix/informes/jacoco) y sus [datos en CSV](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2/blob/hotfix/informes/jacoco/jacoco.csv)
- [Carpeta del informe de Surefire](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2/tree/hotfix/informes/surefire)
- [Código de las pruebas](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2/tree/hotfix/src/test)

GitHub muestra los informes HTML como código. Para verlos como página, clona la rama `hotfix` y abre `informes/jacoco/index.html` e `informes/surefire/surefire.html` en el navegador.
