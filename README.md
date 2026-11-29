# VetaCraft — Presentación del Proyecto

**Editor 3D de mobiliario asistido por IA para carpintería (PC, Web y Android).**

> **Demo en vivo:** [https://veta-craft.vercel.app/](https://veta-craft.vercel.app/)
>
> *Este repositorio es únicamente demostrativo (capturas, vídeos y documentación). El código fuente de VetaCraft se mantiene en un repositorio privado bajo licencia propietaria.*

| VetaCraft en PC | VetaCraft en Android |
| :---: | :---: |
| ![VetaCraft en PC](media/images/replica-pc.png) | ![VetaCraft en Android](media/images/replica-android.png) |

---

## ¿Qué es VetaCraft?

VetaCraft es una herramienta de diseño 3D enfocada en carpintería y fabricación de muebles:

- **Modelado preciso en milímetros:** tableros, curvas, redondeos, perforaciones pasantes y ciegas, ranuras, muescas y conjuntos editables.
- **Herrajes y simulación de movimiento:** instalación de bisagras, correderas y tiradores con animación de apertura y **detección de choques y holguras**.
- **Preparación para taller:** despiece automático, planos acotados por pieza, dirección de veta, cantos, distribución de cortes en lámina y exportación a **CSV / PDF / STL / OBJ**.
- **Cizar (asistente de diseño con IA):**
  - Convierte ideas escritas o **fotos de referencia** en un plan estructurado y un borrador 3D validado geométricamente antes de aplicarse.
  - Propone acciones editables con confirmación paso a paso y deshacer completo.
  - Incluye **revisión visual** (compara vistas renderizadas del borrador contra la foto original) y **herramientas paramétricas aprendidas** reutilizables a escala.
  - En PC local soporta **ChatGPT (OAuth)** y **Servidores API compatibles con OpenAI** (como OmniRoute, Ollama o gateways locales) con filtro por proveedor.

---

## Galería de proyectos reales

Capturas directas del editor (diseño manual, generación asistida con Cizar y réplicas desde foto):

| Cocina lineal con Cizar | Mesa de póker doble pedestal | Alacenas suspendidas |
| :---: | :---: | :---: |
| ![Cocina lineal](media/images/cocina-cizar.png) | ![Mesa de póker](media/images/mesa-poker.png) | ![Alacenas](media/images/alacenas.png) |

| Cocina Alba 300 desde cero | Escritorio con revisión visual | Futbolito como herramienta reutilizable |
| :---: | :---: | :---: |
| ![Cocina Alba 300](media/images/cocina-alba.png) | ![Escritorio](media/images/escritorio.png) | ![Futbolito](media/images/futbolito.png) |

---

## Vídeos demostrativos

Haz clic en cualquier miniatura para ver la grabación real en YouTube:

| Cocina lineal con Cizar | Mesa de póker con Cizar | Banco de jardín con Cizar |
| :---: | :---: | :---: |
| [![▶ Cocina lineal con Cizar](https://img.youtube.com/vi/1X-A5eVBNQ4/hqdefault.jpg)](https://youtu.be/1X-A5eVBNQ4) | [![▶ Mesa de póker con Cizar](https://img.youtube.com/vi/mtXaS3KsvoA/hqdefault.jpg)](https://youtu.be/mtXaS3KsvoA) | [![▶ Banco de jardín con Cizar](https://img.youtube.com/vi/y-w4qc5uDyA/hqdefault.jpg)](https://youtu.be/y-w4qc5uDyA) |
| [▶ Ver en YouTube](https://youtu.be/1X-A5eVBNQ4) · Generación asistida de una cocina editable | [▶ Ver en YouTube](https://youtu.be/mtXaS3KsvoA) · Geometría compleja con curvas y ajustes | [▶ Ver en YouTube](https://youtu.be/y-w4qc5uDyA) · Borrador inicial y refinamiento guiado |

| Cocina Alba 300 desde cero | Cocina manual desde cero |
| :---: | :---: |
| [![▶ Cocina Alba 300 desde cero](https://img.youtube.com/vi/-CQeow-SVf4/hqdefault.jpg)](https://youtu.be/-CQeow-SVf4) | [![▶ Cocina manual desde cero](https://img.youtube.com/vi/0oTA19y4aQA/hqdefault.jpg)](https://youtu.be/0oTA19y4aQA) |
| [▶ Ver en YouTube](https://youtu.be/-CQeow-SVf4) · Flujo guiado completo para cocina de 300 cm | [▶ Ver en YouTube](https://youtu.be/0oTA19y4aQA) · Modelado manual pieza por pieza sin IA |

---

## Plataformas y arquitectura

VetaCraft comparte un mismo núcleo de editor 3D (React + Three.js + TypeScript) adaptado a tres entornos:

| Plataforma | Acceso | Almacenamiento y Cizar |
| --- | --- | --- |
| **PC escritorio (v0.2.0)** | [Release v0.2.0](https://github.com/julesprog963-stack/VetaCraft-Showcase/releases/tag/v0.2.0) ([Windows `.exe`](https://github.com/julesprog963-stack/VetaCraft-Showcase/releases/download/v0.2.0/VetaCraft-0.2.0-win-x64.exe) · [Linux `.AppImage`](https://github.com/julesprog963-stack/VetaCraft-Showcase/releases/download/v0.2.0/VetaCraft-0.2.0-linux-x86_64.AppImage) · [Linux `.deb`](https://github.com/julesprog963-stack/VetaCraft-Showcase/releases/download/v0.2.0/VetaCraft-0.2.0-linux-amd64.deb) · [macOS `.dmg`](https://github.com/julesprog963-stack/VetaCraft-Showcase/releases/download/v0.2.0/VetaCraft-0.2.0-mac-arm64.dmg)) | App empaquetada sin código fuente; SQLite local, **ChatGPT (OAuth)**, **Servidores API OpenAI-compatibles** y **Continuidad por QR con Android**. |
| **Web** | [veta-craft.vercel.app](https://veta-craft.vercel.app/) | Cuentas y proyectos en Supabase; Cizar con **Gemini** o **Servidor API (HTTPS)** cifrado + **Continuidad en la nube con Android**. |
| **Android (v0.2.0)** | [APK v0.2.0](https://github.com/julesprog963-stack/VetaCraft-Showcase/releases/download/v0.2.0/VetaCraft-0.2.0-android.apk) | Capacitor + **Regla Virtual AR (ARCore)** con capturas multi-foto para Cizar, **Servidores API (LAN/Tailscale/HTTPS)** y sincronización con PC/Web. |

---

## Proyecciones futuras

1. **Instalador de escritorio para PC (Windows / Linux):** empaquetar la versión local como aplicación instalable de un clic sin requerir terminal ni distribuir código fuente.
2. **Android con servidores API privados (Tailscale / LAN / HTTPS):** extender el plugin nativo de Android para conectar servidores propios desde datos móviles en casa del cliente y replicar muebles con fotos en campo.
3. **Web con proveedores OpenAI-compatibles:** permitir elegir en la versión web entre Gemini o endpoints HTTPS públicos compatibles con OpenAI (cifrados en Supabase y con protección anti-SSRF).
4. **Validación geométrica ampliada para borradores de IA:** reforzar las comprobaciones automáticas de alineación y caja envolvente antes de entregar cada borrador.

---

## Licencia

Copyright © 2026 `julesprog963-stack`. **Todos los derechos reservados.** Ver [LICENSE](LICENSE).
