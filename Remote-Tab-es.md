🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Pestaña Control remoto

Mira a través de la cámara del robot y condúcelo tú mismo.

> ⚠️ **Cuchillas.** El giro manual de las cuchillas mueve cuchillas de verdad. Mantén alejados a personas, mascotas y manos, y
> nunca lo hagas con el robot boca arriba o levantado. Consulta
> **[Seguridad y aviso legal](Safety-and-Disclaimer-es)**.

## Cámara en directo y conducción 🧰

Mira la cámara en directo y conduce con un joystick en pantalla. Las **flechas solo se desbloquean cuando la
cámara está realmente en directo**, así que siempre puedes ver adónde lo mandas. Gira el móvil —
o pulsa el botón **⛶** sobre la imagen en un ordenador — para una vista a pantalla completa con un minimapa
de posición. En el móvil es la **pantalla completa real** de tu teléfono (las barras del navegador desaparecen;
el iPhone puede pedir un toque). Si el móvil sale de pantalla completa — teclado, notificación, un
deslizamiento accidental — un botón **⛶** centrado sobre la imagen te devuelve directamente. Pulsar
**✕ Salir** te mantiene fuera hasta que vuelvas a girar el móvil o toques **⛶** tú mismo.

La **velocidad de conducción** se ajusta ahí mismo, en la pestaña Control remoto.

> **Nota sobre la «velocidad de desplazamiento»:** la velocidad de *corte* del robot se fija al inicio de un corte, no
> en directo. No existe ningún comando por la nube para cambiar lo rápido que avanza a mitad de un corte — ese es
> solo por Bluetooth en la aplicación oficial — así que el toolkit no finge ofrecerlo. La velocidad de conducción
> de la pestaña Control remoto controla la conducción manual, y la velocidad de corte vive en
> **[Ajustes de corte](Cutting-Settings-Explained-es)**.

## Wi-Fi frente a 4G — y tu factura de datos

La cámara transmite tanto si el robot está en la **Wi-Fi** de casa como fuera, en **4G/datos móviles**.

- **Usa primero la Wi-Fi** (sin datos móviles) y pasa al 4G por sí sola, volviendo
  a la Wi-Fi en cuanto el robot vuelve a ser accesible por ella.
- El estado **siempre te dice en cuál estás**, para que sepas cuándo estás gastando
  datos móviles.
- **Fuera de casa, o cuando el enlace directo no se forma, la imagen llega «a través del Toolkit»** (v2.1.8): el
  Toolkit toma la cámara del cortacésped por tu red de casa y te la retransmite por su propia conexión con sesión
  iniciada — a través del enlace para fuera de casa, Home Assistant y Nabu Casa. Las páginas seguras la descodifican
  por software, los iPhone la reproducen como HLS de Apple, y un PC con Windows en una página `http://` normal
  (Home Assistant en la LAN, `http://<address>:8787`) la reproduce por WebRTC a través del puerto **8788**
  (UDP + TCP) del equipo del Toolkit, que el instalador de Windows abre. Cuando el relé no puede mostrar imagen,
  el estado dice exactamente por qué.
- Un control **Enlace de cámara** (**Auto / Wi-Fi / 4G**) te permite forzarlo. Déjalo en **Auto**,
  o elige **4G** si tu robot solo funciona con datos móviles. Está en ambas vistas de cámara, en pantalla
  completa y en cada cámara de la cuadrícula — un ajuste por cortacésped, guardado en el servidor, así que es
  el mismo en cada dispositivo desde el que inicies sesión y siempre vuelve a tu última elección. Un
  cortacésped que nunca ajustaste usa Auto.
- **Los niveles de señal son suyos** (v2.1.5). Por defecto la imagen reconecta cuando el WiFi del cortacésped marca -70 dBm o mejor, y Auto deja el WiFi cuando la imagen pierde aproximadamente la mitad de sus fotogramas. Si su cortacésped trabaja con una señal más débil en parte del jardín, abra **Ajustes → Cámara** y mueva los controles: el nivel de reconexión WiFi (-95 a -65 dBm), una señal 4G mínima opcional antes de cada reintento 4G, la regla con la que Auto deja el WiFi (fotogramas perdidos por segundo, o un nivel de señal WiFi) y el nivel al que Auto vuelve. Se ajustan por cortacésped y se guardan en el Toolkit, así que cada dispositivo desde el que inicie sesión usa los mismos niveles y una actualización los conserva. Una línea en vivo muestra la señal actual del cortacésped mientras elige.

> ### 📍 Dónde instalas el toolkit importa — solo para la cámara
> Todo lo demás pasa por la nube, así que el toolkit puede vivir en **cualquier ordenador siempre encendido
> con internet**. La única excepción es la **vía gratuita de cámara por Wi-Fi**, que solo funciona cuando
> el toolkit está en la **misma red que el robot**. Instálalo en otro sitio y la cámara
> **usará siempre 4G — eso son datos móviles de la SIM de tu robot**. Para la mayoría, ejecutarlo
> en casa junto al robot es lo mejor: cámara gratis por Wi-Fi en casa, 4G solo cuando el robot
> se sale del alcance de la Wi-Fi.

### Si la cámara no arranca

- **¿La cámara por Wi-Fi siempre acaba pasando al 4G? Revisa primero los ajustes de multidifusión de tu router.** La
  imagen por Wi-Fi es un enlace directo entre tu móvil/PC y el robot, y se encuentran entre sí
  mediante multidifusión. Activa **multicast routing** (LAN → IPTV) *y* **IGMP Snooping**
  (Wireless → Professional). Con cualquiera de los dos desactivado, la cámara por Wi-Fi nunca podrá conectar — ni en el
  Toolkit *ni* en la aplicación oficial de Lymow — mientras que el 4G sigue funcionando. Consulta
  **[Solución de problemas](Troubleshooting-es)** para ver un ejemplo que se sabe que funciona.
- El robot tiene que estar **despierto**. Una cámara que dice «arrancando…» y nunca llega es casi
  siempre un robot dormido o acoplado con la cámara sin alimentación — despiértalo y prueba con el
  robot fuera de la estación.
- El arranque por 4G se vigila: si no llega vídeo, reintenta **una vez** automáticamente y después
  te dice claramente que no pudo arrancar, en lugar de quedarse girando para siempre.
- Una transmisión que se corta a mitad dice **«conexión perdida»** en lugar de parecer que sigue
  arrancando.

Más en **[Solución de problemas](Troubleshooting-es)**.

## Sigues viendo lo que está haciendo el robot 🧰

El robot informa solo de **un** estado a la vez, así que en cuanto tomas el control remoto informa de
«Control remoto» y nada más — eso antes ocultaba si estaba cargando, o si había un corte
en espera aguardándote.

El Toolkit muestra ahora el estado **real** mientras conduces:

- **Cargando** o **Cargado** cuando está en la estación tomando corriente.
- **Volviendo a la estación** cuando va de camino a casa a recargar.
- **Corte en espera** cuando hay un corte sin terminar debajo — con **Reanudar** todavía disponible.
- **Esperando** cuando de verdad no está pasando nada más.

El código de estado en bruto se sigue mostrando debajo, así que no se te oculta nada.

Un **⚡ rayo de carga** también aparece junto a la batería allí donde se muestre la batería. El robot informa de
la carga por separado de su estado, así que el rayo se mantiene correcto en control remoto, de camino a la
estación y a mitad de un corte — no lo puede enmascarar el modo en el que estés.

---

## Giro manual de las cuchillas 🧰

Haz girar las cuchillas a demanda a la velocidad que elijas — **Eco, Estándar, Potencia, Turbo** — lo cual es práctico
para comprobar que el motor de las cuchillas está bien.

> ### 🛟 Regla de seguridad integrada
> **En la pestaña Control remoto, las cuchillas solo giran mientras está llegando una imagen de la cámara en directo.** Si el
> vídeo se detiene — conexión caída, página cerrada, fallo de la cámara — las cuchillas se detienen. Esto lo
> impone el propio toolkit, no el navegador, así que cerrar el portátil o perder la Wi-Fi
> no puede dejar las cuchillas girando en una máquina que nadie está mirando.
>
> Esto se aplica solo al giro **manual** de las cuchillas. El corte autónomo normal no se ve afectado.

**La velocidad de las cuchillas es un nivel, no una cifra de rpm.** El robot acepta cuatro niveles — Eco, Estándar,
Potencia, Turbo — así que el toolkit muestra nombres en lugar de valores de rpm inventados. (Las rpm *medidas*
a las que la cuchilla está girando de verdad se ven en el diagnóstico de
**[Datos avanzados](Advanced-Data-Tab-es)**.)

**Lo que ves es lo que están haciendo las cuchillas.** El indicador de velocidad de las cuchillas muestra el estado real
del robot, no lo que esté seleccionado en el desplegable — elegir Turbo y no pulsar Aplicar no
afirma que las cuchillas estén en Turbo. Cuando la velocidad realmente no se puede conocer mientras las cuchillas
giran en manual, el toolkit **las detiene** en lugar de mostrarte un valor desconocido.

### Controles sobre la cámara a pantalla completa (solo en la pestaña Control remoto)

Conducir a mano ya no significa salir de la imagen. En la vista a pantalla completa de esta pestaña tienes:

- **Botones de velocidad de las cuchillas** en el lado derecho, junto al joystick — Eco, Est., Pot., Turbo y **Apagar**.
  Si las cuchillas ya están girando, tocar una velocidad la cambia de inmediato. Si están apagadas,
  tocar una **las arranca**, así que pregunta antes y sigue necesitando la cámara en directo.
- **Velocidad de conducción** y **altura de corte** en la parte inferior. La velocidad de conducción se aplica al instante (no se
  envía nada al robot hasta que realmente lo diriges); la altura de corte se envía cuando sueltas el deslizador.
- **Botones de tarea** — **Reanudar / Pausar**, **Estación** y **Cancelar tarea** — para que puedas detener, enviar a la estación o reanudar el robot sin salir del vídeo. Si el robot se ha detenido por un error, un banner te dice por qué y el botón Estación se convierte en **⚠ Borrar error**. Estos mismos botones están también en la cámara emergente de la página Vista general, que ya no es solo de visualización.

**El control remoto borra un error por ti.** Un robot detenido por un error no se moverá cuando muevas el joystick hasta que el error se borre. Desde **v1.53.0**, abrir la cámara para conducir el robot a mano borra automáticamente un error que lo había detenido, así que se mueve en cuanto lo diriges — recibes un mensaje que te avisa de que ha ocurrido.

Desde la **v1.50.2** el deslizador de altura de corte **sigue el estado del robot** — muestra la altura de corte, de pasillo o
de estación que el robot está usando realmente, y se aplica en el robot cuando arranca la cámara remota. Un
interruptor opcional **Recordar mis ajustes de Control remoto** usa en su lugar la altura que aplicaste aquí por última vez. El
plato nunca se mueve mientras un corte está en marcha.

**Apagar** detiene las cuchillas y sale del control remoto — la cámara sigue transmitiendo y el
joystick sigue activo, así que moverlo te devuelve directamente a él.

### Quitar los controles de en medio *(v1.49)*

Tras unos segundos sin tocar nada, los interruptores del mapa y la barra de Conducción/Plato **se desvanecen**, para que no veas
nada más que la cámara. **Usar el joystick los quita de inmediato** — que es cuando más necesitas
ver adónde vas. Un toque en la imagen los devuelve al instante, y **Mantener los controles visibles**
(junto a los interruptores del mapa) desactiva el desvanecimiento para siempre.

Los **botones de las cuchillas, Salir y la línea de estado en directo nunca se desvanecen.** Un control de parada en una máquina con
cuchillas girando se queda donde puedas alcanzarlo.

Cuando el vídeo no llena la pantalla, los interruptores del mapa se colocan en la franja negra de al lado en lugar de
sobre el césped, y la barra de Conducción/Plato queda en el borde inferior, donde el propio plato del robot
ya tapa la vista.

**Velocidad máx. de conducción** está con el resto de ajustes del robot, y es la velocidad a la que el robot avanza cuando
empujas el joystick. No es la velocidad de corte — esa se fija por zona en
**[Ajustes de corte](Cutting-Settings-Explained-es)**.

## Conectividad ✅

También están en la aplicación oficial, así que son ajustes reales del robot:

- **Enlace 4G / móvil de respaldo** — activa o desactiva el enlace móvil del robot.
- **Luz** — el botón redondo 💡 de la cámara enciende o apaga las luces. Muestra lo que informa el
  **propio robot**: tu toque se mantiene hasta que un informe posterior del propio robot coincida, y si el
  robot pierde la orden el Toolkit la reenvía, hasta tres veces, antes de mostrar el estado del robot
  e indicarlo en el registro de eventos. Los toques rápidos terminan donde los dejó tu último toque, y el botón
  late mientras una orden está en camino. Un botón discontinuo significa que el robot aún no ha informado de su luz
  y se le está preguntando. **Mientras el robot carga en la estación mantiene su propia luz apagada**, así que un
  toque en ese momento responde «Las luces se quedan apagadas durante la carga» en lugar de enviar la orden; en Esperando, mientras
  corta y en control remoto la luz funciona. El robot enciende su luz en cada viaje de vuelta a la
  estación; el Toolkit nunca la apaga: el robot la necesita para ver la estación. *(v2.6-beta)*

El mismo botón está junto al estado del robot en el **[Resumen](Overview-Tab-es)**. Para luces
con temporizador, consulta **Conducir de noche con luces** en **[Ajustes](Settings-Tab-es)** — esa programación
se guarda en el propio robot.
