🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Actualizar

Desde la **v1.44.0** el Toolkit te avisa cuando hay una versión nueva y, en Windows, macOS y
Linux, puede instalarla por ti. Docker y Home Assistant muestran el aviso y se actualizan
como siempre.

**Tus datos siempre se conservan.** El inicio de sesión, las copias de seguridad del mapa, los ajustes, el historial, los mapas de calor y la
pintura del área cortada sobreviven a todas las actualizaciones en todas las plataformas. Nunca tienes que volver a iniciar sesión ni
rehacer tus programaciones.

Consulta el **[Historial de versiones](Release-History)** para ver qué cambió en cada versión.

## Canal beta

Una beta solo se actualiza a betas más nuevas de este repositorio; el Toolkit estable nunca ofrece una beta. Para dejar la beta, instale el Toolkit estable desde https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — sus datos se conservan. Home Assistant: la beta es un add-on aparte (vea [Beta](Beta-es)).

## El aviso de actualización

Un **⚠️** parpadeante aparece junto al **📖** de la cabecera cuando hay una versión nueva disponible.
Haz clic en él para ver qué ha cambiado y luego en **Actualizar ahora** (Windows, macOS, Linux).

Verás que se detiene, se instala y vuelve — la página se recarga sola cuando termina. Tarda
alrededor de un minuto.

**Nunca se actualiza mientras el robot está trabajando.** Si el robot está cortando, en pausa, acoplando o
volviendo, la actualización espera a que esté acoplado o en reposo. Una actualización automática que habría
coincidido con un corte se aplaza, no se omite.

## Ajustes → Actualizaciones

| Ajuste | Qué hace |
|---|---|
| **Buscar actualizaciones** | Comprueba ahora mismo, en lugar de esperar a la siguiente comprobación programada |
| **Con qué frecuencia** | Horas, días, semanal, mensual — o nunca |
| **Instalar actualizaciones automáticamente** | Desactivado de forma predeterminada. Instala a la hora que elijas |
| **Instalar a las** | La hora del día para las instalaciones automáticas — elige una en la que el robot esté normalmente acoplado |
| **Versión a la que volver** | Volver a una versión anterior |

**«Instalar a las» usa tu [zona horaria del Toolkit](Settings-Tab-es), no el reloj de la máquina que lo
ejecuta.** Antes de la v1.45.0 usaba el reloj del host, así que «3:00 AM» en un NAS o servidor configurado en UTC significaba
otra cosa completamente distinta. Establece la zona primero.

Solo se ofrecen versiones reales. Las compilaciones de prueba (versiones `-inc`) nunca se anuncian.

## Volver a una versión anterior

**Ajustes → Actualizaciones → Versión a la que volver** instala una versión anterior.

**Solo se puede volver a la v1.44.0 o posteriores.** Las versiones anteriores no llevan actualizador, así que
volver a una de ellas te dejaría sin forma de actualizar de nuevo salvo descargando a mano.
El selector no las ofrecerá.

La lista está vacía hasta que tienes una versión a la que volver — es normal en una instalación nueva, y
la página lo dice en lugar de ocultar la opción.

Ir hacia atrás es más arriesgado que ir hacia delante: una versión más nueva puede leer ajustes antiguos, pero una
versión antigua nunca ha visto nada más nuevo. Vuelve atrás solo si una versión nueva te ha causado
realmente un problema.

## Windows

Usa **Actualizar ahora**, o descarga el **`.msi`** más reciente y ejecútalo. Se instala directamente
encima — cualquier versión sobre cualquier otra — y limpia tras de sí. El servicio se reinicia por sí solo,
y tu icono de la bandeja vuelve.

¿Vienes de una instalación antigua en **`.exe`**? Desinstálala primero en Configuración → Aplicaciones y luego instala
el `.msi`.

**Espacio en disco.** Hasta la v1.46.1, cada máquina que se hubiera actualizado alguna vez conservaba el último instalador que había usado —
unos **143 MB**, con el registro de instalación — y nada lo eliminaba nunca. Desde la v1.46.2 ambos se
borran una vez aplicada la actualización, y todo lo que ya hubiera quedado en tu máquina se limpia en
el siguiente arranque. Una actualización fallida conserva su instalador y su registro durante una semana para que el fallo se pueda
diagnosticar. El tamaño que se muestra en **Agregar o quitar programas** ahora también es correcto; antes se informaba
bastante por encima de lo que realmente está instalado.

## macOS

Usa **Actualizar ahora**. Para actualizar a mano, descarga la versión `lymow-mac` más reciente y ejecuta:

```bash
sudo bash install.sh
```

`sudo` es obligatorio desde la v1.44.0 — consulta **[Instalar en macOS](Install-macOS-es)** para saber por qué.

## Linux / Ubuntu / Raspberry Pi

Usa **Actualizar ahora**, o descarga la versión `lymow-ubuntu` más reciente, descomprímela y vuelve a ejecutar:

```bash
sudo bash install.sh
```

Es idempotente — reutiliza tu inicio de sesión y tus copias de seguridad, actualiza la aplicación y reinicia el servicio.

## Docker

El Toolkit muestra el aviso, pero un contenedor no puede sustituirse a sí mismo — eso necesitaría acceso al
socket de Docker, que es root en el host. Actualízalo de la forma habitual:

```bash
docker compose pull
docker compose up -d
```

### Actualizar desde una versión anterior a la v1.44.0 — hazlo una sola vez

Las instalaciones antiguas **construyen la imagen en tu propia máquina** en lugar de descargar una ya construida, así que
`docker compose pull` no hace nada en ellas y cada actualización se reconstruye desde cero.

Sustituye tu `docker-compose.yml` por el que viene en la nueva descarga `lymow-docker`, o cambia tú mismo la
línea de build:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Luego `docker compose pull && docker compose up -d`. A partir de entonces las actualizaciones son una descarga.
Tu `./data` — inicio de sesión, ajustes, copias de seguridad del mapa — no se toca.

**Para actualizar automáticamente**, ejecuta [Watchtower](https://containrrr.dev/watchtower/) junto a él:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Tu carpeta `./data` no se toca en ningún caso.

## Home Assistant

Home Assistant muestra un botón **Actualizar** en la página del complemento cuando hay una versión nueva. Haz clic
en él — ese es todo el proceso.

**Para actualizar automáticamente**, activa **Actualización automática** en esa misma página del complemento. **Watchdog**,
justo al lado, reinicia el complemento si alguna vez se detiene — merece la pena tenerlo activado para un robot que se está vigilando.

Las actualizaciones de los complementos son cosa de Supervisor, que ya sabe hacerlas de forma segura, así que el Toolkit
no intenta hacerlo por su cuenta.

## ¿Cómo sé qué versión tengo?

Se muestra en la cabecera del panel. Si alguna vez pone **0.0.0**, algo ha ido mal en la
instalación — indícalo en un [informe de error](Reporting-Bugs-and-Security-es).

## ¿Debería actualizar?

Sí, en general — la mayoría de las versiones son correcciones de errores que la gente se ha encontrado en el uso real, y el
[registro de cambios](Release-History) está escrito en lenguaje llano para que puedas ver si una corrección te
afecta. Solo la versión más reciente recibe soporte para informes de errores y correcciones de seguridad.
