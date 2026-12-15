# AGENTS.md — block_bloquecero

Guía corta para agentes (y personas) que trabajan en este plugin. CLAUDE.md apunta aquí.

## Qué es
Bloque «bloque cero» de UDIMA: guía docente, profesorado, sesiones en directo, bibliografía y diagrama de Gantt del curso.

## Dónde vive
- Repo standalone en `~/moodles/plugins/block_bloquecero` (GitHub SergioComeron/moodle-block-bloquecero).
- Enlazado por symlink en `stable_405/moodle/blocks/bloquecero` y `stable_502/moodle/public/blocks/bloquecero`.
- En Moodle 5.x el código va bajo `public/` y `admin/cli` sigue en la raíz.
- Por el symlink, los endpoints web cargan `config.php` con `require_once(dirname($_SERVER['SCRIPT_FILENAME'], 3) . '/config.php');` (no con `__DIR__` ni `../../config.php`).

## Ramas
- Ramas de trabajo → PR hacia `dev`. `dev` → `master` para releases (`master` es la rama por defecto).
- Tras una release, sincronizar `dev` con `master`.

## Lint
```bash
cd ~/moodles/plugins/block_bloquecero
composer install                         # si falta vendor/
vendor/bin/phpcs --standard=phpcs.xml
vendor/bin/phpcbf --standard=phpcs.xml   # autocorrección
```

## Tests
PHPUnit en `tests/` (7 ficheros). Sin `phpunit.xml` propio a propósito: rompía moodle-plugin-ci.

```bash
# Moodle 5.2 (el init está bajo public/)
cd ~/moodles/stable_502/moodle
php public/admin/tool/phpunit/cli/init.php     # solo si cambia version.php o no aparece la testsuite
vendor/bin/phpunit --testsuite block_bloquecero_testsuite
# Moodle 4.5
cd ~/moodles/stable_405/moodle
php admin/tool/phpunit/cli/init.php
vendor/bin/phpunit --testsuite block_bloquecero_testsuite
```

Hook pre-push (`bash scripts/install-hooks.sh`): phpcs obligatorio y PHPUnit si encuentra un Moodle con PHPUnit (override de la raíz con variable de entorno, ver `scripts/pre-push`). En push a `master` el hook sube la versión.

Purgar cachés tras cambiar cadenas, plantillas o callbacks: `php admin/cli/purge_caches.php` (en la raíz del Moodle).

## Compilar
No hay AMD.

## Probar en un Moodle y sacar la prueba
- Moodle local: `~/moodles/stable_502/moodle` (5.2, como producción) y `~/moodles/stable_405/moodle` (4.5).
- Los despliegues en los Moodle de pruebas compartidos los hace Sergio; los agentes no entran en servidores.
- **Cada PR lleva una prueba visible** en el apartado «Prueba» de la plantilla: la salida de PHPUnit (y de Behat si lo hay) y, si cambia la interfaz, una captura del Moodle de pruebas con el antes y el después. Que los tests pasen no basta.

## CI
`ci.yml`: push y PR hacia `dev` y `master`. Sintaxis PHP, estilo (moodle-cs) y PHPUnit en 4.5 (PHP 8.2 y 8.3) y 5.2 (8.3). `auto-release.yml` y `release.yml` no se tocan.

## Qué no se toca
- Todo va por PR hacia la rama de trabajo, con el CI en verde. Nada de merge ni push directo a `dev`, `main` o `master` sin el OK de Sergio.
- No subir `$plugin->version`, ni crear tags o releases, sin el OK de Sergio (dispara el upgrade y los workflows de release).
- Nada de servidores ni producción.
- Sin `Co-Authored-By` en los commits.
- No versionar un `phpunit.xml` propio si el repo no lo tiene ya (moodle-plugin-ci genera el suyo).

## Notas que no se deducen del código
- `block_bloquecero.php` tiene un `phpcs:disable` de longitud de línea que cubre casi todo `get_content()`: pendiente de acotarlo o de sacar el HTML a plantillas. No copiar ese patrón.
