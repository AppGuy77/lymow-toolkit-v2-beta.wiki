🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Informar de errores y problemas de seguridad

## 🐞 ¿Has encontrado un error o quieres una función nueva?

**[Abre una incidencia](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
hay un formulario que te guía paso a paso.

### Qué hace que un informe se pueda corregir de verdad

1. **Tu versión** — se muestra en la cabecera del panel.
2. **Tu plataforma** — `.msi` de Windows, macOS, Linux, Docker o el complemento de Home Assistant.
3. **Qué esperabas** frente a **qué ocurrió**, y aproximadamente cuándo.
4. **El Registro de eventos.** Ve a **[Datos avanzados](Advanced-Data-Tab-es)** → Registro de eventos → **📋 Copiar**,
   abarcando el momento en que falló. Es, con diferencia, lo más útil que puedes adjuntar.
5. Para problemas de RTK, del enlace o de «se desconectó»: una **exportación del registro RTK** (CSV o TXT) y el
   **registro de caídas** del ⚙️ del Mapa de calor del enlace — consulta
   **[Mapas de calor de RTK y del enlace](RTK-and-Link-Heat-Maps-es)**.

### ⚠️ Antes de pegar nada en público

> **Nunca incluyas:**
> - el **correo o la contraseña de tu cuenta de Lymow**
> - **datos brutos del mapa o GPS** — tu mapa es el **límite de tu propiedad**, y las coordenadas
>   revelan exactamente dónde vives
> - capturas de pantalla que muestren tu dirección, tu calle o un entorno identificable
>
> El formulario de incidencias tiene una casilla de privacidad como recordatorio. Difumina o recorta las capturas del mapa, y
> describe los lugares de forma relativa («la esquina del fondo, pasado el cobertizo») en lugar de por coordenadas.

Si un mantenedor necesita datos con coordenadas para diagnosticar algo, te los pedirá
en privado.

---

## 🔒 ¿Has encontrado una vulnerabilidad de seguridad?

**Infórmala en privado. Nunca en una incidencia pública.**

👉 **[Informar de una vulnerabilidad](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Eso abre un **aviso de seguridad privado** visible solo para el mantenedor. Las condiciones completas están en la
**[Política de seguridad](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**
del repositorio,
que cubre:

- **Versiones con soporte** — la última publicada
- **Un objetivo de acuse de recibo en 7 días**
- **Divulgación coordinada** — tiempo para corregirlo antes de que los detalles se hagan públicos
- **Puerto seguro** para la investigación de buena fe
- **Alcance** — qué cuenta y qué no
- **Guía para el operador** — cómo ejecutar el toolkit de forma segura

**Por favor, no publiques exploits funcionales.** Este software maneja una máquina con cuchillas en
los jardines de la gente; un exploit público pone en riesgo a usuarios reales antes de que una corrección pueda llegarles.

---

## 💬 ¿Solo tienes una pregunta?

El **[grupo de Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/)** es el sitio adecuado —
unos 5.400 propietarios de Lymow, y normalmente alguien ya se ha topado con tu problema. Consulta
**[Solución de problemas](Troubleshooting-es)** y las **[Preguntas frecuentes](FAQ-es)** primero; cubren la mayoría.

---

## 🙏 Comentarios especialmente bienvenidos

**La recuperación de errores necesita datos reales.** Hay muchos más códigos de error en circulación de los que
produce un solo jardín. Si tu robot lanza un código y el toolkit lo gestiona — bien o mal —
por favor, cuenta:

- **qué código** (el Registro de eventos lo nombra en lenguaje claro)
- **qué hizo el toolkit** — ¿se recuperó, entró en bucle, se rindió?
- **qué esperabas**

Esos comentarios son lo que hace que **[las protecciones de seguridad](Safety-Guards-and-Auto-Recovery-es)** mejoren para
todos.

---

## Con qué no puede ayudar este proyecto

- **Averías de hardware, garantía y reparaciones** → contacta con Lymow. Este es un proyecto comunitario
  independiente y no tiene ninguna relación con ellos.
- **Problemas de mapeado** (dibujar, dividir, unir zonas) → eso se hace en la aplicación oficial de Lymow
  por Bluetooth.
- **Errores de firmware** → el toolkit informa de lo que dice el robot; no puede cambiar el comportamiento
  del firmware.
