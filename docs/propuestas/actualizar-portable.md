# Propuesta: actualización automática de la versión portable

Estado: planteamiento (sin implementar) · Fecha: 2026-12-01

## Objetivo

Que la versión portable de Windows (`PulpLog-Portable-X.Y.Z-win.zip`) se actualice sola, como
la instalada: avisar, descargar, reemplazar sus archivos y reabrir, sin perder datos y pudiendo
volver atrás si algo falla.

## Situación actual

- La instalada usa `electron-updater` (NSIS) con `latest.yml`, el `.exe` y su `.blockmap`.
- La portable se detecta con `isInstalledEnvironment() === false` (`main.js`) y solo ofrece
  **Abrir GitHub Releases**: el usuario descarga y descomprime a mano.
- La consulta de versión ya usa `electron.net` (proxy y certificados del sistema) con respaldo
  por la redirección de `github.com/.../releases/latest` (5.0.1).

## Restricción principal

Windows bloquea los archivos en uso (`PulpLog.exe`, `resources\app.asar`, DLL). Mientras PulpLog
está abierto no puede sobrescribirse; el reemplazo lo hace un proceso aparte después de cerrar.

## Diseño

### 1. Detección y requisitos

- Carpeta de la app: `path.dirname(app.getPath("exe"))`.
- Antes de descargar se comprueba que la carpeta **padre** admite escritura (crear y borrar un
  archivo de prueba), porque se crean carpetas hermanas. Si no (Program Files, USB protegida,
  carpeta de red de solo lectura), se ofrece abrir la release como hoy y se explica el motivo.
- Solo Windows en la primera versión.

### 2. Descarga

- `PulpLog-Portable-X.Y.Z-win.zip` a `%TEMP%\PulpLog-update\`, con `electron.net`, progreso en
  la barra de tareas y en un aviso, y cancelación.
- Tamaño esperado tomado de la release; se aborta si no coincide.

### 3. Integridad

Se verifica **antes** de descomprimir:

- Se publica `portable.yml` en cada release con `version`, `file`, `size` y `sha512` del zip
  (mismo formato que `latest.yml`).
- Alternativa o comprobación adicional: el campo `digest` (sha256) que la API de GitHub devuelve
  para cada asset.
- Si no hay hash o no coincide: no se instala y queda en la bitácora interna.

### 4. Preparación

- Se descomprime en `<padre>\PulpLog.new\` y se comprueba que contiene `PulpLog.exe` y
  `resources\app.asar`, y que la versión de `package.json` dentro del asar es la esperada.
- Hasta aquí la instalación actual no se ha tocado; cualquier fallo solo borra `PulpLog.new`.

### 5. Reemplazo: el propio PulpLog hace de actualizador

Sin scripts externos: PowerShell suele estar restringido por directiva, y un `.ps1` o `.cmd`
solo sirve en Windows. El reemplazo lo hace **el `PulpLog.exe` de la versión nueva**, arrancado
en un modo especial sin ventanas:

```
PulpLog.new\PulpLog.exe --pulplog-apply-update=<json con rutas, PID y versiones>
```

Al inicio de `main.js`, antes del bloqueo de instancia única y de crear ventanas, si existe ese
argumento se ejecuta solo la rutina de reemplazo (Node puro: `fs`, `child_process`) y la app
termina con `app.exit()`. Es el mismo código en Windows, macOS y Linux, se prueba con los tests
de Node y no depende de que `ELECTRON_RUN_AS_NODE` esté habilitado (si en el futuro se
desactiva ese fuse por seguridad, esto sigue funcionando).

La versión antigua lanza ese proceso desacoplado (`spawn` con `detached`, `windowsHide`) y se
cierra. El actualizador:

1. Espera a que termine el PID de la versión antigua (máx. 60 s; si no, aborta sin tocar nada).
2. Renombra `PulpLog\` → `PulpLog.old\` (la antigua ya no está en uso; renombrar en el mismo
   volumen es atómico y reversible). Reintenta unos segundos si el antivirus retiene archivos.
3. **Copia** `PulpLog.new\` → `PulpLog\` (`fs.cp` recursivo). Se copia en lugar de renombrar
   porque el actualizador se ejecuta desde `PulpLog.new\` y Windows no deja renombrar una
   carpeta con un ejecutable en uso.
4. Copia desde `PulpLog.old\` lo que vive dentro de la carpeta portable: `logs\`.
5. Abre `PulpLog\PulpLog.exe --updated-from=<versión anterior>` y espera hasta 30 s el marcador
   de arranque estable (la guarda de sesión del arranque seguro).
6. Si no llega o falló un paso anterior, revierte: borra la `PulpLog\` parcial, renombra
   `PulpLog.old\` → `PulpLog\` y abre la versión anterior con un aviso.
7. Si arrancó bien, termina. La versión nueva, ya estable, borra `PulpLog.old\` y `PulpLog.new\`.

Si el proceso se interrumpe a mitad (corte de luz), al abrir cualquier versión se detecta
`PulpLog.old\` sin una `PulpLog\` completa y se restaura.

El nombre de la carpeta del usuario se respeta (no tiene por qué llamarse `PulpLog`).

En Linux con AppImage es más simple todavía: el archivo en uso sí puede reemplazarse, así que el
actualizador renombra el AppImage antiguo a `.old`, mueve el nuevo a su sitio y lo abre.

### 6. Datos

Settings, workspaces, conversaciones y bóveda están en `%APPDATA%\PulpLog`, fuera de la carpeta
portable: no se tocan. Solo `logs\` vive junto al ejecutable y se copia en el paso 5.

### 7. Interfaz

- Diálogo de versión nueva en la portable: **Descargar y reiniciar**, **Abrir release**, **Más tarde**,
  y la casilla de omitir versión que ya existe.
- Al reabrir: aviso «Actualizado de X a Y». Si se revirtió: «No se pudo actualizar; sigues en X»
  con el motivo y enlace a la bitácora.

## Riesgos

| Riesgo | Mitigación |
|---|---|
| Antivirus o SmartScreen bloquean el renombrado o el `.exe` nuevo | reintentos, reversión, mensaje claro; a medio plazo firmar el código |
| Directivas que bloquean scripts (PowerShell, `.cmd`) | no se usan: actualiza el propio `PulpLog.exe` |
| Corte de luz durante el reemplazo | al reabrir, si existe `PulpLog.old` sin una `PulpLog` completa, se restaura |
| Ruta con espacios o caracteres no ASCII | rutas en JSON como argumento, sin pasar por una shell |
| Un archivo `.exe` cualquiera invoca `--pulplog-apply-update` | el modo solo acepta rutas hermanas de su propia carpeta y un PID de PulpLog; las rutas se validan antes de tocar nada |
| Dos copias portables en carpetas distintas | cada una se actualiza a sí misma |

## Publicación

En `docs/RELEASE.md`, después de preparar los zips:

- generar `portable.yml` con el sha512 del zip portable y subirlo con los demás archivos;
- comprobar que su hash coincide con el zip publicado.

## Fuera de alcance

- macOS (`.dmg`) y Linux `.deb`: siguen con la release.
- AppImage: se puede actualizar reemplazando un solo archivo; sería una fase posterior.

## Fases

| Fase | Contenido | Dificultad |
|---|---|---|
| 1 | `portable.yml` en el release y en RELEASE.md | Baja |
| 2 | Descarga, verificación y preparación de `PulpLog.new` | Media |
| 3 | Modo actualizador en `main.js`, relanzado y reversión | Media-alta |
| 4 | Avisos tras actualizar o revertir, bitácora | Baja |
| 5 | AppImage (mismo actualizador) | Baja |

## Pruebas

- Portable en una carpeta con espacios y acentos: actualizar y comprobar datos y `logs\`.
- Hash incorrecto: no instala, la versión actual sigue intacta.
- Bloquear un archivo de la carpeta nueva (simular antivirus): revierte y abre la anterior.
- Matar el script a mitad del renombrado y reabrir: se recupera la carpeta.
- Carpeta de solo lectura: ofrece la release sin descargar.
