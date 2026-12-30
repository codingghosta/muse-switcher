<div align="center">

# Muse Switcher

**Cliente nativo ultraligero para macOS y Windows para Meta Muse ([muse.ai](https://muse.ai)) y Muse Code**

macOS 14+ Nativo (~4 MB · Swift 6 + WebKit) · Windows 10/11 Nativo (~4.5 MB · Rust + Tauri v2) · Android Nativo (~5 MB · Kotlin + Compose) · Cero Electron

<p>
  <a href="https://github.com/lucaisgrowing/muse-switcher/releases/latest"><img src="https://img.shields.io/github/v/release/lucaisgrowing/muse-switcher?style=flat-square&color=0058d6&label=Release" alt="Última versión" /></a>
  <a href="https://github.com/lucaisgrowing/muse-switcher/stargazers"><img src="https://img.shields.io/github/stars/lucaisgrowing/muse-switcher?style=flat-square&color=f59e0b" alt="Estrellas en GitHub" /></a>
  <a href="https://github.com/lucaisgrowing/muse-switcher/releases"><img src="https://img.shields.io/github/downloads/lucaisgrowing/muse-switcher/total?style=flat-square&color=10b981&label=Downloads" alt="Descargas" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748b?style=flat-square" alt="Licencia MIT" /></a>
  <a href="https://x.com/0xm0reyu"><img src="https://img.shields.io/badge/X-@0xm0reyu-111827?style=flat-square&logo=x&logoColor=white" alt="Seguir a @0xm0reyu en X" /></a>
</p>

<p>
  <a href="./README.md">English</a> ·
  <strong>Español</strong> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="https://museswitcher.org/">Sitio web</a> ·
  <a href="https://museswitcher.org/guide.html">Documentación</a> ·
  <a href="https://github.com/lucaisgrowing/muse-switcher/releases/latest">Descargar</a> ·
  <a href="https://x.com/0xm0reyu">X (@0xm0reyu)</a> ·
  <a href="https://museswitcher.org/sponsor.html">Patrocinio y Media Kit</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/showcase-en-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/showcase-en.png" />
  <img src="./docs/assets/showcase-en.png" alt="Muse Switcher — Cliente de escritorio multicuenta para macOS y Windows con Muse Relay móvil" width="100%" />
</picture>

</div>

---

## Resumen de funciones

| Área | Aspectos destacados |
| :--- | :--- |
| **Aislamiento de cuentas a nivel de SO** | Contenedores UUID dedicados por cuenta (`WKWebsiteDataStore` en macOS / `WebView2 Profile` en Windows), cambio instantáneo con `⌘1–9` / `Ctrl+1–9`, hibernación en reposo |
| **Proxies autenticados por cuenta** | Proxies HTTP / SOCKS5 dedicados y zonas horarias personalizadas; relay local integrado en Windows (`user:pass` + cadena opcional `?front=host:port`) con credenciales ocultas |
| **Proxy de cambio rápido para Muse Code** | Gestor seguro de `~/.config/muse/settings.json` con 7 preajustes + proxy loopback local (sin claves API en texto plano en disco, sin reiniciar terminal) |
| **Analítica de uso y tokens** | Deltas de cuota de Muse / turnos / tokens estimados + seguimiento exacto de tokens BYOK externos, gráfico de tendencia de 14 días y exportación CSV / JSON |
| **Compañero móvil (`Muse Relay`)** | PWA a pantalla completa sincronizada por código QR: historial de chat en vivo, selector con una mano, conexión directa LAN/Tailscale o relay `AES-256-GCM` E2EE por 4G/5G |
| **Bóveda compartida y relevo automático (`v1.9.1`)** | Copia diaria del espacio de trabajo por cuenta (`tasks` / `agents` / `skills` / `soul.md`) en Google Drive / iCloud / OneDrive o WebDAV, reglas de lectura entre cuentas y cadena de relevo ante agotamiento de cuota |
| **App nativa de Android (`v1.9.1`)** | Selector de contenedores WebView multiperfil en Kotlin + Jetpack Compose con sincronización `.musebackup` y WebDAV y aprobación automática |
| **Chat grupal multicuenta (`v1.9.0`)** | Modo Comandante + 4 plantillas de escenario, subida de imágenes y diagramas SVG Mermaid, exportación de imagen larga PNG 2x en 1 clic, debate autónomo multirronda, detención y cita |
| **Skills, plugins y sincronización** | Biblioteca `SKILL.md`, aprobación automática segura (incl. permisos completos de herramientas/red), sincronización cifrada `.musebackup` / WebDAV multiplataforma |

---

## Capacidades principales

### 1. Aislamiento multicuenta, proxies autenticados y relevo de contexto
- **Aislamiento real de contenedores**: Cookies, `localStorage` e `IndexedDB` permanecen estrictamente separados por cuenta; admite importación JSON / Netscape `cookies.txt` / cabecera HTTP `Cookie:`, etiquetas y fijado.
- **Proxies por cuenta (incl. Relay autenticado en Windows)**: Admite `http://`, `socks5://` y `socks5://user:pass@host:port` con prueba de latencia integrada y credenciales ocultas.
- **Sincronización de cuota y relevo**: Supervisa el uso del plan base, fechas de reinicio y cuota extra. Salta a **⚡ Mejor cuota** en un clic o usa **↪ Continuar** para llevar el contexto reciente a otra cuenta.

### 2. Selector de proveedores Muse Code y Proxy Loopback (`v1.8.0`)
- **Gestión segura de configuración**: Edita `~/.config/muse/settings.json` con copia automática `.muse-switcher.bak`, conservando claves como `mcp_servers` y restaurando valores de Meta en 1 clic.
- **7 preajustes integrados**: **Local Magpie** (`http://127.0.0.1:3425/v1`, `auth: none`), **OpenRouter**, **Gemini (OpenAI-Compat)**, **OpenAI / GPT**, **Claude (Compat Gateway)**, **DeepSeek** y **Custom Relay / Local**.
- **Proxy Loopback local (`127.0.0.1:18421/v1`)**: Mantiene las claves API fuera del disco, cambia de proveedor en vivo sin reexportar `META_API_KEY` y registra el consumo exacto de tokens.

### 3. Panel de analítica de uso y tokens (`v1.8.0`)
- Filtra por **Hoy / 7 días / 30 días / Todo el tiempo** con gráfico de 14 días y exportación a **CSV / JSON**.
- **Uso de Muse por cuenta**: Registra deltas de cuota oficial (`+X%`), turnos de conversación y tokens estimados (`≈`).
- **Uso externo BYOK**: Agrega peticiones y tokens de entrada/salida/totales por proveedor y modelo tanto en **Muse Code** como en **Chat grupal**.

### 4. Compañero móvil (`Muse Relay`)
Empareja tu iPhone o Android en 3 segundos mediante código QR sin conexión y añádelo a la pantalla de inicio:

| Modo | Ideal para | Configuración y seguridad |
| :--- | :--- | :--- |
| **LAN / Tailscale directo** | Wi-Fi de casa/oficina o Tailscale | Cero configuración — escanea QR · Directo local + token Bearer aleatorio |
| **Relay E2EE 4G/5G** | Acceso remoto en movilidad | Autoalojado gratis en 1 min [`relay-worker/`](./relay-worker/README.md) · `AES-256-GCM` E2EE de 256 bits, sin almacenamiento en servidor |

### 5. Chat grupal multicuenta (`v1.9.0`), `SKILL.md` y sincronización cifrada
- **Modo Comandante y 4 plantillas**: Combina cuentas aisladas de Muse, APIs compatibles con OpenAI y CLIs locales (Claude Code / Codex CLI) en **Despacho de Comandante** (Plan → Ejecución paralela → Síntesis final), Paralelo, Flujo de revisión o Relevo A2A.
- **Multimedia, Mermaid e imagen larga compartible**: Sube hasta 4 imágenes por mensaje, renderiza Markdown + diagramas **Mermaid** en SVG puro y exporta imágenes largas **PNG 2x Retina** (temas claro/oscuro + censura automática de correos y claves API).
- **`SKILL.md`, plugins y sincronización cifrada**: Importa/exporta archivos `SKILL.md`, autocompletado `/slash`, aprobación automática configurable y sincronización macOS ↔ Windows mediante `.musebackup` (`PBKDF2-SHA256` + `AES-256-GCM`) o WebDAV.

---

## Descarga y compilación

Descarga los instaladores desde **[GitHub Releases](https://github.com/lucaisgrowing/muse-switcher/releases/latest)**:

- **macOS 14+ (Apple Silicon)**: `Muse-Switcher-*-macOS-arm64.dmg`
  > Si Gatekeeper bloquea la app sin firmar en el primer inicio, ejecuta `xattr -cr "/Applications/Muse Switcher.app"` en Terminal.
- **Windows 10 / 11 (x64)**: `Muse-Switcher-*-Windows-x64-setup.exe`
  > Si aparece Windows SmartScreen, haz clic en **"Más información" → "Ejecutar de todas formas"**.
- **Android 8.0+ (APK)**: `Muse-Switcher-*-Android.apk`
  > Cliente nativo multicuenta basado en Android WebView Multi-Profile (se recomienda Chromium 119+) con sincronización `.musebackup` y WebDAV.

<details>
<summary>Compilar desde el código fuente y ejecutar pruebas</summary>

```bash
# macOS (macOS 14+, Swift 6, Node.js 20+)
npm install
npm run build:app   # Genera dist/Muse Switcher.app
npm start           # Compilar y ejecutar

# Windows (Rust stable, Node.js 20+)
npm install
npm run build:win   # Genera instalador NSIS

# Verificación de tipos y pruebas unitarias
npm run typecheck
npm test
```

</details>

---

## Licencia

Licencia MIT.
