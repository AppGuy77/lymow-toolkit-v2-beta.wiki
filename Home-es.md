🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Wiki de Lymow Toolkit v2 Beta

Un panel complementario gratuito para el robot cortacésped **Lymow One**. Lo ejecutas en tu propio
ordenador, inicias sesión con **tu propia cuenta de Lymow** y controla tu robot real — y además
hace un montón de cosas que la aplicación oficial no puede: un programador de verdad, un calendario con el
historial de cortes, un mapa de frescura por zona, mapas de calor de RTK y del enlace de radio, y protecciones de
seguridad que pausan y recuperan el robot por sí solas.

> **Proyecto comunitario independiente — no está afiliado a Lymow ni respaldado o soportado por Lymow.**
> «Lymow» y «Lymow One» se usan únicamente para describir con qué funciona.

> **🧪 Esta es la BETA v2 — modo flota.** Recomendada por ahora a quienes tienen **dos o más cortacéspedes**. Lea
> primero **[Beta](Beta-es)**: qué cambia en su equipo, cómo volver atrás, cómo informar de un problema. El Toolkit
> estable está en https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Descargar la última beta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Antes de empezar

Este software controla una **máquina real con cuchillas giratorias** y se proporciona **sin ninguna
garantía**. Lee **[Seguridad y aviso legal](Safety-and-Disclaimer-es)** — es breve.

---

## Ponlo en marcha en 5 minutos

1. **Instálalo** — elige tu plataforma más abajo.
2. **Abre el panel** en un navegador, normalmente en `http://localhost:8787` (o en
   `http://<IP-de-ese-ordenador>:8787` desde el móvil).
3. **Establece una contraseña para el panel** y luego **inicia sesión con tu cuenta de Lymow** — el mismo correo y
   contraseña (o cuenta de Google) que usas en la aplicación oficial de Lymow.
4. **Déjalo en ejecución.** La programación, las protecciones de seguridad y la captura del historial se ejecutan *desde tu
   ordenador*. La pestaña del navegador **no** tiene que quedarse abierta — pero el programa sí tiene que estar
   en ejecución. Todos los instaladores pueden configurarlo como un servicio en segundo plano siempre activo.

Guía completa: **[Primer arranque e inicio de sesión](First-Run-and-Sign-In-es)**

---

## Guías de instalación

| Plataforma | Guía | Qué descargas |
|---|---|---|
| 🪟 **Windows 10/11** | **[Instalar en Windows](Install-Windows-es)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel o Apple Silicon) | **[Instalar en macOS](Install-macOS-es)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Instalar en Linux](Install-Linux-es)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (cualquier SO, NAS, Pi) | **[Instalar con Docker](Install-Docker-es)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Instalar la aplicación de HA (complemento)](Install-Home-Assistant-es)** | Repositorio de la tienda de aplicaciones |

También: **[Actualizar](Updating-es)** · **[Desinstalar](Uninstalling-es)**

---

## Modo flota (v2)

Manejar dos o más cortacéspedes como uno solo: **[Modo flota](Fleet-Mode-es)** — ubicaciones, el mapa de flota, controles de flota, pestañas por cortacésped, el calendario de flota, la cuadrícula de cámaras y la difusión de ajustes.

## Cómo usarlo — las cinco pestañas

El panel tiene cinco pestañas. Cada una tiene su propia página aquí:

| Pestaña | Qué contiene |
|---|---|
| 📊 **[Resumen](Overview-Tab-es)** | Estado en directo, el mapa, las capas y los controles Cortar / Pausar / Volver a la base |
| 📷 **[Control remoto](Remote-Tab-es)** | Cámara en directo, condúcelo tú mismo, giro de las cuchillas, LED, 4G activado/desactivado |
| 🗓️ **[Calendario y programación](Calendar-and-Scheduling-es)** | Calendario del historial de cortes, frescura y el programador |
| 📜 **[Datos avanzados](Advanced-Data-Tab-es)** | Registro de eventos, diagnóstico, registros RTK, exportaciones |
| ⚙️ **[Ajustes](Settings-Tab-es)** | Protecciones de seguridad, copias de seguridad del mapa, cuenta, luces nocturnas, **zona horaria**, unidades, acceso remoto |

## Para profundizar

- **[Ajustes de corte explicados](Cutting-Settings-Explained-es)** — altura, velocidad, patrón, orden de
  corte, separación y la única regla que decide si un ajuste es por zona o global.
- **[Mapas, zonas y copias de seguridad](Maps-Zones-and-Backups-es)** — renombrar zonas, cortar en dos mapas,
  hacer copias de seguridad y restaurarlas, copiar un mapa a un segundo robot.
- **[Mapas de calor de RTK y del enlace](RTK-and-Link-Heat-Maps-es)** — localiza zonas sin cobertura, ubica tu estación base RTK
  y detecta las pérdidas de señal aleatorias automáticamente.
- **[Protecciones de seguridad y recuperación automática](Safety-Guards-and-Auto-Recovery-es)** — qué pausa el
  robot, qué errores se borran por ti y qué es lo que deliberadamente no hará.
- **[Acceso remoto y tu móvil](Remote-Access-and-Phone-es)** — el enlace permanente, el código
  QR y cómo añadirlo a tu pantalla de inicio como una aplicación.

## 📖 Glosario integrado

Todos los términos de la aplicación están definidos **dentro de la propia aplicación** — toca **📖** junto a la versión. Está agrupado por
pestaña, permite buscar, desarrolla todas las abreviaturas, explica qué hace cada opción de cada ajuste y cubre
los 113 códigos de error y aviso del robot. Se abre en la pestaña que estés viendo en ese momento.

## Cuando algo va mal

- **[Solución de problemas](Troubleshooting-es)** — empieza por aquí.
- **[Preguntas frecuentes](FAQ-es)** — las dudas que más se repiten.
- **[Informar de errores y problemas de seguridad](Reporting-Bugs-and-Security-es)** — cómo informar y
  qué no debes pegar nunca en público.
- **[Historial de versiones](Release-History)** — qué ha cambiado, lo más reciente primero.

---

## ☕ Donaciones

Si el Toolkit te resulta útil, puedes apoyar su desarrollo en
**<https://ko-fi.com/lymow_toolkit>**.

Es gratuito y siempre lo será — las donaciones se agradecen, nunca se esperan.

## Comunidad

👉 **Grupo de Facebook:** https://www.facebook.com/share/g/1Jc7YfPStf/

Las preguntas, las ideas de funciones y los «¿a ti también te ha pasado?» van todos allí. Los informes de errores
es mejor enviarlos como [incidencias](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Agradecimientos

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — la integración de Home Assistant
para el Lymow One y la referencia autorizada del protocolo del dispositivo sobre la que se construye este
proyecto. Muchísimas gracias a ese proyecto y a sus autores.
