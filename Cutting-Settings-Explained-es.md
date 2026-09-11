🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Los ajustes de corte explicados

Abre **Ajustes de corte** desde el mapa en la **[pestaña Resumen](Overview-Tab-es)**. Todo son
deslizadores (cómodos en el móvil), con una **vista previa en vivo del ángulo de corte** que dibuja las franjas de corte en tus
zonas mientras arrastras.

Un único botón **Guardar todos los ajustes** guarda todo el panel, y tus elecciones se **recuerdan**:
no vuelven a valores antiguos y sobreviven a un navegador nuevo.

> **Nada de aquí cambia un corte que ya está en marcha.** *(v1.47.1)* El robot guarda estos
> ajustes y los usa a partir del **siguiente** corte: así funciona la máquina, no es una limitación
> del Toolkit. Para probar un ajuste distinto en la hierba que estás cortando ahora: detén el corte, guarda y
> vuelve a iniciarlo. Versiones anteriores tenían un botón **Aplicar al robot** que daba a entender lo contrario; se ha
> eliminado, junto con la división entre ajustes «en vivo» y «de mapa».

---

## 🔑 La única regla que decide dónde va un ajuste

> **Nada seleccionado → los ajustes son GLOBALES, para todas las zonas.**
> **Zonas seleccionadas en el mapa → solo los valores que DIFIEREN del global se convierten en los ajustes
> personalizados de esas zonas.** Todo lo demás sigue al global.

Es la misma regla que usa la aplicación oficial. Abarca altura, velocidad, ángulo, patrón, corte cruzado,
separación, perímetro y ajustes de obstáculos.

**Guardar ajustes globales cuando algunas zonas están personalizadas te pregunta qué hacer** *(v1.51.7)*:
**Mantener personalizados** — cada zona conserva solo los valores que personalizó; todos los demás ajustes de cada
zona siguen al nuevo global. **Sobrescribir zonas** — los ajustes personalizados de las zonas se borran en el
robot para que todas las zonas usen el global, y un cuadro de resultado muestra lo que el robot conservó de verdad.

**El Toolkit y la aplicación oficial comparten un mismo conjunto de ajustes.** Ambos leen y escriben la misma
configuración global y las configuraciones por zona del robot, y gana el último guardado, por zona. Un global guardado
en el Toolkit aparece en la aplicación; un global cambiado en la aplicación lo recoge el Toolkit la próxima
vez que el robot envía su mapa.

Las zonas con ajustes distintos **se cortan juntas en una sola ejecución**: cada zona lleva sus propios ajustes
en el robot, así que la ejecución no tiene que dividirse.

Los ajustes por zona se ✅ **guardan en el robot**: separación entre pasadas, patrón, ángulo de corte cruzado, orden
de corte, vueltas y sentido del perímetro, vueltas de zonas prohibidas, detección de obstáculos, seguimiento del borde, descarga
exterior, altura de corte, velocidad de corte y velocidad de cuchillas se guardan todos en la zona que seleccionaste. Las zonas que
no has personalizado siguen tus ajustes globales y cambian con ellos. El **Escaneo de configuración del mapa**
(Ajustes → Avanzado) lista, para cada zona, lo que guarda por su cuenta y con qué cortará.

---

## Los ajustes de corte ✅

Son ajustes reales del robot, así que la aplicación oficial de Lymow también los ve. Todos se usan a partir de
tu siguiente corte.

| Ajuste | Notas |
|---|---|
| **Altura de corte** | La altura del plato. |
| **Velocidad de corte** | Lo rápido que conduce mientras corta. |
| **Separación entre pasadas** | **25 / 30 / 35 cm** — los valores que acepta el robot. |
| **Velocidad de las cuchillas** | **Eco · Estándar · Potencia · Turbo**, mostrada como cuatro botones con tu ajuste resaltado *(v1.47.1)* — ver más abajo. |

**Tránsito por pasillos** está al final del panel, bajo su propio encabezado: **altura del plato en pasillos**,
**detección de obstáculos en pasillos** (por defecto **Inteligente**) y **subir las ruedas omni**. Estos configuran
los propios pasillos, así que son para toda la máquina: se aplican tengas o no zonas seleccionadas. Los
guarda el Toolkit y se **vuelven a aplicar al inicio de cada corte**, así que no pueden revertir sin más
a los valores de fábrica del robot.

### La velocidad de las cuchillas es un nivel, no un valor de RPM

El robot acepta **cuatro niveles de cuchillas** — **Eco**, **Estándar**, **Potencia** y **Turbo**. Desde
la v1.47.1 son cuatro botones a lo ancho del panel con el que tienes activo resaltado, así que puedes
ver tu velocidad de cuchillas sin abrir nada.

El Toolkit muestra solo los nombres, a propósito. Versiones anteriores ofrecían un número de RPM (3000–6000),
que el robot limitaba a su máximo: es decir, la cuchilla funcionaba a **Turbo todo el tiempo**
independientemente de lo que pusieras. Eso está corregido; si pusiste unas RPM en una versión antigua, se migran al
nivel correspondiente.

(Las RPM **medidas** a las que la cuchilla gira realmente son una lectura aparte y real: están en
los diagnósticos de **[Datos avanzados](Advanced-Data-Tab-es)**.)

### Velocidad de cuchillas por zona ✅

Puedes fijar un nivel de cuchillas **por zona**, y se guarda en el robot con los demás ajustes de esa
zona, listo para el siguiente corte de esa zona.

---

## Los ajustes de mapa ✅ *(se guardan en el mapa cuando no hay zonas seleccionadas)*

Se escriben en el propio mapa, del mismo modo cuidadoso que lo hace la aplicación oficial:

> **El robot debe estar en reposo**, y **solo se escribe lo que cambiaste** (leer-fusionar-escribir), así que
> guardar un ajuste no puede reiniciar los otros por accidente.

| Ajuste | Opciones |
|---|---|
| **Ángulo de corte** | **Optimizado**, o un ángulo fijo de 0–180° |
| **Ángulo de corte cruzado** | El ángulo de cruce que usa el Damero |
| **Color de pintado del corte cruzado** | El color con el que el mapa pinta el barrido de cruce (v1.47) |
| **Transparencia del corte cruzado** | Cómo de transparente es ese color, para que puedas comparar los dos barridos (v1.47) |
| **Separación entre pasadas** | **25 / 30 / 35 cm** (los valores que acepta el robot) |
| **Orden de corte** | **Interior primero**, **Perímetro primero** o **Solo interior** |
| **Vueltas perimetrales** | Cuántas vueltas de borde |
| **Sentido del perímetro** | **Horario**, **Antihorario** o **Aleatorio** |
| **Vueltas al borde de zonas prohibidas** | Vueltas alrededor de las zonas prohibidas |
| **Evitar obstáculos** | Activado/desactivado |
| **Detección de obstáculos en el perímetro** | Activado/desactivado |
| **Seguimiento del borde** | **Precisa** o **Desplazamiento** |
| **Descarga exterior** | Activado/desactivado |

**Cada uno de estos se confirma en el robot después de escribirse**, incluidos los ajustes puestos en
su valor «desactivado» o cero. Eso importa: antes se descartaban en silencio de camino al
robot, así que elegir «Perímetro primero» (o desactivar algo) parecía guardarse pero nunca
se aplicaba de verdad. Si una escritura no se confirma, el Toolkit te lo dice en lugar de dar por hecho el éxito.

---

## 🎨 Patrón de corte ✅

| Patrón | Qué hace |
|---|---|
| **Zigzag** | El de ida y vuelta estándar. |
| **Damero** | Corte cruzado / a cuadros: dos pasadas que se cruzan, con el ángulo de cruce que elijas. |
| **Zigzag adaptativo** | Zigzag que se adapta a la forma de la zona. |

El patrón a cuadros se envía con la combinación exacta de ajustes que el robot necesita para trazar
correctamente las dos pasadas que se cruzan, verificado en una máquina real. Si el Damero nunca pareció
funcionarte antes, este es el motivo.

### Ver qué cubrió el barrido de cruce *(v1.47)*

Un corte cruzado corta la misma zona **dos veces, en dos direcciones**. Antes ambos se pintaban del mismo
verde, así que no había forma de saber si el segundo barrido se había saltado una franja.

El barrido de cruce se pinta ahora en **su propio color** —naranja por defecto— encima del primero.
Allí donde aún no ha llegado sigue mostrándose como cortado por debajo, así que un hueco destaca mientras
todavía merece la pena hacer algo al respecto.

Tanto el color como **cómo de transparente es** están justo al lado de la casilla **Corte cruzado**, aquí y
en el panel de multipasada. Es un único ajuste: cámbialo en cualquiera de los dos sitios y el otro le sigue. Baja
la transparencia para ver el primer barrido a través del segundo y compararlos.

Ambos colores permanecen en el mapa después del corte: a través de un corte completado, uno cancelado y una vuelta
a la estación. Iniciar un corte nuevo borra la pintura **solo de las zonas que ese corte va a cortar realmente**;
todo lo demás se queda como lo dejaste. El botón 🗑️ sigue borrándolo todo para ese robot.

> **Corregido en la v1.47.1:** en la v1.47.0 este color podía aparecer en un corte que **no** era un corte cruzado:
> el mapa pintaba de verde a medida que el robot cortaba, y luego recoloreaba parte de naranja detrás de la máquina.
> Estaba tratando un límite de pasada normal (del interior a las vueltas perimetrales, o el paso a la siguiente
> zona) como el inicio de un barrido de cruce. El color de cruce ahora solo se usa donde la zona está
> realmente configurada para corte cruzado. Si tienes naranja por esto, se borra solo cuando actualizas: tu
> cobertura no se ve afectada.

---

## ⧉ Corte multipasada (de recuperación) 🧰

Para hierba alta o crecida: corta las mismas zonas varias veces en una ejecución, bajando la hierba
de forma gradual en lugar de rasurarla. Todo el detalle en la página de la **[pestaña Resumen](Overview-Tab-es)**.

**Cada pasada lleva sus tres propios ajustes:**

| Por pasada | |
|---|---|
| **Altura de corte** | cómo de bajo va esa pasada |
| **Velocidad de corte** | más lento corta mejor la hierba espesa y es más suave con el motor de las cuchillas |
| **Velocidad de las cuchillas** | Eco / Estándar / Potencia / Turbo para esa pasada |
| **Separación entre pasadas** | cuánto separa sus líneas esa pasada (25/30/35 cm): más ancho al principio para despejar el grueso, más ceñido en el acabado |

Así, una ejecución de dos pasadas puede arrastrarse en la primera a Turbo y 4", y luego terminar más rápido y silenciosa
a 2". Tus ajustes normales se restablecen automáticamente cuando la ejecución termina.

**Las zonas más grandes que una carga funcionan.** Si la batería se agota a mitad de pasada, el robot se acopla,
recarga y termina esa pasada por sí solo (su comportamiento de Recarga automática y reanudación): la ejecución se mantiene
y la siguiente pasada se envía solo cuando la pasada actual termina de verdad. El Resumen muestra
«Pasada 1 de 2 en espera — recargando» mientras aguarda. Si la Recarga automática y reanudación está desactivada en el robot,
la ejecución espera en la estación hasta que reanudes tú mismo la pasada sin terminar.

### Corte cruzado en una pasada

Configúralo **en el propio panel de multipasada**, bajo Perímetro (borde): marca **Añadir una pasada cruzada
(damero)** y elige:

- **Solo la última pasada** — la elección habitual. Las pasadas normales bajan la hierba; la pasada de acabado se
  corta en cruz a tu altura final.
- **Solo la primera pasada**
- **Cada pasada**

El ángulo de cruce se ajusta ahí mismo también. Una pasada de corte cruzado cambia automáticamente al ángulo de corte
**Optimizado**, porque el patrón a cuadros lo necesita en este robot: un ángulo fijo hace que
corte una pasada y se acople. Tu patrón normal se restablece cuando la ejecución termina.

El **ángulo de corte de la pasada normal** permite que las pasadas no cruzadas usen un ángulo fijo incluso mientras estás
haciendo corte cruzado, y **Cortar cada pasada con un ángulo distinto** despliega las pasadas *a partir de* tu ángulo (no
desde 0°). Esa casilla solo no está disponible cuando no hay nada desde lo que rotar: un ángulo Optimizado sin
pasada de corte cruzado.

## 🔄 Ajustar el desplazamiento del ángulo de corte — no marcar nunca dos veces las mismas franjas 🧰

Junto a **Multipasada**, en la pestaña Mapa, está **Ajustar el desplazamiento del ángulo de corte**. Actívalo y el robot
**desplaza un poco su ángulo de corte después de cada corte completado**, así que nunca corta dos veces seguidas en la misma
dirección — el acabado se iguala y es menos probable que se marquen rodadas.

Funciona **por zona, exactamente como cualquier otro ajuste de corte**: **selecciona zonas** en el mapa para fijarlo
solo en esas zonas, o **no selecciones nada** para fijar el **valor por defecto de todas las demás zonas**. Una zona que
hayas personalizado siempre prevalece sobre el valor por defecto.

- **Girar cada corte en** — cuántos grados girar cada corte (**1–179°**). El ángulo da la vuelta a los 180°.
- Una zona puesta en **Optimizado** rota a partir de la dirección que el robot elegiría, así que incluso las zonas
  con ángulo automático varían.
- Las zonas en **Damero** y **Zigzag adaptativo** se dejan como están — esos patrones eligen su propia
  dirección.
- **Restablecer rotación** devuelve cada zona afectada a su ángulo original; la rotación continúa después desde ahí.

Se ejecuta **en lugar de** una multipasada de recuperación, no junto con ella. El **[programador](Calendar-and-Scheduling-es)**
tiene la misma idea para los cortes recurrentes: **Girar el ángulo de corte en cada ejecución** ahora te deja elegir la rotación
por ejecución (1–179°) en lugar de un 30° fijo.

## Recetas prácticas

**«Se me ha ido de las manos el césped.»**
Multipasada, 3 pasadas, alturas escalonadas hacia abajo (p. ej. alta → media → tu altura normal), marca
*Cortar cada pasada con un ángulo distinto*, Perímetro = *Solo la última pasada*.

**«Quiero franjas que no marquen un patrón en el césped.»**
Activa **Ajustar el desplazamiento del ángulo de corte** en la pestaña Mapa y elige cuántos grados girar cada corte; o para los
cortes programados, usa en el **[programador](Calendar-and-Scheduling-es)** la opción **Girar el ángulo de corte en cada ejecución**
con la rotación que quieras.

**«Una zona es basta y otra es una joya.»**
Selecciona la zona basta → pon una altura de corte mayor, cuchillas a Potencia, separación más ancha → Guardar. No selecciones
nada → pon tus ajustes normales como valor global por defecto → Guardar (elige **Mantener personalizados** cuando
te pregunte). Ambas zonas se cortan en una ejecución, cada una con sus propios ajustes.

**«Rasura cerca del borde.»**
Prueba **Seguimiento del borde: Desplazamiento** y menos vueltas perimetrales, y comprueba la altura de corte en esa zona
en concreto.

**«No aparece el aspecto a cuadros.»**
Patrón = **Damero**, y pon un **ángulo de corte cruzado** claramente distinto del ángulo de corte
principal (45–90° de diferencia se aprecia mejor).


## ¿Aparece en las vistas previas un patrón que nunca seleccionaste?

El robot conserva sus ajustes hasta que algo los reescribe, así que un corte cruzado que configuraste hace
mucho (en el Toolkit o en la aplicación oficial) puede seguir GUARDADO en el robot aunque nada
en el Toolkit lo seleccione. Desde la v1.51.1 las vistas previas y el cuadro de patrón muestran ese estado
guardado con honestidad. Para borrarlo: deselecciona todas las zonas, abre Parámetros de corte, elige **Zigzag**,
**Guardar**: el robot se reescribe y todas las vistas previas quedan limpias, de forma permanente.
