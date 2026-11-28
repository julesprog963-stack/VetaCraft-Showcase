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

Grabaciones reales del funcionamiento de VetaCraft y Cizar:

| Demostración | Descripción | Vídeo |
| --- | --- | --- |
| **Cocina lineal con Cizar** | Generación asistida por IA de una cocina completa editable | [Ver vídeo (1.6 MB)](media/videos/01-cocina-lineal-cizar.mp4) |
| **Mesa de póker con Cizar** | Geometría compleja con curvas y ajustes guiados | [Ver vídeo (1.6 MB)](media/videos/02-mesa-poker-cizar.mp4) |
| **Banco de jardín con corrección** | Borrador inicial y refinamiento paso a paso | [Ver vídeo (1.5 MB)](media/videos/03-banco-jardin-cizar.mp4) |
| **Cocina Alba 300 desde cero** | Flujo guiado completo para una cocina de 300 cm | [Ver vídeo (2.7 MB)](media/videos/04-cocina-alba-desde-cero.mp4) |
| **Cocina manual desde cero** | Modelado manual pieza por pieza sin IA | [Ver vídeo (5.4 MB)](media/videos/05-cocina-manual-desde-cero.mp4) |

---

## Plataformas y arquitectura

VetaCraft comparte un mismo núcleo de editor 3D (React + Three.js + TypeScript) adaptado a tres entornos:

| Plataforma | Acceso | Almacenamiento y Cizar |
| --- | --- | --- |
| **Web** | [veta-craft.vercel.app](https://veta-craft.vercel.app/) | Cuentas y proyectos en Supabase; Cizar con clave personal de Gemini cifrada en servidor. |
| **Android** | APK instalable desde la landing | Capacitor + almacenamiento nativo protegido; edición y réplica de muebles desde el teléfono. |
| **PC local** | Instalador de escritorio en preparación | SQLite local; Cizar con **ChatGPT (OAuth)** y **Servidores API compatibles con OpenAI** (OmniRoute, Ollama, gateways locales). |

---

## Proyecciones futuras

1. **Instalador de escritorio para PC (Windows / Linux):** empaquetar la versión local como aplicación instalable de un clic sin requerir terminal ni distribuir código fuente.
2. **Android con servidores API privados (Tailscale / LAN / HTTPS):** extender el plugin nativo de Android para conectar servidores propios desde datos móviles en casa del cliente y replicar muebles con fotos en campo.
3. **Web con proveedores OpenAI-compatibles:** permitir elegir en la versión web entre Gemini o endpoints HTTPS públicos compatibles con OpenAI (cifrados en Supabase y con protección anti-SSRF).
4. **Validación geométrica ampliada para borradores de IA:** reforzar las comprobaciones automáticas de alineación y caja envolvente antes de entregar cada borrador.

---

## Licencia

Copyright © 2026 `julesprog963-stack`. **Todos los derechos reservados.** Ver [LICENSE](LICENSE).
