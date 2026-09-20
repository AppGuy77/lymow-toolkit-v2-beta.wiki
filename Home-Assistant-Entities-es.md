🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Tu robot en Home Assistant

Aquí hay dos cosas distintas que comparten el nombre «Home Assistant», y conviene saber cuál
quieres:

| | Qué es |
|---|---|
| **[La aplicación (complemento)](Install-Home-Assistant-es)** | Todo el panel del Toolkit, ejecutándose en tu máquina de Home Assistant. |
| **Esta página** | Publica tu robot **dentro** de Home Assistant como un dispositivo con entidades sobre las que puedes automatizar. |

Funcionan juntas, y puedes usar cualquiera de las dos por separado. Esta página trata de la segunda.

---

## Qué obtienes

Un dispositivo con unas **70 entidades**: batería, estado y errores, posición RTK, precisión, satélites
y antigüedad de las correcciones, WiFi o 4G con intensidad de señal, altura de corte, velocidad de cuchillas y de desplazamiento, área,
tiempo y progreso de la sesión, totales acumulados, inventario de mapas, firmware y números de serie.

**RTK fix** es el veredicto del Toolkit, no el indicador en bruto: el indicador de posicionamiento del cortacésped, elevado por la lectura reciente del propio receptor RTK cuando dice Fijo o Flotante, el mismo valor que juzga la protección de precisión (v2.2.2). El indicador en bruto sigue ahí como **Position quality**.

Las dos más útiles son **Zona actual** y **Pasillo actual**. El robot no informa de ninguna de las dos — el
Toolkit las deduce de su posición sobre tu mapa. Donde las zonas se solapan, Zona actual es la zona que se está cortando — la zona que el corte en curso seleccionó y aún no ha terminado — no cualquier polígono que casualmente contenga al robot. Que **En el pasillo de la estación** se active es un
disparador limpio para la puerta del garaje, mucho mejor que adivinarlo solo por el estado.

Activar el **control** (desactivado por defecto) añade: Volver a la base, Volver y cancelar, Cancelar tarea, Borrar error,
Autocomprobación, un interruptor WiFi/4G, un interruptor de Luces, un control de Altura de corte y botones
de conducción. **El restablecimiento de fábrica nunca se expone.**

> Desde la v1.50.2 no hay una entidad de cámara ni un interruptor de Cámara separados — la cámara en directo vive en la
> tarjeta de control remoto del panel (la propia pestaña Control remoto del Toolkit, incrustada más abajo). Si tenías la antigua
> entidad de cámara, al actualizar se elimina por ti.

---

## Necesitas un bróker MQTT

Home Assistant se comunica con dispositivos como este por MQTT, así que necesitas un bróker. La opción habitual es la
aplicación **Mosquitto broker**, instalada desde la tienda de Home Assistant igual que cualquier otra aplicación.
Apunta el usuario y la contraseña que le des.

---

## Configurarlo

**Ajustes → Home Assistant** en el Toolkit.

1. Activa **Publicar en Home Assistant**.
2. Rellena la dirección, el puerto, el usuario y la contraseña de tu bróker.
3. Opcionalmente marca **Permitir que Home Assistant controle el robot**. Déjalo desactivado si solo quieres
   lecturas — con él desactivado, los botones e interruptores no se publican en absoluto.
4. Pulsa **Guardar**.

Solo con eso ya tienes el dispositivo y sus entidades: Home Assistant los descubre por sí mismo, y
no hay que escribir nada de YAML.

### Deja que el Toolkit haga el resto

En la parte superior del mismo panel está **Configurar Home Assistant**. Pega un token de acceso, pulsa el botón,
y hará lo siguiente:

- **instalar y arrancar el bróker Mosquitto** y crear su usuario — no necesitas para nada el paso «Necesitas
  un bróker MQTT» de arriba
- añadir la **integración MQTT** a Home Assistant
- clasificar el robot en un área **Lawn**
- construir un **panel** para el robot

Primero **comprueba lo que ya tienes** y lo lista, y luego hace solo lo que falta — así que pulsarlo
de nuevo en una instalación que funciona lleva unos segundos. Cada paso muestra el **tiempo restante**, y el trabajo
se ejecuta en el propio Toolkit: puedes salir de la página, cambiar de pestaña o recargar y continúa. En una
Raspberry Pi la primera ejecución tarda unos minutos, casi todos instalando el bróker.

**Obtener un token:** en Home Assistant, pulsa tu nombre de usuario al final de la barra lateral, abre
la pestaña **Seguridad**, baja hasta **Tokens de acceso de larga duración** y pulsa **Crear token**. Cópialo
y pégalo en el Toolkit. Se guarda solo en tu máquina.

**La dirección** puede dejarse en blanco — usa `homeassistant.local` en el puerto `8123`. Escribe una dirección IP en su lugar si
ese nombre no se resuelve en tu red. No necesitas averiguar si usa HTTPS —
el Toolkit prueba ambos y se queda con el que responda.

Pulsa el botón de nuevo siempre que quieras. **Actualiza** lo que ya está en lugar de hacer
copias, así que es seguro volver a ejecutarlo tras una actualización — y si tienes varios robots, cada uno recibe
su propio panel, con el nombre del robot.

---

## El panel que construye

Sensores, controles y — en la parte superior — la propia **pestaña Control remoto** del Toolkit: la cámara en directo con
el joystick encima, la telemetría que importa mientras conduces, las luces y los mismos controles de
altura de corte y cuchillas que tienes en el Toolkit. Volver a la base y Cancelar funcionan mientras conduces,
y **Detener** sale del control remoto en lugar de dejar el robot en él.

> ### ⚠️ Las cuchillas y la cámara
> Igual que en el Toolkit, la conducción remota solo se desbloquea mientras llega la imagen de la cámara en directo,
> y las cuchillas se detienen solas si esta se interrumpe. Consulta
> **[Seguridad y aviso legal](Safety-and-Disclaimer-es)**.

### Si accedes a Home Assistant por HTTPS

Un navegador no mostrará una página `http` dentro de una `https` — no hay forma de evitarlo, ni ningún
ajuste que lo cambie. Así que cuando tu Home Assistant se publica por `https` (un nombre DDNS, un
proxy inverso, Nabu Casa), la tarjeta de control remoto usa tu **enlace para fuera de casa**, que es
`https`. El Toolkit lo deduce por sí mismo preguntando a Home Assistant cómo se accede a él.

Si el **Acceso remoto** está desactivado no hay ninguna dirección `https` que usar, así que la tarjeta se omite
y el informe de configuración te dice por qué. Todo lo demás — sensores, botones, altura de corte —
sigue funcionando. Vuelve a activar el Acceso remoto y la tarjeta reaparece sola.

---

## Notificaciones al móvil

Con **Publicar en Home Assistant** activado, el Toolkit envía cada movimiento del robot como notificación push a la app de Home Assistant de tu móvil: empezó a cortar, llegó a una zona seleccionada para el corte y empezó a cortarla (las zonas que solo atraviesa de camino no se anuncian), zona terminada, hitos de progreso, corte terminado con los totales, vuelve a la estación, de vuelta en la estación, carga completa, en pausa, errores con el nombre del fallo, atascado, levantado, sin conexión — más lo que hizo el propio Toolkit (un inicio programado, una reanudación automática, una pausa por RTK o por guarda del enlace, una vuelta a la estación por batería baja, una parada de seguridad). Cada mensaje nombra al robot, así que una flota se lee «Johnny 5: de vuelta en la estación, cargando (62%)».

Pasan por el propio Home Assistant hacia cada móvil que tenga la app Home Assistant Companion (en el complemento no hace falta ningún token de acceso). En **Ajustes → Home Assistant → Notificaciones al móvil** eliges los móviles, activas o desactivas los cuatro grupos de eventos, fijas los hitos de progreso y el nivel de carga completa, y pulsas **Enviar una notificación de prueba** para ver exactamente lo que respondió Home Assistant.

**Cada notificación tiene su propio interruptor** (v2.2.0). **Elegir notificaciones…** abre la lista completa de los 66 mensajes que el Toolkit puede enviar: una fila por mensaje, no solo los cuatro grupos, cada uno con su propio interruptor, el texto exacto que mostrará el móvil y un botón **Probar** que envía ese mensaje a tus móviles ahora mismo. «Activar todas» / «Desactivar todas» por grupo, «Predeterminados» y un cuadro de búsqueda; el contador que hay junto al botón indica cuántas están activadas. Es una sola lista para toda la cuenta, guardada en el Toolkit, así que todos los navegadores ven lo mismo. Un mensaje solo se envía cuando «Notificaciones push a la app de Home Assistant» está activado, su grupo está activado y su propio interruptor está activado; la entidad de evento sigue disparándose con cada evento. Los mensajes, sus botones de acción y los textos de ejemplo llegan en el idioma configurado en Ajustes. Los botones **Pausar, Reanudar, Estación, Cancelar tarea y Borrar error** van en la notificación y usan el mismo camino de órdenes que los botones del panel, así que necesitan **Permitir que Home Assistant controle el robot**. Cada evento dispara además una **entidad de evento** de Home Assistant por robot, para tus propias automatizaciones y avisos por altavoz.

Los mensajes del propio cortacésped también se envían — lluvia detectada, carga anómala, bloqueo por geovalla, nuevo firmware, su propio inicio programado, en la estación por un error — cada uno con su propia fila en la lista, en el grupo al que pertenece.

Las notificaciones no dependen del registro de eventos: se envían aunque «Registrar eventos» esté desactivado.

---

## Empezar de cero — Borrar datos

Junto a Configurar está **Borrar datos**. Elimina todo lo que el Toolkit puso en Home Assistant — la integración
MQTT, el panel de este robot (y su antigua entidad de cámara, si aún la tienes), el área Lawn, el usuario que creó y el
complemento Mosquitto — y después borra los ajustes del bróker, la dirección y el token guardados en tu máquina. Pregunta
antes y lista exactamente lo que va a eliminar.

Tu robot, sus mapas y su historial nunca se tocan, y nada más en Home Assistant se
toca. Conecta el robot antes de usarlo si quieres que el panel también se elimine — esos
llevan el nombre de un robot concreto, así que solo puede encontrarlos cuando hay uno conectado.

## ¿Problemas?

**«Home Assistant already has an MQTT integration…»** — Home Assistant solo permite una integración
MQTT, y ninguna de las entidades de tu robot llegó por la que tiene, así que apunta a un
bróker distinto. Elimínala en **Ajustes → Dispositivos y servicios → MQTT** y pulsa Configurar de nuevo.
Si acabas de activar la publicación, espera unos segundos y reintenta primero.

**No aparece nada en Home Assistant** — comprueba que **Publicar en Home Assistant** está activado y que el panel
dice conectado. La dirección del bróker, el usuario y la contraseña son los sospechosos habituales.

**Faltan los botones y los interruptores** — **Permitir que Home Assistant controle el robot** está desactivado.
Con él desactivado no se publican en absoluto, así que no hay nada que encontrar en Home Assistant.

**«Home Assistant rejected the token»** — los tokens pueden revocarse y no sobreviven a algunas restauraciones.
Crea uno nuevo y pégalo de nuevo.

**«Not connected. Check the address, port, username and password.»** — normalmente el usuario del bróker se ha
borrado en Home Assistant. Pulsa **Configurar Home Assistant** de nuevo: detecta que el usuario ya no
funciona, crea uno nuevo y se vuelve a conectar. Un bróker tuyo nunca se toca.

Más en **[Solución de problemas](Troubleshooting-es)**.
