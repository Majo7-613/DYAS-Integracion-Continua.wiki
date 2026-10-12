# Rama protegida

Ruleset `proteger-main` (Settings → Rules → Rulesets):

- Enforcement status: **Active**
- Target branches: **Include default branch**
- **Require a pull request before merging**
- **Require status checks to pass** → `Build, pruebas y cobertura`

![Ruleset proteger-main](images/ruleset.png)

**Prueba del bloqueo.** En la rama `prueba-rama-protegida` se cambió en `ConceptoTest` el resultado esperado para 5.0 a `Sobresaliente`. El pipeline falla con:

```text
[ERROR] ConceptoTest.asignaElConceptoSegunLaDefinitiva(double, String)[1] <<< FAILURE!
[ERROR] Tests run: 27, Failures: 1, Errors: 0, Skipped: 0
```

El Pull Request hacia `main` queda con el botón de *merge* bloqueado.

![PR bloqueado](images/pr-bloqueado.png)

![PR abierto con el check en rojo](images/pr-abierto-en-rojo.png)

El PR #1 muestra el check requerido `CI / Build, pruebas y cobertura` fallando y el botón *Merge pull request* deshabilitado.
