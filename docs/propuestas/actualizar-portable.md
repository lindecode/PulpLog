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

### 5. Reemplazo (script externo)

PulpLog escribe un script de PowerShell en `%TEMP%\PulpLog-update\apply.ps1`, lo lanza
desacoplado (`spawn` con `detached`, `windowsHide`) y se cierra. El script:

1. Espera a que termine el PID de PulpLog (máx. 60 s; si no, aborta sin tocar nada).
2. Renombra `PulpLog\` → `PulpLog.old\` y `PulpLog.new\` → `PulpLog\`. Renombrar en el mismo
   volumen es atómico y reversible. Reintenta unos segundos si el antivirus retiene archivos.
3. Copia desde `PulpLog.old\` lo que vive dentro de la carpeta portable: `logs\` y cualquier
   archivo de usuario conocido.
4. Abre el nuevo `PulpLog.exe` con `--updated-from=<versión anterior>`.
5. Si en 30 s la nueva versión no confirma que arrancó (archivo marcador que escribe al estar
   estable, reutilizando la guarda de sesión del arranque seguro), revierte: vuelve a renombrar
   las carpetas y abre la versión anterior con un aviso.
6. Si arrancó bien, borra `PulpLog.old\` y los temporales.

El nombre de la carpeta del usuario se respeta (no tiene por qué llamarse `PulpLog`).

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
| PowerShell restringido por directiva | lanzar con `-ExecutionPolicy Bypass -NoProfile`; si falla, script `.cmd` equivalente |
| Corte de luz durante el renombrado | el script es idempotente: al reabrir, si existe `PulpLog.old` sin `PulpLog`, se restaura |
| Ruta con espacios o caracteres no ASCII | rutas pasadas como argumentos, nunca interpoladas en el script |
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
| 3 | Script de reemplazo, relanzado y reversión | Media-alta |
| 4 | Avisos tras actualizar o revertir, bitácora | Baja |
| 5 | AppImage | Media |

## Pruebas

- Portable en una carpeta con espacios y acentos: actualizar y comprobar datos y `logs\`.
- Hash incorrecto: no instala, la versión actual sigue intacta.
- Bloquear un archivo de la carpeta nueva (simular antivirus): revierte y abre la anterior.
- Matar el script a mitad del renombrado y reabrir: se recupera la carpeta.
- Carpeta de solo lectura: ofrece la release sin descargar.
