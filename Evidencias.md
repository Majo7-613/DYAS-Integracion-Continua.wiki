# Evidencias

Historial de ejecuciones en la pestaña Actions (cada commit del taller se subió por separado, así que cada uno tiene su propia ejecución):

![Ejecuciones en Actions](images/ejecuciones-actions.png)

## Paso 2 – Primer pipeline en verde

Commit `Primer pipeline: agrega integrantes del equipo`.

## Paso 3 – TDD: Red → Green

**Red** – commit `Red: prueba de la nota necesaria en el tercer corte (sin implementación)`.
Falla el paso *Compilar, probar y verificar cobertura*, en la fase `testCompile`:

```text
[ERROR] COMPILATION ERROR :
[ERROR] .../NotaNecesariaTest.java:[22,43] cannot find symbol
[ERROR] .../NotaNecesariaTest.java:[27,68] cannot find symbol
[INFO] BUILD FAILURE
```

No se ejecutó ninguna prueba porque el método `notaNecesariaTercerCorte` todavía no existe. El resumen de la ejecución indica que no se generó reporte de cobertura.

**Green** – commit `Green: implementa notaNecesariaTercerCorte`. La nota necesaria se calcula con `BigDecimal` como `(3.0 − 0.3·c1 − 0.3·c2) / 0.4`, redondeada hacia arriba (`RoundingMode.CEILING`) a una décima; si supera 5.0 lanza `IllegalStateException` y nunca devuelve menos de 0.0. Además se agregó una prueba de validación de rangos.

```text
Tests run: 18, Failures: 0, Errors: 0, Skipped: 0
All coverage checks have been met.
BUILD SUCCESS
```

## Paso 4 – Rojo por cobertura

Commit `Agrega concepto() sin pruebas (rojo por cobertura)`. Todas las pruebas pasan, pero:

```text
Tests run: 18, Failures: 0, Errors: 0, Skipped: 0
Rule violated for bundle calculadora-notas: lines covered ratio is 0.75, but expected minimum is 0.80
BUILD FAILURE
```

Commit `Agrega pruebas de concepto() y recupera la cobertura`: `ConceptoTest` prueba cada concepto **en sus valores límite** (4.5/4.4, 4.0/3.9, 3.0/2.9) y el rechazo de valores fuera de rango.

```text
Tests run: 27, Failures: 0, Errors: 0, Skipped: 0
All coverage checks have been met.
BUILD SUCCESS
```

