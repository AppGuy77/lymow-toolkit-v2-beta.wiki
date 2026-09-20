🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Mapas, zonas y copias de seguridad

Tu mapa — zonas, pasillos, zonas prohibidas, la estación y la base RTK — vive en el robot y en tu
cuenta de Lymow. El toolkit lo lee en directo, lo dibuja con precisión y te da herramientas de copia de seguridad y
restauración que la aplicación oficial no tiene.

> **El toolkit no crea ni edita la geometría del mapa.** Dibujar zonas, dividirlas y unirlas,
> y definir zonas prohibidas se sigue haciendo en la aplicación oficial de Lymow (es una tarea de
> mapeado por Bluetooth). Lo que el toolkit añade es todo lo que hay *alrededor* del mapa: nombrar, hacer copias de seguridad,
> restaurar, copiar entre robots y cortar en varios mapas.

## Seleccionar y cortar zonas ✅

Toca las zonas en el mapa para seleccionarlas y luego usa el botón flotante **Cortar**.

**No hay límites artificiales.** El toolkit te deja seleccionar y cortar **cualquier** zona — incluidas
zonas repartidas en más de un mapa, y zonas que acabas de unir en la aplicación oficial y que aún no tienen
nombre. Las zonas nunca aparecen atenuadas como «inaccesibles». Una zona se puede cortar siempre que el **robot**
la tenga habilitada, la misma regla que usa la aplicación oficial. Si el robot realmente no puede llegar
a algún sitio, es *él* quien informa de «Zona inaccesible» — esa decisión pertenece al firmware
de Lymow, no al toolkit.

**Tu selección sobrevive a cerrar la aplicación.** Desde la v1.46.2, si eliges zonas, inicias el corte y luego
cierras el Toolkit, al volver a abrirlo las zonas seleccionadas vuelven **con sus números de orden de corte**, mientras
el corte siga en marcha. Solo se restauran las zonas que existen en el mapa cargado en ese momento, y un
corte que iniciaste desde la aplicación oficial se restaura a partir de la propia lista de zonas del robot. Cuando el corte termina,
no se restaura nada — una tarea terminada nunca vuelve a pintar su selección.

## Renombrar una zona ✅ — sin necesidad de Bluetooth

Selecciona **una** zona y pulsa **Renombrar…**. El nombre se envía al robot por la nube — el
mismo canal que usa la aplicación oficial — y el toolkit después **vuelve a leer el mapa** y confirma
que el nuevo nombre se aplicó de verdad antes de decirte que funcionó.

Es especialmente práctico para una zona recién unida que aún no tiene nombre, para que puedas elegirla
fácilmente más adelante. El cambio de nombre también aparece en la aplicación oficial.

## 🧩 Usar varios mapas — cortar en más de un mapa 🧰

El robot mantiene **un mapa activo cada vez**, y por eso la aplicación oficial no puede cortar en varios
mapas. El toolkit lo sortea así:

1. Activa **Usar varios mapas** y superpón las zonas de otro mapa guardado sobre el actual.
2. Toca zonas de **ambos** mapas, en el orden en que quieras que se corten.
3. Inicia el corte — se ejecuta como **una sola tarea**.

Entre bastidores el toolkit agrupa las zonas por mapa y las secuencia: estación (un punto seguro
común a todos los mapas), cambiar el mapa activo, cortar ese grupo y pasar al siguiente.

> **Requisito:** ambos mapas deben usar la **misma estación**. Pueden usar **bases RTK distintas**
> *(v2.6-beta)*: cada mapa guardado registra la base con la que se creó, y cuando la ejecución cambia a un mapa
> creado con otra base, el Toolkit vincula el robot a esa base, espera a que el robot lo confirme
> y después espera al enlace RTK antes de cortar. Si el robot rechaza la vinculación, la ejecución se detiene e
> indica el motivo. Una propiedad grande con varias bases puede cortarse en una sola ejecución.

Como esto lo orquesta el toolkit, el toolkit debe seguir en ejecución durante toda la sesión. Hay
un control de **abortar** por si necesitas detenerlo a medias.

## 💾 Copias de seguridad del mapa ✅

En **[Ajustes](Settings-Tab-es)** → Mapas:

| Acción | Qué hace |
|---|---|
| **Hacer copia del mapa actual** | Guarda una copia del mapa actual del robot |
| **Poner nombre a una copia** | Dale un nombre con sentido — «Primavera, antes de unir» |
| **Restaurar** | Envía un mapa guardado de vuelta al robot — y vincula la base RTK con la que se creó, si es distinta de la vinculada ahora |
| **Copiar entre robots** | Pasa un mapa a un segundo robot que comparta la misma base RTK |

También puedes elegir qué **pasillo** usa una copia al restaurarla.

### Cuándo hacer una copia

- **Antes de volver a mapear o unir zonas** en la aplicación oficial. Los errores de mapeado son dolorosos de
  deshacer, y una copia de seguridad son segundos.
- **Antes de una actualización de firmware.**
- **Antes de desinstalar el toolkit**, si quieres conservar copias (consulta
  **[Desinstalar](Uninstalling-es)**).
- De vez en cuando, sin más motivo. Tu mapa representa horas reales recorriendo el perímetro.

### Restaurar

Restaurar sustituye el mapa actual del robot. El robot debería estar **en reposo y acoplado** cuando lo
hagas. Tras una restauración, deja que el toolkit vuelva a leer el mapa — verás cómo se redibujan las zonas — antes
de iniciar un corte.

Cada copia de la lista muestra la **base RTK** con la que se creó y si esa es la base a la que el
robot está vinculado ahora *(v2.6-beta)*. Restaurar un mapa creado con otra base vincula esa base
automáticamente, la misma orden que envía la aplicación de Lymow cuando emparejas una base; el Toolkit espera
a que el robot lo confirme y te indica el resultado. Si el robot la rechaza, se queda en su
base actual.

> ⚠️ **Copiar un mapa a otro robot solo funciona si ambos robots usan la misma base RTK**, porque
> las coordenadas del mapa son relativas a la posición real de esa base. Copia un mapa a un robot
> con otra base y las zonas quedarán en el lugar equivocado sobre el terreno.

## Dónde viven los datos de tu mapa, y por qué son sensibles

Tu mapa es el **límite GPS de tu propiedad**. El toolkit lo guarda en tu propio ordenador:

| Plataforma | Ubicación |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | dentro de la carpeta de instalación |
| Docker | la carpeta `./data` junto a `docker-compose.yml` |
| Home Assistant | la carpeta de datos persistente del complemento |

> 🔒 **Nunca pegues datos brutos del mapa o GPS en una incidencia pública, un foro o un comentario de Facebook.**
> Es la ubicación de tu casa. Consulta
> **[Informar de errores y problemas de seguridad](Reporting-Bugs-and-Security-es)**.

## Alinear la foto de satélite 🧰

Las imágenes de satélite suelen estar desplazadas un metro o dos, lo que hace que tus zonas parezcan mal incluso
cuando son perfectas. En el mapa, pulsa **🔓 Bloquear / alinear imagen**, arrastra la **foto** hasta
que coincida con tus zonas reales y vuelve a bloquearla.

**Tus zonas nunca se mueven — solo la imagen de fondo.** La alineación se recuerda por
robot.


### 🗺️ Nombres de calles en el mapa de satélite *(v1.46)*

Con **Satélite** y **Mapa de calles** activados a la vez obtienes una vista híbrida: calles y nombres de lugares
dibujados sobre la foto aérea, para que veas el césped y aun así sepas qué calle es cada una. Con
el satélite desactivado, Mapa de calles es el fondo, como antes. Con ambos desactivados tienes un fondo liso que
funciona totalmente sin conexión.

Las etiquetas nunca se mueven con la **🔓 alineación de la imagen** — eso desplaza la *foto* para que encaje con tus
zonas, y las etiquetas ya están en el lugar correcto.


## Seguridad con varios robots 🔒

El mapa de cada robot se mantiene estrictamente aislado. **No se puede enviar ningún cambio de mapa ni ningún corte hasta que
haya llegado el mapa en directo de ese mismo robot** — así un comando nunca puede actuar sobre el mapa de otro robot, lo que podría
hacer que un robot perdiera su posición.

Desde la v1.46.2 el área del mapa ya no se queda en blanco mientras eso ocurre. Tu **último mapa guardado para este
robot** se dibuja de inmediato, con la etiqueta *«Mostrando tu último mapa guardado — esperando el mapa actual
del robot antes de cualquier cambio…»*, y se sustituye en cuanto llega el mapa en directo. Todas las acciones
del mapa siguen bloqueadas hasta entonces, exactamente como antes — puedes mirar, pero no puedes cambiar nada ni
iniciar un corte sobre un mapa que el robot no ha confirmado.

Si esa transmisión se interrumpe, el Toolkit ahora **vuelve a pedirlo por sí solo** en lugar de quedarse en
«Cargando el mapa actual de este robot…» indefinidamente. Ese estado solía ser de lo más habitual justo después de
una actualización, y hacía falta abrir la aplicación oficial para salir de él.
