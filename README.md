# Zygos

Tareas, hábitos, agenda, finanzas y salud en una sola app para Android. Sin cuentas, sin anuncios: lo que escribís queda en tu teléfono.

## Descargar

**[Descargar la última versión (APK)](https://github.com/Bruno028/zygos/releases/latest/download/zygos.apk)**

Todas las versiones están en [Releases](https://github.com/Bruno028/zygos/releases).

## Instalarla

1. Descargá el APK desde el teléfono.
2. Al abrirlo, Android te pide permitir apps de origen desconocido para el navegador. Activalo solo para esta instalación.
3. Si Play Protect dice que no reconoce la app (es nueva y no pasó por Google Play), tocá *Más detalles* → *Instalar de todos modos*, o aceptá que la analice.
4. Si ya tenías una versión anterior firmada con otra clave, hacé un respaldo desde Ajustes, desinstalala e instalá la nueva.

## Comprobar el archivo

Cada versión publica la huella SHA-256 del APK en sus notas. Para comprobarla:

```
sha256sum zygos.apk              # Linux
shasum -a 256 zygos.apk          # Mac
certutil -hashfile zygos.apk SHA256   # Windows
```

## Privacidad

Zygos no usa servidores propios, anuncios ni rastreadores. Pide solo notificaciones (para los recordatorios que actives) y huella (para desbloquear). El respaldo en Google Drive es opcional y va a tu propia cuenta.
