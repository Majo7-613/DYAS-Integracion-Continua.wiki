# Reflexión final

**¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?**

- *Compilación:* el código ni siquiera se puede construir (paso 3, `cannot find symbol`). Maven se detiene en `testCompile`, no se ejecuta ninguna prueba y no hay reporte de cobertura. Es la fase Red de TDD.
- *Pruebas fallidas:* el código compila, pero no se comporta como se espera (rama `prueba-rama-protegida`). Surefire indica qué prueba y qué caso fallaron.
- *Cobertura:* el código compila y todas las pruebas pasan, pero hay código que ninguna prueba ejecuta (paso 4: 0.75 < 0.80). No señala un error funcional sino **falta de verificación**: entró código sin pruebas.

**¿Qué garantiza y qué no garantiza un 80 % de cobertura?**

Garantiza que el 80 % de las líneas se **ejecutó** al menos una vez durante las pruebas, y que no puede entrar una cantidad grande de código sin probar. **No** garantiza que el comportamiento se haya **verificado**: una prueba que llama a `concepto(4.7)` sin ningún `assert` suma la misma cobertura. Tampoco garantiza que se hayan probado los valores límite (4.5 frente a 4.4), todas las ramas de una condición, ni el 20 % restante, que puede ser justo el código crítico. Por eso `ConceptoTest` prueba los valores frontera de cada rango. Las pruebas de mutación (por ejemplo, PIT) miden mejor la calidad de las aserciones.

**¿Por qué el umbral de cobertura se define en el `pom.xml` y no en el YAML?**

Porque así el umbral es parte del **build** y no del servidor de CI: `mvn verify` falla igual en la máquina del desarrollador que en GitHub Actions, el problema se detecta antes del push y no depende de la herramienta de CI (el mismo `pom.xml` sirve en GitLab CI sin cambios). Además queda versionado junto con el código.

**¿Qué tendríamos que agregarle a este pipeline para cumplir la entrega 3 del proyecto?**

- Ejecutar las pruebas de integración del Corte 2 dentro del pipeline (por ejemplo, con `maven-failsafe-plugin`) y un umbral de cobertura del dominio de al menos 70 %.
- Badge de estado en el README y un ruleset que además exija la aprobación de otro integrante.
- Construcción de la imagen **Docker** del proyecto.
- Escaneos de seguridad (**DevSecOps**): dependencias (SCA, p. ej. Dependabot u OWASP Dependency-Check), análisis estático (SAST, p. ej. CodeQL o SonarCloud) y escaneo de la imagen (p. ej. Trivy).
- **Despliegue continuo (CD)** después de un pipeline en verde en `main`.
- Mantener la caché de dependencias para que el pipeline tarde menos de 10 minutos.
