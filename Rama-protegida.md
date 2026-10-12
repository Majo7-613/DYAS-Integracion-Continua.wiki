# Rama protegida

Ruleset `proteger-main` (Settings → Rules → Rulesets):

- Enforcement status: **Active**
- Target branches: **Include default branch**
- **Require a pull request before merging**
- **Require status checks to pass** → `Build, pruebas y cobertura`

![captura ruleset](...)

**Prueba del bloqueo.** En la rama `prueba-rama-protegida` se cambió en `ConceptoTest` el resultado esperado para 5.0 a `Sobresaliente`. El pipeline falla con:

```text
[ERROR] ConceptoTest.asignaElConceptoSegunLaDefinitiva(double, String)[1] <<< FAILURE!
[ERROR] Tests run: 27, Failures: 1, Errors: 0, Skipped: 0
```

El Pull Request hacia `main` queda con el botón de *merge* bloqueado.

![captura PR bloqueado](...)
