🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Instalar en macOS

Funciona tanto en Macs con **Apple Silicon** (series M / A) como con **Intel**.

## 1. Descargar y descomprimir

De la **[última versión](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**,
descarga **`lymow-mac-vX.Y.Z.tar.gz`** y descomprímelo (doble clic, o con `tar xzf`). Obtendrás
una carpeta `lymow-mac`.

## 2. Instalar

Abre **Terminal**, entra con `cd` en esa carpeta y ejecuta:

```bash
sudo bash install.sh
```

### Por qué necesita `sudo`

Nadie debería conceder permisos de administrador sin un motivo, así que aquí tienes el motivo exacto.

macOS tiene una función de privacidad llamada **Acceso a la red local** que impide que las aplicaciones hablen con otros
dispositivos de tu propia red a menos que lo apruebes. La cámara en directo de tu robot es exactamente eso:
una conexión directa desde este Mac al robot a través de tu WiFi.

macOS solo *pide* esa aprobación para ciertos tipos de conexión, y la cámara no es
uno de ellos. Instalado como una aplicación en segundo plano normal, el sistema rechaza la conexión del Toolkit con el robot
antes de que salga del Mac — se informa como **«No route to host»** — y no
hay nada que activar en Ajustes del Sistema. La cámara entonces falla para siempre en una red que
funciona perfectamente.

Los servicios en segundo plano instalados con `sudo` no están sujetos a esa restricción. Ese es todo
el motivo.

`sudo` se usa **únicamente** para instalar el servicio en segundo plano (en `/Library/LaunchDaemons`) y la
aplicación del Escritorio. No se envía nada a ningún sitio, no se instala ningún otro software en el sistema y
`sudo bash uninstall.sh` lo elimina todo.

### Puede moverse a sí mismo, y es a propósito

Si lo descomprimiste en **Descargas**, **Escritorio** o **Documentos**, el instalador se copia a
`/usr/local/lymow-toolkit` y continúa desde allí. macOS impide que los servicios en segundo plano
lean esas carpetas — incluso como root — así que un Toolkit instalado en una de ellas nunca podría arrancar. Te
avisa cuando se mueve. Después, la instalación real vive allí, y la copia que descomprimiste se puede
borrar.

El instalador también descarga el pequeño asistente de cámara **go2rtc** (necesario para la cámara en directo por WiFi) y un
**Python** compatible si tu Mac no tiene uno. No se instala nada más en el sistema.

## 3. Abrirlo

El Toolkit **ya está en ejecución** — se inicia al arrancar y se reinicia por sí solo si se detiene, igual
que las versiones de Windows y Linux.

Haz doble clic en **Lymow Toolkit** en tu Escritorio. Abre **http://127.0.0.1:8787** y antes inicia
el servicio si está detenido. Luego sigue
**[Primer arranque e inicio de sesión](First-Run-and-Sign-In-es)**.

Desde tu **iPhone/iPad** en la misma WiFi, usa el enlace `http://<IP-de-tu-Mac>:8787` que
mostró `install.sh`, y luego usa el QR de la aplicación → **Añadir a pantalla de inicio** para tenerlo como un botón
de aplicación. (Encuentra la IP en  → Ajustes del Sistema → Wi-Fi → Detalles). Si macOS pide permiso para aceptar
conexiones entrantes, haz clic en **Permitir**.

## Detenerlo

Usa el botón **Apagar** del Toolkit, junto a Cerrar sesión. Pregunta antes, porque mientras el
Toolkit está apagado nadie vigila el robot — sin alertas, sin reanudación automática, sin pausa automática de seguridad.

Vuelve a iniciarlo desde la aplicación **Lymow Toolkit** de tu Escritorio. Reiniciar el Mac también lo vuelve
a iniciar; apagarlo no lo desactiva.

## Iniciar sesión con Google o con Apple

El inicio de sesión con correo y contraseña simplemente funciona. **«Iniciar sesión con Google»** e **«Iniciar sesión con Apple»**
necesitan un navegador que recoja la respuesta del inicio de sesión, e `install.sh` lo prepara por ti:

- Crea una pequeña aplicación auxiliar — **«Lymow Sign-In.app»**, generada en tu propio Mac durante la
  instalación — que recoge la respuesta. La primera vez, tu navegador pide permiso para abrir
  **«Lymow Sign-In»**: permítelo y marca **Permitir siempre** para que no vuelva a preguntar.
  `install.sh` muestra `[2b] macOS — Google/Apple sign-in handler registered`.
- Abrir el panel **desde tu móvil u otro ordenador** también funciona: el toolkit
  se da cuenta de que no estás en el propio Mac y muestra el navegador de inicio de sesión dentro del
  propio panel.

Más detalles: **[Primer arranque e inicio de sesión](First-Run-and-Sign-In-es)**.

## Opcional: un icono de aplicación en el que hacer clic

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Abre el `.dmg` y arrastra la aplicación a Aplicaciones.

## Mantenlo en marcha

Desde la **v1.44.0**, en macOS se ejecuta como servicio en segundo plano, igual que en Windows y Linux. Se inicia al
arrancar, se reinicia por sí solo si se detiene y no necesita una ventana de Terminal abierta. Esto importa,
porque **los cortes programados y las protecciones de seguridad solo funcionan mientras el Toolkit está en ejecución**.

Antes de la v1.44.0 solo funcionaba mientras una ventana de Terminal permanecía abierta y nunca volvía tras un
reinicio, así que la supervisión se detenía sin avisar. Si tienes una versión anterior, actualizar lo
arregla.

El Mac sí tiene que permanecer despierto para seguir vigilando. Si el tuyo se suspende, plantéate ejecutarlo en una
máquina siempre encendida: una Raspberry Pi, un NAS o Home Assistant. Consulta
**[Instalar con Docker](Install-Docker-es)** e
**[Instalar la aplicación de HA (complemento)](Install-Home-Assistant-es)**.

Ten en cuenta que el toolkit ya no tiene que estar en la misma red que el robot — todo excepto
la ruta gratuita de la cámara por WiFi pasa por la nube. Consulta **[Pestaña Control remoto](Remote-Tab-es)** para saber qué
significa eso para el consumo de datos de la cámara.

## Requisitos

Solo macOS y una conexión a internet. El Toolkit necesita **Python 3.10 o más reciente** y el asistente de cámara **go2rtc**;
`install.sh` los encuentra si los tienes y los descarga si no — no se instala nada
en el sistema y nunca se te pide que vayas a buscar nada.

(Apple incluye Python 3.9, que es demasiado antiguo. El instalador se da cuenta y descarga uno compatible
en su propia carpeta en lugar de tocar tu sistema).

El enlace para fuera de casa necesita un pequeño asistente, que se descarga de la misma forma — en segundo plano,
con lo que ha hecho escrito en `vendor/cloudflared/install.log`. Si esa descarga no termina, el
toolkit lo instala por sí mismo la próxima vez que arranca (v1.46.3 y posteriores), así que el acceso fuera de casa nunca es
algo por lo que tengas que reinstalar. Consulta **[Acceso remoto y tu móvil](Remote-Access-and-Phone-es)**.

¿Prefieres un contenedor? Usa la descarga de **[Docker](Install-Docker-es)** en su lugar.

## Actualizar

Desde la v1.44.0, el Toolkit te avisa cuando hay una versión nueva y puede instalarla por ti —
**Ajustes → Actualizaciones**, o el ⚠️ de la cabecera. Para actualizar a mano, descarga la versión
`lymow-mac` más reciente y ejecuta `sudo bash install.sh` de nuevo; reutiliza tu inicio de sesión y tus copias de seguridad.
Consulta **[Actualizar](Updating-es)**.

## Desinstalar

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Ejecútalo desde la carpeta de instalación real — `/usr/local/lymow-toolkit` si el instalador se movió
allí. Elimina el servicio en segundo plano y la aplicación del Escritorio, además de los archivos.

Consulta **[Desinstalar](Uninstalling-es)**.
