🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# Mapas de calor de RTK y del enlace

Dos capas de calor independientes sobre el mapa, cada una con sus propios ajustes ⚙️. Muestra una, las dos o
ninguna. Son 🧰 exclusivas del Toolkit, se construyen a partir de **cada corte que haces** y no añaden **ningún
uso adicional de la nube**: los datos ya están circulando.

Responden a dos preguntas distintas, y saber cuál es cuál ahorra mucho tanteo.

## Primero, las dos cosas que pueden fallar

Tu robot se posiciona con **GPS RTK**: recibe señales de satélite *y* un flujo de correcciones
de tu **estación base RTK**, enviado por un **enlace de radio LoRa**. Ambos tienen que funcionar.

| Capa | Pregunta que responde | Causa típica de una zona mala |
|---|---|---|
| 🛰 **Mapa de calor de precisión** | *¿Ve el robot el cielo lo bastante bien aquí?* | Árboles, edificios, vallas, señal rebotando en paredes |
| 📡 **Mapa de calor del enlace** | *¿Sigue el robot oyendo a la estación base aquí?* | Distancia, terreno, un muro o una pendiente entre la base y el robot |

**Un robot que se sale de los límites suele ser un problema de Enlace, no de Precisión.** Cuando
el enlace de radio se cae, dejan de llegar correcciones y la posición deriva.

## 🛰 Mapa de calor de precisión

Una cuadrícula de colores que muestra cómo de buena es la **posición por satélite (RTK)** en toda tu finca:
nítida / degradada / mala.

Úsalo para:

- **Colocar tu base RTK.** Muévela, corta, compara. Es la forma más rápida de encontrar un sitio
  realmente mejor en lugar de adivinar.
- **Encontrar rincones problemáticos**: ese parterre bajo los árboles donde siempre se pone nervioso.
- **Decidir dónde aflojar o apretar los límites** (abajo).

## 📡 Mapa de calor del enlace

Cómo de sano está el **enlace de radio base ↔ robot** en cada punto. Este es el que encuentra las
**zonas sin comunicación** y los verdaderos **límites de alcance y terreno** de tu instalación.

Si un rincón lejano sale rojo de forma constante aquí, ningún ajuste del GPS ayuda: el robot no puede oír
su base ahí. Sube la base más alto o más al centro, o asume que ese rincón necesita otro
enfoque.

## Cómo leerlos

- Ambos dan **más peso a las pasadas recientes**, así que una zona muerta **persistente** destaca con claridad
  mientras que un fallo puntual se desvanece. Es deliberado: evita que una mala tarde manche
  el mapa de forma permanente.
- **Pasa el ratón por cualquier punto** para leer los números exactos de ese sitio.
- **Elige tus propios colores** para cada banda desde una paleta: sin teclear códigos hexadecimales.
- Solo pintan **allí donde el robot ha conducido realmente**. Las zonas en blanco significan que aún no hay datos, no
  que los datos sean buenos.

## 📡 Registro automático de caídas 🧰

Si tu robot **pierde el enlace RTK al azar y se desconecta** —y luego vuelve minutos después,
a veces tras salirse de los límites— esto lo captura por ti.

El Toolkit registra **por su cuenta cada caída y recuperación**, con:

- una **marca de tiempo**
- la **ubicación** donde ocurrió
- los **valores del enlace** en ese momento

Así, un corte de conexión poco frecuente y aleatorio queda capturado **sin que tengas que quedarte mirando una pantalla
de diagnóstico esperando a que ocurra**. Léelo en el **⚙️ del Mapa de calor del enlace**.

Es lo más útil que puedes adjuntar al informar de un problema de «mi robot no para de desconectarse».

## 🛰 Límites de precisión RTK por zona 🧰

Puedes fijar **cómo de precisa debe ser la posición GPS antes de que el Toolkit pause el robot**, y fijarlo
**por separado para cada zona o pasillo**.

Por qué importa: un único umbral global fuerza una elección imposible si tu finca es variada.
Lo bastante estricto para la franja junto a la carretera significa que el robot se detiene sin parar en el campo abierto;
lo bastante laxo para el campo significa que no hay protección real donde de verdad cuenta.

Por tanto:

- **Más laxo** en zonas despejadas donde un momento de deriva es inofensivo.
- **Más estricto** cerca de una carretera, un desnivel, un estanque o un parterre.
- Donde las zonas se **solapan**, se aplica el límite **más estricto**.
- Hay un **radio alrededor de la estación donde se omite la comprobación**, porque la posición suele ser
  mala justo en la estación; sin esa zona de gracia, la protección impediría que el robot llegara
  a salir.

**Cómo fijar uno:** selecciona **primero** las zonas o pasillos en el mapa, luego abre el ⚙️, pon el
valor y pulsa **Guardar límite en las seleccionadas**. Las entradas guardadas muestran una insignia 📍 al pasar el ratón por ellas en
el mapa. **Quitar la sobrescritura en las seleccionadas** las devuelve al límite global. Sin nada seleccionado, el
valor que pongas *es* el límite global.

### Ajustar los números

El límite y el radio de la estación usan **botones ▼ ▲ con una casilla en la que puedes teclear**, no un deslizador. Mantén pulsado un
botón para moverte rápido; el tamaño del paso se afina cuanto más pequeño es el número, así que 0,05 m es tan fácil
de acertar como 87 m, cosa que un deslizador que abarcara todo el rango nunca podría, y menos con el dedo.

**Ambos llegan hasta 100 m.** Suena absurdo para un césped, y para un césped lo es. Existe para estaciones
dentro de un garaje, un cobertizo o escondidas detrás de la casa, donde el robot puede informar de *decenas de metros* de
incertidumbre hasta que sale a campo abierto. Poner un límite tan alto equivale a decir
«no vigiles aquí», que es exactamente lo correcto en un sitio que el robot navega con su cámara de todos modos.

> **Si has puesto un límite laxo en algún sitio y aun así pausa**, asegúrate de estar en la v1.39 o
> posterior. Antes de eso, una lectura muy mala hacía que el Toolkit considerara casi toda tu finca a la vez
> y luego aplicara el límite más estricto que encontrara en cualquier parte, así que el límite laxo que pusiste para ese
> punto exacto nunca podía surtir efecto. Ahora gana el límite del lugar en el que el robot está realmente.

## 📡 Pausa por enlace (LoRa) por zona 🧰

La misma idea, aplicada al **enlace de radio**, y para la mayoría de la gente esta es la más útil.

Los puntos muertos de LoRa siguen el **terreno**, no tu césped. Detrás de un cobertizo, bajando una pendiente, pasado un muro
de piedra: el enlace se cae ahí siempre, y en muchos de esos sitios el robot sigue
siguiendo su trayectoria perfectamente con su cámara. Detener el corte ahí no es seguridad, es solo una
interrupción. Pero dos zonas más allá, junto a una carretera, un enlace caído sí es motivo de sobra para detenerse.

Así, cada zona y pasillo puede ajustarse a uno de tres comportamientos:

| Comportamiento | Qué pasa ahí |
|---|---|
| **Pausar con normalidad** (por defecto) | Usa tu ajuste global de protección de enlace |
| **Solo con caída total** | Una caída real sigue pausando; un enlace meramente *débil* se ignora **aquí** |
| **Nunca pausar aquí** | La protección de enlace está desactivada por completo para ese punto |

- Selecciona zonas/pasillos en el mapa, abre el **⚙️ del 📡 Mapa de calor del enlace**, elige el comportamiento, pulsa
  **Guardar comportamiento en las seleccionadas**. Los puntos guardados muestran una insignia 📡 al pasar el ratón.
- Donde el robot podría estar en más de una a la vez, se aplica la elección **más estricta**: una
  exención nunca prevalece sobre un vecino más estricto.
- Un ajuste por zona solo puede ser *más laxo* que el global, nunca más estricto.
- **Omitir cerca de la estación** también funciona aquí, por el mismo motivo que la protección de precisión: una estación en un
  edificio es un punto muerto permanente, y pausar ahí deja al robot varado en el único sitio del que tiene
  que poder salir conduciendo.

> **Empieza con poco.** Exime el punto muerto concreto que has confirmado en el Mapa de calor del enlace, no
> media finca entera. La protección existe porque un robot que pierde las correcciones puede salirse de los
> límites, y cada exención es un lugar donde eso no puede evitarse.

Las protecciones que actúan sobre todo esto —pausar y reanudar el corte— están en la página de
**[Protecciones de seguridad y recuperación automática](Safety-Guards-and-Auto-Recovery-es)**.

## Un flujo de trabajo práctico

1. **Corta con normalidad una o dos semanas.** Deja que ambos mapas de calor se rellenen.
2. **Mira primero el Mapa de calor del enlace.** Cualquier zona mala de forma constante es un problema de
   colocación de la base o de terreno: arréglalo antes de ajustar nada más.
3. **Luego mira el Mapa de calor de precisión.** Las zonas persistentemente malas bajo los árboles o junto a la casa son
   física; planifica teniéndolas en cuenta.
4. **Fija límites de precisión por zona**: estrictos donde un error sale caro, laxos donde no.
5. **Exime los puntos muertos de LoRa confirmados**: los que el Mapa de calor del enlace muestra en rojo siempre, donde
   sabes que el robot sigue funcionando bien. Usa primero *Solo con caída total*; recurre a *Nunca pausar aquí*
   solo donde ni una caída total causa problemas.
6. **Activa las protecciones** en la ventana ⚙️ de cada mapa de calor, para que el robot pause de verdad en lugar de
   cortar a ciegas. Cada protección funciona por sí sola — no hace falta que nada esté activado en Ajustes, y la
   ventana muestra en directo lo que la protección ve y haría.
7. **Revisa el registro de caídas** después de cualquier incidente de «se ha vuelto a desconectar».

## Relacionado

- Números en vivo y el grabador RTK: **[Datos avanzados](Advanced-Data-Tab-es)**
- Qué pausa y reanuda el corte: **[Protecciones de seguridad](Safety-Guards-and-Auto-Recovery-es)**


## 🛰 Áreas flotante y sin posición *(v1.46)*

Dos colores extra junto a los tres de precisión, que se activan a la vez con **Mostrar áreas flotante / sin
posición**. Responden a una pregunta distinta de la de los colores de precisión: no *cómo de ajustada fue la posición*, sino
*si hubo siquiera una posición utilizable*.

- **Posición flotante** — el robot solo consiguió allí una posición parcial, de unos 40 cm en lugar de centímetros.
  Normalmente árboles, un muro o un tejado que reducen su visión del cielo.
- **Sin fix** — sin solución RTK: o nada en absoluto de los satélites, o solo GPS normal,
  con precisión de metros — igual de inútil para cortar hasta un límite.

**Los puntos sin posición nunca se registraban antes de la v1.46.** No tienen lectura de precisión que guardar, así que el
mapa simplemente los descartaba, lo que significaba que lo único que más merecía la pena ver era lo único que faltaba. Ahora se
registran, y **no** afectan a las cifras de precisión media y del peor caso que se muestran en los
ajustes del mapa de calor, porque nunca midieron precisión.

Los dos colores pintan **encima de** los colores de precisión, así que una zona sin posición nunca queda oculta debajo
de uno. También funcionan por su cuenta: desactiva el mapa de calor de precisión y deja estos activados, y solo se mostrarán las
áreas flotante y sin posición.
