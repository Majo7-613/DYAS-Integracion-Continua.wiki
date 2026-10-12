# El pipeline (`.github/workflows/ci.yml`)

| Bloque | Explicación |
|---|---|
| `on: push` | Corre en cada push a **cualquier** rama, así cada integrante recibe retroalimentación aunque todavía no haya abierto un PR. |
| `on: pull_request: branches: [main]` | Corre en cada PR hacia `main`; su resultado es el *status check* que exige el ruleset. |
| `workflow_dispatch` | Permite lanzarlo manualmente desde la pestaña Actions (útil para re-ejecutar sin hacer commits). |
| `permissions: contents: read` | Mínimo privilegio: el token del pipeline solo puede leer el código. Si una dependencia o una action estuviera comprometida, no podría escribir en el repositorio. |
| Job `build-y-pruebas` (`name: Build, pruebas y cobertura`) | Un único job. Su `name` es el nombre del check que aparece en los PR y que se selecciona en el ruleset. |
| `runs-on: ubuntu-latest` | Máquina virtual nueva y limpia en cada ejecución: si el build pasa ahí, no depende de nada instalado "a mano" en el equipo de alguien. |
| `actions/checkout@v7` | Descarga el código exacto del commit que disparó el pipeline. |
| `actions/setup-java@v6` (temurin 17, `cache: maven`) | Instala el JDK 17 (el que exige `maven.compiler.release` en el `pom.xml`) y guarda `~/.m2` en caché con una clave basada en el `pom.xml`, para no descargar las dependencias en cada corrida. |
| `mvn -B verify` | Compila, ejecuta las pruebas (Surefire), genera el reporte de JaCoCo y ejecuta `jacoco:check`. Si falla la compilación, una prueba o el umbral, el comando termina con código ≠ 0 y el pipeline queda en rojo. `-B` = modo batch (log sin colores ni barras de progreso). |
| `Resumen de cobertura` (`if: always()`) | Lee `target/site/jacoco/jacoco.csv`, suma las líneas cubiertas y perdidas y escribe el porcentaje en `$GITHUB_STEP_SUMMARY` (el resumen de la ejecución). Si no hay CSV (por ejemplo, falló la compilación), lo indica. |
| `actions/upload-artifact@v7` (`if: always()`) | Publica `target/surefire-reports/` y `target/site/jacoco/` como el artefacto `reportes`, **incluso si el build falló**, para poder revisar la causa. |

El umbral (`jacoco.cobertura.minima = 0.80`) vive en el `pom.xml`, no en el YAML: `mvn verify` da el mismo resultado en la máquina local y en el runner.
