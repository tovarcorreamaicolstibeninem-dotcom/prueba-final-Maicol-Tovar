cat << 'EOF' > RESPUESTAS.md
# Respuestas de la prueba final

## a. Diferencia entre fork, clone y rama
- **Fork:** Es crear una copia de un repositorio ajeno en tu cuenta de GitHub para trabajar libremente sin alterar el proyecto original de inmediato.
- **Clone:** Es descargar una copia completa de un repositorio (con su historial) desde GitHub hacia tu equipo local.
- **Rama (branch):** Es una línea de desarrollo separada dentro del mismo repositorio para probar cambios o funciones sin afectar `main` hasta fusionarlos.

## b. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?
- **`git revert`:** Cuando ya subiste un commit a un repositorio compartido o remoto y quieres deshacerlo de forma segura creando un nuevo commit inverso sin reescribir el historial público.
- **`git reset --soft`:** Cuando quieres mover el puntero de commits hacia atrás en local pero manteniendo los cambios listos en el área de preparación (*staging*) para rehacer o ajustar el commit.

## c. Versionado semántico desde la versión `1.2.0`
- Si se agrega una **funcionalidad**, sigue la versión **`1.3.0`** (sube *minor* y reinicia *patch* a `0`).
- Si se corrige un **error**, sigue la versión **`1.2.1`** (sube *patch*).

## d. ¿Para qué sirve un Pull Request y por qué debe revisarlo otra persona?
- Un **Pull Request** sirve para proponer, revisar y discutir cambios de una rama antes de integrarlos a `main`.
- Debe revisarlo otra persona para detectar fallos, asegurar calidad y legibilidad, validar requisitos y compartir conocimiento del proyecto.

## e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?
- No se deben subir credenciales, contraseñas, claves o archivos `.env`, archivos temporales o de caché, carpetas de dependencias/compilación (`node_modules`, `vendor`, builds) ni datos sensibles.
- Se evita agregando esos patrones al archivo **`.gitignore`** y verificando los cambios antes de hacer commit.
EOF