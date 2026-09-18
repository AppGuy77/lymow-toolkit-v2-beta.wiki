🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Solución de problemas

Empieza por aquí. La mayoría de los problemas caen en uno de estos grupos.

---

## El mapa se ve mal, o mi robot no aparece en él

**Antes de la v1.49.1**, si el mapa del propio robot aún no había llegado, el Toolkit podía dibujar una **copia de seguridad
que guardaste antes** — a veces de hace meses — sin nada que la identificara como tal. Ya no lo hace:
las copias de seguridad solo se usan para restaurar. Si el mapa no se puede mostrar, el Toolkit ahora te dice por qué
(dormido, reconectando, otra aplicación reteniendo la conexión de tu cuenta a la nube, o una sesión caducada),
y cuando muestra la copia de tu cuenta de Lymow dice qué antigüedad tiene esa copia.

**Un icono del robot ausente** en un mapa por lo demás correcto era un fallo distinto, corregido también en la v1.49.1: un
robot aparcado en el punto de origen de su mapa informaba de su posición de una forma que el mapa descartaba. Si el icono
sigue sin aparecer después de actualizar, el mapa dirá ahora que no se ha informado de ninguna posición — algunos
robots solo informan de una mientras cortan.

## «Refresh Token has expired» / el Toolkit parece conectado pero nada funciona

Tu inicio de sesión en Lymow se ha agotado. La nube de Lymow da a cada inicio de sesión una duración de alrededor de un mes y
nada de lo que hay aquí puede prolongarla.

**Desde la v1.49** el Toolkit lo dice y muestra la pantalla de inicio de sesión por sí solo, con tu correo y tu
región rellenados — inicia sesión y listo. Marca **Mantener la sesión iniciada** ya que estás y no
volverá a preguntar ([cómo se protege eso](First-Run-and-Sign-In-es)).

**En la v1.48.2 y anteriores** no tenía forma de decírtelo: la lista de robots fallaba, los botones no hacían nada,
y la solución era **Cerrar sesión** (arriba a la derecha) y volver a iniciar sesión — la única acción que borraba el inicio de sesión
guardado.

Nada en el robot se ve afectado, y tu enlace guardado para fuera de casa sigue funcionando, así que puedes iniciar
sesión desde donde estés.

## 🌐 No puedo abrir el panel en absoluto

**1. ¿Está realmente en ejecución?**

| Plataforma | Comprobación |
|---|---|
| Windows | `Get-Service LymowToolkit` en PowerShell — o usa el icono de **Lymow Tray** |
| Linux | `sudo systemctl status lymow` |
| macOS | ¿sigue abierta la ventana de Terminal de `./lymow`? |
| Docker | `docker compose ps` y `docker compose logs --tail 50` |
| Home Assistant | la página del complemento debe decir **Iniciado** |

**2. ¿Puede el propio host acceder a él?**

```bash
curl -v http://localhost:8787
```

- **Funciona en local, falla desde otros dispositivos** → cortafuegos o IP incorrecta → sección de abajo.
- **Falla también en local** → revisa los registros:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / la pestaña **Registro** del complemento
  - Busca `Uvicorn running on http://0.0.0.0:8787` — si esa línea falta, nunca
    arrancó, y el error que hay encima dice por qué.

**3. ¿Usas Docker y funciona en `localhost` pero lo rechaza desde tu móvil?**
Casi seguro que estás usando el archivo compose equivocado. Linux/NAS/Pi usan `docker-compose.yml`;
Docker Desktop en macOS/Windows usa `docker-compose.desktop.yml`. Consulta
**[Instalar con Docker](Install-Docker-es)**.

---

## 📱 Funciona en el ordenador, no desde mi móvil

1. **¿Dirección correcta?** Usa la **IP de LAN** del ordenador, no `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Ajustes del Sistema → Wi-Fi → Detalles (macOS).
2. **¿La misma WiFi?** A los móviles les encanta cambiar en silencio a datos móviles, o a una red de invitados
   aislada del resto de la LAN.
3. **Cortafuegos** — el culpable habitual:
   - **Linux:** `sudo ufw status verbose`; si el 8787 no está permitido:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** acepta el aviso de Docker/Windows, o en un PowerShell con permisos elevados:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (El instalador `.msi` añade estas reglas por ti — si las quitaste, esto las vuelve a poner.
     El 8788 lleva la imagen de la cámara por WiFi a los navegadores de otros PC de tu red).
   - **macOS:** Ajustes del Sistema → Red → Firewall → permitir conexiones entrantes.

---

## 🔑 Problemas de inicio de sesión

**Mi robot no aparece en la lista.**
Nueve de cada diez veces es la **región equivocada**. Usa **Cerrar sesión** en la cabecera y vuelve a iniciar
sesión eligiendo **Estados Unidos**, **Europa**, **Sídney** o **Hong Kong** — la que corresponda a donde se creó tu cuenta
de Lymow.

**Iniciar sesión con Google o con Apple no termina.**
- ¿Lo estás viendo desde un **móvil u otro ordenador**? El navegador de inicio de sesión se ejecuta en el **ordenador
  del toolkit**, así que el gestor de contraseñas de tu móvil no puede rellenarlo — escribe la contraseña una vez.
- **Apple desde un móvil u otro ordenador:** usa el correo y la contraseña de tu cuenta de Apple más el
  código de 6 dígitos. La opción **Iniciar sesión con iPhone** de Apple solo se ofrece cuando inicias sesión en el
  propio ordenador del toolkit.
- Que la ventana de inicio de sesión **se cierre sola** es normal. Vuelve a la pestaña del toolkit; normalmente
  ya tienes la sesión iniciada.
- En un **servidor Linux sin pantalla**, el inicio de sesión usa un Chromium en la propia máquina. Si no se pudo instalar,
  usa **correo/contraseña** en su lugar — no necesita nada de esto.
- Consulta **[Primer arranque e inicio de sesión](First-Run-and-Sign-In-es)**.

**He olvidado la contraseña del panel.**
Usa **¿Has olvidado la contraseña?** en la pantalla de bloqueo. Borra la contraseña para que puedas establecer una nueva y, por
seguridad, también cierra la sesión de tu cuenta de Lymow en el toolkit — para que nadie pueda llegar a tu robot solo con
una contraseña nueva. Después vuelves a iniciar sesión en Lymow; tus mapas, copias de seguridad y ajustes se conservan.

Hasta que vuelvas a iniciar sesión en Lymow, los cortes programados y las protecciones de seguridad están detenidos.

---

## 🔌 «Otra aplicación está usando esta cuenta» / se desconecta continuamente

**La nube de Lymow permite una conexión por cuenta.** Si la aplicación oficial del móvil, una segunda
instalación del toolkit (digamos un NAS *y* un complemento de Home Assistant) u otra integración tienen la sesión iniciada
al mismo tiempo, se turnan para expulsarse mutuamente.

El toolkit lo detecta y lo gestiona con elegancia — lo dice en la cabecera, se retira
en lugar de pelearse por la conexión y anota cada caída en el **Registro de eventos**. Los comandos
como el interruptor de la luz aguantan una caída breve en lugar de fallar.

**La solución:** ejecuta **una** sola instancia del toolkit y cierra la aplicación oficial de Lymow cuando no la estés
usando activamente.

La cabecera también distingue **«reconectando…»** de una conexión sana en reposo, para que puedas
diferenciar un problema real de una simple calma.

---

## 🎯 Una zona se corta con el patrón o los ajustes equivocados

Antes de la v1.50.3, iniciar un corte podía borrar en silencio parte de los ajustes guardados de una zona en el
robot (el robot sustituye los ajustes de una zona en bloque, y el Toolkit escribía solo un subconjunto) — una
zona con ángulo personalizado se cortaba con el patrón global. La v1.50.3 corrige las escrituras, pero una zona
que ya estaba borrada sigue borrada hasta que se vuelve a escribir: **abre los ajustes de esa zona y
pulsa Guardar una vez**. El registro de eventos muestra entonces «Ajustes de zona enviados» y «Ajustes de zona confirmados en
el robot» con todo lo que la zona usará realmente.

## 📷 La cámara no arranca

1. **¿Está despierto el robot?** Un robot acoplado y dormido no puede alimentar la cámara. Despiértalo y prueba
   con el robot **fuera de la estación**.
2. **WiFi frente a 4G.** La ruta gratuita de la cámara por WiFi solo funciona cuando el **toolkit está en la misma
   red que el robot**. Instalado en otro sitio, la cámara usa siempre **4G — datos móviles**.
   La línea de estado te dice en cuál estás.

2b. **TU ROUTER DEBE PERMITIR EL MULTICAST.** Es, con diferencia, la causa más común de «la cámara por WiFi
   nunca conecta, siempre recurre al 4G» — y parece exactamente una cámara rota, en el
   Toolkit **y** en la aplicación oficial de Lymow. La cámara por WiFi es un **enlace directo entre tu
   móvil/PC y el robot**, y los dos se encuentran mediante **multicast** (mDNS). Si tu router
   bloquea o poda el multicast entre dispositivos inalámbricos, nunca pueden encontrarse, así que la imagen nunca
   arranca. Comprueba esto en tu router (los nombres varían según la marca):

   | Ajuste | Ponlo en |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Un ejemplo que funciona (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Desactivar IGMP Snooping rompe la cámara por
   WiFi** — debe estar activado, junto con el multicast routing.

   Asegúrate también de que el robot y tu móvil/PC están en la **misma red** — no en una red de invitados o de IoT,
   que la mayoría de los routers aíslan deliberadamente de todo lo demás.

   Cuando esto ocurre no le pasa nada a tu robot ni al Toolkit: **el 4G sigue funcionando** porque
   sale a través de la nube en lugar de cruzar tu propia red.

2c. **Una señal WiFi DÉBIL es un problema distinto.** Si el Toolkit dice *«Señal WiFi demasiado débil para
   vídeo»* con una lectura igual o inferior a **-75 dBm**, ningún ajuste del router ayudará — la propia WiFi del robot
   es demasiado débil para transportar un flujo de vídeo desde donde está. Acerca el robot, añade
   un punto de acceso / repetidor cerca del césped, o usa el 4G para la cámara. (La telemetría y los comandos son
   minúsculos y sobreviven a un enlace débil mucho después de que el vídeo se detenga).
3. **Forzarlo.** El control **Enlace de cámara** (Auto / Wi-Fi / 4G) te deja elegir. Si tu
   robot solo funciona con datos móviles, pon **4G**. La elección es por cortacésped y la comparten la pestaña
   Control remoto, la cámara de Resumen y la cuadrícula, en cada dispositivo desde el que inicies sesión.
3b. **Una imagen rechazada dice por qué.** Cuando el Toolkit no muestra una imagen WiFi, el estado indica el
   motivo — por ejemplo, que el cortacésped aún no ha informado de su propia dirección y el registro de la nube
   para él es la dirección de otro cortacésped — y lo reintenta solo en cuanto el cortacésped responde. El
   consejo genérico de «misma red / multicast» solo aparece cuando nada respondió en absoluto.
3c. **«A través del Toolkit» es el relé** (v2.1.8). Fuera de casa, a través de Home Assistant o Nabu Casa, o cuando
   el enlace directo no llegó a formarse, el Toolkit toma la cámara por tu red de casa y te la retransmite.
   Si el estado dice *«WiFi a través del Toolkit rechazado: …»*, las palabras que siguen son el motivo del propio
   Toolkit — por ejemplo, que la unidad de datos está llena (el Toolkit indica su espacio libre). Un iPhone que
   muestra **«Toca para iniciar la imagen en directo»** significa que el propio teléfono bloqueó la reproducción
   automática (modo de bajo consumo): tócalo. Un PC con Windows en una página `http://` normal reproduce el relé
   por WebRTC a través del puerto 8788 del equipo del Toolkit; *«no pudo alcanzar el puerto de vídeo del equipo
   del Toolkit»* significa que ese puerto está bloqueado en el cortafuegos del equipo del Toolkit (el instalador
   de Windows lo abre; Docker Desktop necesita las asignaciones `8788` del archivo compose).
4. **Reintenta una vez por sí solo** en 4G, y luego dice claramente que no pudo arrancar en lugar de
   quedarse girando para siempre. Un vídeo que se corta a mitad de emisión dice **«conexión perdida»**.
5. **En macOS o Linux, antes de la v1.44.0, la cámara por WiFi nunca funcionó.** Un componente que
   necesita (ffmpeg) no estaba instalado, así que recurría en silencio al **4G — datos móviles**, en todas las
   sesiones. Actualizar lo arregla — y desde la v1.50.2 ffmpeg ya no se usa en absoluto: la cámara por WiFi funciona con
   un asistente mucho más pequeño (go2rtc) que el instalador configura por ti, avisándote si no puede.
6. **En macOS, instala con `sudo`.** Sin él, el Toolkit se ejecuta como una aplicación en segundo plano normal,
   y macOS impide a esas llegar a los dispositivos de tu propia red — la cámara falla con
   **«No route to host»** aunque el robot sea accesible. Consulta
   **[Instalar en macOS](Install-macOS-es)**.

Desde la v1.44.0 el Toolkit dice *por qué* falló la cámara en lugar de culpar siempre a la WiFi — un componente
que falta, un robot inaccesible y un flujo rechazado ahora se leen de forma distinta.

Consulta **[Pestaña Control remoto](Remote-Tab-es)**.

---

## 🌍 El código QR solo muestra mi dirección IP local

La pantalla del móvil muestra `http://192.168.x.x:8787` y el enlace para fuera de casa nunca aparece.

El enlace para fuera de casa necesita un pequeño programa auxiliar. Va incluido en Windows, Docker y Home Assistant,
y se descarga al instalar en **Linux o macOS** — así que si esa descarga no terminó, el acceso
fuera de casa nunca pudo arrancar. Antes de la **v1.46.3** nada lo decía, que es lo que hacía que pareciera que el
enlace simplemente iba lento.

**Actualiza a la v1.46.3 o posterior.** El toolkit instala el asistente por sí mismo al arrancar y cada vez que
vuelves a activar el acceso fuera de casa, comprueba que funciona antes de usarlo, y la pantalla del móvil ahora te dice
si se está descargando o por qué no puede arrancar. No hay nada que instalar a mano.

Otras dos cosas que conviene comprobar: debes tener **la sesión iniciada en tu cuenta de Lymow** para que se cree el
enlace, y el interruptor **Acceso fuera de casa** (junto al botón QR) debe estar activado. Todos los detalles en
**[Acceso remoto y tu móvil](Remote-Access-and-Phone-es)**.

---

## 🔁 La marca de Acceso fuera de casa alterna sin parar entre Iniciando y El servicio no está en marcha

La marca junto al interruptor **Acceso fuera de casa** alterna cada pocos segundos entre ⌛ Iniciando y ❌ El servicio no está en marcha, y sin embargo la dirección mower-xxxx sigue abriéndose en tu móvil.

Antes de la **v2.5.1-beta** el relay guardaba una sola clave por cuenta Lymow. Con dos toolkits con sesión en la misma cuenta (un add-on de Home Assistant y un PC, o un PC nuevo mientras el viejo sigue en marcha) cada uno echaba al otro del relay más o menos cada 30 segundos, y tu dirección seguía funcionando desde el que la tuviera en ese momento. El toolkit que parpadeaba era el rechazado.

**Actualiza a la v2.5.1-beta o más reciente.** Ahora los dos toolkits siguen registrados y la marca dice lo que pasa de verdad: **Clave rechazada por el relay — volviendo a registrar** se cura sola en unos 30 segundos; **Dirección en uso por otro Toolkit de esta cuenta** significa que el otro toolkit tiene tu dirección (solo puede tenerla uno a la vez, y este vuelve a comprobar cada 30 segundos); **Relay inaccesible** significa que este ordenador no llega ahora al servidor relay. Si solo querías tener un toolkit, cierra sesión en el que ya no uses, o desinstálalo. Todo el detalle en **[Acceso remoto y móvil](Remote-Access-and-Phone-es)**.

---

## 🗓️ Un corte programado no se ha ejecutado

Por orden de probabilidad:

1. **El toolkit no estaba en ejecución** — ordenador apagado, suspendido, servicio detenido, contenedor caído.
   Las programaciones se disparan desde *tu ordenador*. Es la causa número uno.
2. **Zona horaria** — **Ajustes → Zona horaria** (su propia sección desde la v1.45.0); las programaciones se disparan a
   esa hora local, no en la zona horaria del navegador ni de la máquina que aloja el Toolkit.
3. **El robot no pudo arrancar** — acoplado con un error, batería baja, o lluvia con «cortar con lluvia»
   desactivado.
4. **Una tarea encadenada del mismo día** seguía esperando a que terminara el corte anterior.
5. **Conflicto de conexión** — consulta la sección de arriba.

El **Registro de eventos** en **[Datos avanzados](Advanced-Data-Tab-es)** dice cuál de ellas fue.

---

## 🌱 Frescura / Calendario se ven mal o van lentos

**Tarda un rato la primera vez que se abre.** Está leyendo tu historial de cortes **real** de la nube de
Lymow, página a página. Se calienta en cuanto te conectas y después queda en caché. Dejar el
toolkit en ejecución lo mantiene caliente.

**Una zona que he cortado sigue en rojo.** Frescura solo acredita las zonas que un corte **completado** ha informado
realmente de haber cortado — nunca adivina. Un corte interrumpido, o un corte que no informó de ninguna lista de zonas,
no colorea nada. Es deliberado: un verde demasiado optimista es peor que un rojo desfasado.

**Todo está en verde / todo está en rojo.** Revisa tus umbrales de días en
**[Ajustes](Settings-Tab-es)**, y prueba a alternar **Avanzado** (que incorpora todos los robots de la
cuenta). Si sigue estando claramente mal, merece la pena
[informar de ello](Reporting-Bugs-and-Security-es).

---

## 🖌️ La pintura del área cortada se ve mal

- **¿Casi nada pintado, aunque el progreso dice 50-60 %?** Era un error, corregido en la
  **v1.45.1** — [actualiza](Updating-es). Antes, el Toolkit dibujaba el informe del robot como un fino
  rastro de puntos en lugar de las áreas que describe, así que solo se rellenaban franjas estrechas y el
  césped abierto parecía intacto.
- **¿La pintura se ve mucho más fina que antes?** Es deliberado, desde la **v1.45.2**. Antes se
  dibujaba unas cuatro veces más ancha de lo debido — una banda de aproximadamente 1,7 m para un robot que corta 40 cm — lo que
  tapaba los huecos. Ahora se dibuja con el ancho de corte real del robot, así que las franjas sin cortar y los solapes se ven
  con honestidad. El área cortada rellenada en sí no cambia; viene directamente del robot.
- **¿Verde por todas partes salvo unos parches dentro de una zona?** Esos parches son correctos — el robot
  informa de los trozos que tuvo que saltarse (obstáculos, terreno al que no pudo llegar), y el Toolkit los
  muestra en lugar de fingir que la zona está completa.
- **¿Una zona terminada muestra ahora huecos donde antes quedaba en verde sólido?** Es deliberado, desde la
  **v1.48.2**. Terminar una zona antes rellenaba toda su forma, lo que pintaba encima de terreno al que el
  robot nunca llegó realmente. El mapa ahora muestra solo lo que el robot informó de haber cortado, así que una
  zona terminada puede verse con parches — y donde los hay, el césped también los tiene.
- Muestra la **sesión de corte actual** y **se borra automáticamente cuando empieza un corte nuevo** —
  desde el toolkit, la aplicación oficial o una programación.
- El **botón 🗑️** la borra permanentemente hasta que vuelvas a cortar; ese borrado sobrevive a los reinicios.
- Desactivar el interruptor **Cortado** solo la **oculta** — la grabación continúa.
- Solo se pinta donde el robot corta realmente, así que los pasillos se ven en azul y las zonas prohibidas
  quedan vacías. Es correcto, no un error.

---

## ⏸️ El robot se pausa continuamente (o no se pausa nunca)

**Se pausa constantemente en un mismo punto.** Ese punto te está diciendo algo real — mira
**[Mapa de calor del enlace y Mapa de calor de precisión](RTK-and-Link-Heat-Maps-es)** ahí. Si el robot realmente se orienta
bien en ese sitio con su cámara, pon esa zona o pasillo en **Solo con una caída total** o **Nunca pausar
aquí** (protección de enlace), o dale un límite de precisión más laxo. Configúralo para *ese punto*, no globalmente.

**Se pausa en cuanto empieza un corte, incluso con «Omitir cerca de la estación» configurado.** Corregido en la v1.41. Dos
fallos distintos: el ajuste nunca se aplicaba en la estación, y el valor de la protección de precisión nunca se
guardaba, así que se restablecía a 0 en cada reconexión y reinicio. Actualiza y luego vuelve a comprobar que el valor sigue ahí
tras un reinicio.

**No sale de la estación.** Si la estación está en un garaje, un cobertizo o pegada a la casa, la
posición y el enlace de radio son malos justo ahí. Sube **Omitir cerca de la estación** — las dos protecciones lo
tienen, hasta 100 m.

**Se pausó segundos después de salir de la base con «Solo GPS» en pantalla, y la app oficial decía Fijo.** Antes de la v2.2.2 la protección de precisión juzgaba solo el indicador de posicionamiento del cortacésped, y ese indicador muestra Solo GPS durante 5 a 30 segundos tras cada salida mientras el receptor RTK sigue en Fijo con precisión centimétrica. Desde la v2.2.2 el veredicto sale de ambas lecturas, así que actualiza. Si sigue pasando, abre los registros RTK: una fila con **Cal. pos.** 1 y **RTK** 2 es ese bache, avalado por el receptor; una fila con **Posición** 0 o 1 y **RTK** 0 es una pérdida real de posición en ese punto.

**He puesto un límite laxo y aun así se pausa.** En versiones anteriores a la v1.39, una lectura muy mala hacía que el
toolkit evaluara la mayor parte de la propiedad a la vez y aplicara el límite más estricto que encontrara en cualquier sitio, así que un
límite laxo puesto para ese punto exacto nunca podía surtir efecto. Actualiza. Comprueba también que nada que *se solape*
con ese punto tenga un ajuste más estricto — el más estricto siempre gana.

**No se pausa nunca.** Confirma que el interruptor principal de la protección está activado en la ventana ⚙️, y que el toolkit
está realmente en ejecución — las protecciones solo funcionan mientras lo está.

**Pausas aleatorias, ambas guardias RTK apagadas, nada de la app oficial, Reanudar siempre funciona.** Era la regla de resistencia. El robot informa «atascado: liberándose» cada vez que retrocede y gira para pasar algo, y todas las versiones anteriores a v2.2.3 lo pausaban en el instante en que aparecía ese estado — interrumpiendo una maniobra que el robot habría terminado solo — y, con la reanudación automática apagada, quedaba en pausa sin código de fallo (y por tanto sin notificación de la app). Los puntos con mal RTK lo empeoran: allí el robot se desvía y patina más. Desde v2.2.3 la regla da primero al robot **30 segundos** para liberarse solo, como hace la app oficial. Actualice y abra el registro de eventos: cada línea **Corte en pausa** dice ahora **quién lo pausó** — el Toolkit (y qué regla, guardia o botón) o «no ordenado por el Toolkit», que significa que el robot se pausó solo u otra app lo hizo. Esa línea es lo primero que hay que leer ante cualquier pausa inesperada.

## 🎮 El control remoto ha terminado mi corte

Corregido en la v1.41. Salir del control manual antes cancelaba el corte y descartaba su progreso. Ahora
**pausa** el corte en su lugar, así que pulsas **Reanudar** y continúa.

Desde v2.2.3 esa pausa solo ocurre cuando el robot estaba realmente bajo control remoto. Las acciones de parar, volver a la base y cancelar de Home Assistant también sacan al robot del modo remoto por seguridad, y antes de v2.2.3 ese paso pausaba un robot que simplemente estaba cortando. El registro de eventos dice **Control remoto abandonado — corte en pausa** o **Control remoto abandonado — el corte no se pausó**.

## 🔒 «La comprobación de actualizaciones ha fallado — certificate verify failed»

Corregido en la **v1.48.2**. Si tienes una versión anterior tendrás que actualizar a mano una vez (coge
el instalador de la [última versión](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
después, las actualizaciones desde la aplicación funcionan con normalidad.

El Toolkit podía iniciar sesión, mostrar tu robot y funcionar perfectamente y, aun así, fallar al buscar o instalar
actualizaciones con un error de certificado — y su propio mensaje sugería, sin ayudar mucho, que la culpa era de un antivirus o un
proxy. Normalmente no era ninguno de los dos. Distintas partes del Toolkit comprobaban los certificados de internet
contra listas distintas, y la parte que gestiona las actualizaciones usaba una que está vacía en algunas instalaciones.
Ahora todas las conexiones usan la misma lista verificada, **añadida a lo que tu ordenador ya
confía**, así que nada que funcionara antes deja de funcionar.

Si tu empresa o tu antivirus inspeccionan de verdad las conexiones seguras, su certificado no está en
la lista estándar de nadie. Guarda ese certificado en un archivo y pon **`LYMOW_CA_BUNDLE`** con su ruta:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` y luego reinicia
  el servicio de Lymow.
- **Linux/macOS:** añade `LYMOW_CA_BUNDLE=/path/to/root.pem` al entorno del servicio y reinícialo.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` con el archivo dentro de tu `./data` montado.

Si el archivo no se puede leer, el Toolkit lo dice en lugar de ignorarlo en silencio.

---

## ⚙️ Un ajuste no se mantiene

- **Los ajustes del mapa requieren un robot en reposo.** El ángulo de corte, la separación, el orden de corte, las vueltas perimetrales y
  compañía se escriben en el mapa, y el robot no debe estar cortando.
- **Revisa la regla por zona.** Nada seleccionado = **global**. Zonas seleccionadas = solo los valores
  que difieren del global se convierten en ajustes personalizados de **esas zonas**. Si un ajuste parece
  «revertirse», puede que estés mirando un ámbito distinto del que guardaste, o que un guardado global eligiera
  **Sobrescribir zonas**. Consulta **[Ajustes de corte](Cutting-Settings-Explained-es)**.
- **Los ajustes por zona se guardan en el robot**, así que se mantienen esté o no el toolkit en
  ejecución. **Escaneo de configuración del mapa** (Ajustes → Avanzado) lista, para cada zona, lo que guarda por su
  cuenta y con qué va a cortar.
- Cada escritura en el mapa se **vuelve a leer y se confirma**. Si no se aplicó, el toolkit te lo dice
  en lugar de proclamar el éxito.

---

## 🪟 Windows Defender ha marcado el instalador

El **`.exe`** sin firmar puede provocar un falso positivo (a menudo `Trojan:Script/Wacatac.H!ml`). Es
una peculiaridad conocida del aprendizaje automático que afecta a los instaladores sin firmar en todo el sector. **Usa el `.msi`**
— precisamente por eso es el predeterminado. Consulta **[Instalar en Windows](Install-Windows-es)**.

---

## La versión muestra 0.0.0

Algo ha ido mal en la instalación o en la construcción del contenedor. Reinstala desde la
[última versión](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest) y, si
persiste, [infórmalo](Reporting-Bugs-and-Security-es).

---

## ¿Sigues atascado?

1. Coge tu **versión** (cabecera) y un **📋 Copiar** del **Registro de eventos** desde
   **[Datos avanzados](Advanced-Data-Tab-es)**.
2. Pregunta en el [grupo de Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/), o abre una
   [incidencia](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **No pegues** el inicio de sesión de tu cuenta ni datos brutos del mapa/GPS en ningún sitio público.
