# Stickertok — código fuente GPL-3.0 del cliente de envío con sonido

Stickertok (app Android, `com.stickertok`) incluye la biblioteca nativa `libstickersender.so`, el cliente que envía
stickers con sonido al grupo propio del usuario. Ese programa usa `go.mau.fi/libsignal` (GPL-3.0), así que se
distribuye bajo **GPL-3.0, sin garantía**. Aquí se publica su código fuente correspondiente (GPL-3.0 §6).

El resto de la app no forma parte de este programa ni de este repositorio.

## Descargas
Cada [release](https://github.com/juandmurillo/stickertok-gpl-source/releases) contiene un ZIP
`stickersender-source-<12 primeros caracteres del SHA-256>.zip` con:

- `android/`: el programa (`main.go` y auxiliares) y los scripts de compilación.
- `third_party/whatsmeow/`: copia modificada de `go.mau.fi/whatsmeow` (MPL-2.0); cambios en `PATCHES.md`.
- `vendor/`: todas las dependencias, con sus licencias (`vendor/**/LICENSE*`).
- `go.mod`, `go.sum` y `BUILD.txt` (SHA-256 del binario, versión de Go, NDK y orden exacta de compilación).

| Versión de la app | SHA-256 de `libstickersender.so` (arm64-v8a) | ZIP |
|---|---|---|
| 0.1.0 (versionCode 1) | `3f8b0adee768cd46737268ebed87f5339f74206b296f0bdc231151b6a6fe4df1` | `stickersender-source-3f8b0adee768.zip` |

## Aviso
Stickertok no está afiliada a WhatsApp, Meta ni TikTok. El cliente usa un protocolo no oficial; los riesgos están
explicados dentro de la app y en sus términos.
