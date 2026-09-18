🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Instalar la aplicación de Home Assistant (complemento)

El panel completo del toolkit, ejecutándose como una aplicación de Home Assistant. Es un sitio estupendo para él:
Home Assistant siempre está encendido, así que la programación, las protecciones de seguridad y la captura del historial siguen
funcionando las 24 horas.

> **Necesitas Home Assistant OS o Supervised.** Las aplicaciones (complementos) no existen en **HA Container**
> ni en **HA Core** — en esos, usa el paquete de **[Docker](Install-Docker-es)** en su lugar. Es la misma
> aplicación.

> ### 📛 Los «complementos» ahora se llaman «aplicaciones»
> Home Assistant **2026.2** (febrero de 2026) renombró los **complementos** (Add-ons) a **aplicaciones** (Apps) en toda la
> interfaz. No cambió nada en su funcionamiento — solo las etiquetas. Esta página usa los nombres
> nuevos, con los antiguos entre paréntesis. Si tu Home Assistant es anterior a 2026.2, busca
> **Complementos** y **Tienda de complementos** donde más abajo veas **Aplicaciones** y **Tienda de aplicaciones**.


> **🧪 Beta v2:** añada el repositorio beta `https://github.com/AppGuy77/lymow-toolkit-v2-beta` en la tienda de add-ons e
> instale **Lymow Toolkit v2 Beta**. Home Assistant lo trata como un segundo add-on con sus propios datos: inicie sesión de nuevo
> dentro, y **detenga el add-on v1 mientras corre la beta** (ambos usan la red del host en el puerto 8787). Para volver atrás,
> detenga el add-on beta e inicie el de v1 — sus datos nunca se tocaron.

## 1. Añadir el repositorio

1. En Home Assistant, ve a **Ajustes → Aplicaciones** y selecciona **Instalar aplicación**.
   *(Antes de 2026.2: **Ajustes → Complementos → Tienda de complementos**)*.
2. Abre el menú **⋮** (arriba a la derecha) → **Repositorios**.
3. Pega esta URL y haz clic en **Añadir**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Atajo:** [**abre la tienda de aplicaciones en tu propio Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/)
— ese enlace averigua la dirección de tu instancia por ti, así que no hay ninguna dirección que escribir. Además
sigue funcionando cuando Home Assistant cambia las cosas de sitio, que es exactamente lo que pasó en
2026.2. Luego continúa desde el paso 2 de arriba.

## 2. Instalar

Busca **Lymow Toolkit** en la lista de la tienda — recarga la página si no aparece enseguida —
y haz clic en **Instalar**.

La aplicación se **descarga ya preparada para tu equipo** (desde la v2.1.7 ya no se compila en el
dispositivo), así que la primera instalación tarda uno o dos minutos con buena conexión. Home Assistant
elimina la imagen de la versión anterior en cada actualización. Arquitecturas compatibles: `amd64`, `aarch64`, `armv7`.

## 3. Iniciarla y abrirla

Haz clic en **Iniciar**, luego en **Abrir interfaz web**, e inicia sesión con tu cuenta de Lymow.

**«Iniciar sesión con Google»** e **«Iniciar sesión con Apple»** funcionan aquí sin ninguna configuración adicional — abren
un navegador local dentro del propio panel (la aplicación incluye Chromium para esto), inicias sesión en Google o en
Apple ahí y termina por sí solo. Sin copiar ni pegar. Para Apple, usa el correo y la contraseña de tu cuenta de Apple
más el código de 6 dígitos. Luego consulta **[Primer arranque e inicio de sesión](First-Run-and-Sign-In-es)**.

> **En un sistema Home Assistant de poca potencia** (una Raspberry Pi antigua, una VM pequeña), el inicio de sesión con Google o con Apple
> puede ser **lento o complicado** — ejecuta un navegador real en la máquina, y la memoria limitada o un disco lento
> pueden hacer que le cueste. Un ordenador, un Mac o una máquina más rápida lo maneja sin problema. Si el inicio de sesión con Google
> no llega a aparecer en una máquina pequeña, **inicia sesión con tu correo y contraseña** en su lugar — no necesita nada de
> ese navegador.

> **Configuración inicial tras actualizar a la v1.50.0** (la versión que añadió el panel de la barra lateral): si el
> panel o las entidades de tu robot se ven mal justo después de la actualización, abre la configuración de **Home
> Assistant** del Toolkit, elige **Borrar datos** y luego **Configurar Home Assistant** de nuevo — y **repítelo un
> par de veces si hace falta** hasta que aparezca limpio. Es un asentamiento puntual tras el cambio de
> ingress, no un fallo de tu robot.

## Notas que conviene saber

- **Dos formas de entrar, ambas activas.** Desde la **v1.50.0** el Toolkit aparece en la barra lateral de Home Assistant
  (ingress): haz clic y se abre dentro de HA, usando tu inicio de sesión de Home Assistant — sin puerto, sin segunda
  contraseña, y funciona a través del acceso remoto de Nabu Casa. La dirección directa de abajo sigue funcionando
  exactamente igual que antes, y todavía la necesitas para una cosa: el enlace QR del móvil (un móvil que escanea eso
  no está dentro de Home Assistant). La antigua entidad de cámara separada se retira desde la v1.50.2 — la cámara
  en directo vive en el panel del Toolkit, y al actualizar se elimina la entidad antigua por ti.

- **Puerto 8787.** La aplicación se ejecuta en la propia red del host de Home Assistant, así que cualquier cosa en tu
  LAN puede acceder a `http://<home-assistant-ip>:8787` directamente — que es lo que hace que el acceso desde el
  móvil funcione de serie. Puedes cambiar el puerto en la pestaña **Configuración** de la aplicación. La imagen de
  la cámara por WiFi para un PC con Windows que navega en una página `http://` normal cruza esa misma red por el
  puerto **8788** (UDP + TCP); en Home Assistant OS no hay nada que abrir.
- **Déjala iniciada.** *Iniciar al arrancar* está activado de forma predeterminada. Los cortes programados y la recuperación
  automática de errores se ejecutan desde la aplicación, así que si está detenida, no ocurren.
- **Tus datos persisten.** El inicio de sesión, los ajustes y las copias de seguridad del mapa viven en la carpeta de datos
  persistente de la aplicación y sobreviven a todas las actualizaciones y reconstrucciones.
- **¿Quieres entidades también?** Esta aplicación es el panel del Toolkit. El Toolkit *también* puede publicar tu
  robot en Home Assistant como un dispositivo con alrededor de 70 entidades y botones, y construirte
  un panel para él — consulta **[Tu robot en Home Assistant](Home-Assistant-Entities-es)**. Eso
  funciona tanto si el Toolkit se ejecuta como esta aplicación como en cualquier otra máquina.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** es otra vía para tener
  entidades; todas ellas coexisten, con una salvedad que se explica abajo.

> ### ⚠️ Una conexión por cuenta de Lymow
> La nube de Lymow permite **una conexión por cuenta**. Si la aplicación oficial del móvil, una segunda
> instalación del toolkit (digamos un NAS *y* esta aplicación) u otra integración tienen la sesión iniciada al
> mismo tiempo, se turnan para expulsarse mutuamente. El toolkit lo detecta y lo dice
> claramente en la cabecera («otra aplicación está usando esta cuenta») en lugar de pelearse por la
> conexión — pero la solución es ejecutar **un** solo toolkit y cerrar la aplicación oficial cuando no
> la estés usando. Consulta **[Solución de problemas](Troubleshooting-es)**.

## Actualizaciones automáticas

Home Assistant muestra un botón **Actualizar** en la página del complemento cuando hay una versión nueva, y el
Toolkit muestra un ⚠️ en su propia cabecera.

Para actualizar sin pulsar nada, activa **Actualización automática** en la página del complemento. **Watchdog**,
justo al lado, reinicia el complemento si alguna vez se detiene — merece la pena tenerlo activado para un robot que se está vigilando.

Las actualizaciones de los complementos son cosa de Supervisor, que ya sabe hacerlas de forma segura, así que el Toolkit
no intenta actualizarse a sí mismo aquí.

## Actualizar

Cuando se publica una nueva versión del toolkit, Home Assistant muestra un botón **Actualizar** en la
página de la aplicación. Haz clic en él — tu inicio de sesión, ajustes y copias de seguridad se conservan.

## Desinstalar

Página de la aplicación → **Desinstalar**. Eso elimina la aplicación y sus datos. Para dejar también de seguir el
repositorio: **⋮ → Repositorios** → elimina la URL.

## ¿Problemas?

- **El toolkit no aparece en la tienda** → recarga la página y luego recarga el navegador. Confirma
  que la URL del repositorio se añadió exactamente como se indica arriba.
- **La instalación o la actualización falla durante la descarga** → la causa habitual es una conexión lenta
  o interrumpida. Reintenta y mira el registro de la aplicación para ver el error real.
- **Buscar actualizaciones no muestra nada y las páginas Almacenamiento o Registros de Home Assistant no se
  abren** → el disco de Home Assistant probablemente está lleno: por debajo de 2 GB libres Home Assistant rechaza
  las actualizaciones de complementos. Abre el Toolkit y mira **Datos avanzados → Equipo del Toolkit**, que muestra
  el espacio libre de ese disco. Las versiones anteriores a la v2.1.7 dejaban una imagen por actualización;
  recupéralo una vez desde la consola de Home Assistant (`login`, luego `docker image prune -a -f`) y reinicia Home Assistant.
- **La interfaz web no se abre** → asegúrate de que la aplicación está **Iniciada** y luego revisa su pestaña **Registro**.

Más en **[Solución de problemas](Troubleshooting-es)**.
