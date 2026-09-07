🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# Preguntas frecuentes

## Lo básico

**¿Qué es esto?**
Un panel complementario gratuito para el Lymow One. Lo ejecutas en tu propio ordenador; inicia sesión
con tu cuenta de Lymow y controla tu robot real — y además añade un programador, un calendario con el historial
de cortes, un mapa de frescura, mapas de calor de RTK y del enlace de radio, y protecciones de seguridad automáticas.

**¿Lo ha hecho Lymow?**
No. Es un proyecto comunitario independiente — **no está afiliado a Lymow ni respaldado o soportado por
Lymow**. No preguntes al soporte de Lymow por él.

**¿Cuesta algo?**
No. Es gratuito y de código abierto (GNU AGPL v3).

**¿Sustituye a la aplicación oficial?**
No — la complementa. El mapeado (dibujar, dividir, unir zonas) sigue haciéndose en la
aplicación oficial. Todo lo demás, en general, es más agradable aquí.

**¿Anulará mi garantía?**
Habla con tu robot de la misma forma que la aplicación oficial, usando tu propia cuenta. Pero tú eres
responsable de cumplir las condiciones de tu garantía y las leyes locales. Consulta
**[Seguridad y aviso legal](Safety-and-Disclaimer-es)**.

---

### ¿Puedo usar el Toolkit en mi idioma?

Sí. Ajustes → **Idioma** ofrece 17 idiomas, y la pantalla de inicio de sesión tiene el mismo selector.
La elección se guarda en el servidor, así que todos los dispositivos que abren el Toolkit la siguen. Las páginas de la wiki
que existen en tu idioma se enlazan desde el botón 📚 en tu idioma; las páginas aún no traducidas
se abren en inglés. Consulta [Ajustes](Settings-Tab#-language-).

## Ejecutarlo

**¿Mi ordenador tiene que quedarse encendido?**
**Sí, para todo lo automático.** La programación, las protecciones de seguridad, los mapas de calor y la captura
del historial se ejecutan todos desde tu ordenador. La **pestaña del navegador no tiene que estar abierta** — pero el
programa sí tiene que estar en ejecución.

**¿Cuál es la mejor máquina para ejecutarlo?**
Algo siempre encendido y silencioso: una Raspberry Pi, un NAS o Home Assistant. Un PC de escritorio funciona
bien si no lo pones a suspender.

**¿Tiene que estar en la misma red que el robot?**
**No** — todo pasa por la nube. La **única** excepción es la ruta gratuita de la cámara por
WiFi. Instálalo en otro sitio y la cámara usará siempre **datos 4G/móviles**. Consulta
**[Pestaña Control remoto](Remote-Tab-es)**.

**¿Puedo ejecutarlo en dos ordenadores a la vez?**
En realidad no — la nube de Lymow permite **una conexión por cuenta**, así que dos instancias (o una
instancia más la aplicación oficial) se turnarán para expulsarse mutuamente. Elige una.

**¿Funciona con varios robots?**
Sí. Elige el robot en la cabecera. El mapa de cada robot se mantiene estrictamente aislado para que un comando
nunca pueda llegar al equivocado.

**¿Qué regiones son compatibles?**
Estados Unidos, Europa, Sídney y Hong Kong — elige aquella a la que pertenece tu cuenta de Lymow.

---

## Seguridad y control

**¿Puede cortar mientras estoy fuera?**
Sí — para eso está la programación. Pero, por favor, lee
**[Seguridad y aviso legal](Safety-and-Disclaimer-es)**: un robot con cuchillas funcionando sin supervisión es
decisión tuya y responsabilidad tuya.

**¿Qué pasa si se me cae internet a mitad de un corte?**
El robot sigue cortando — es autónomo. Lo que se detiene es la *supervisión* del toolkit: las protecciones
no pueden pausarlo y tú no puedes verlo. Cuando la conexión vuelve, el toolkit se reconecta y
recupera el historial.

**¿Girarán las cuchillas si la cámara se corta durante el control remoto?**
No. El giro manual de las cuchillas en la pestaña Control remoto solo se permite **mientras está llegando imagen de la cámara
en directo**, y lo impone el propio toolkit. Si se pierde el vídeo, las cuchillas se detienen. El corte
autónomo normal no se ve afectado.

**¿Puede detener el robot si el GPS se degrada?**
Sí — es la **protección de precisión RTK**, con una **protección de enlace** aparte para cuando se cae la conexión de
radio con la estación base. Consulta
**[Protecciones de seguridad](Safety-Guards-and-Auto-Recovery-es)**.

---

## Funciones

**¿Por qué la velocidad de las cuchillas se muestra como Eco/Estándar/Potencia/Turbo en lugar de en rpm?**
Porque eso es lo que el robot acepta realmente — cuatro niveles. Las versiones anteriores ofrecían un número de
rpm que el robot limitaba al máximo, lo que significaba que la cuchilla iba a **Turbo todo el tiempo**.
Mostrar nombres es honesto. Las rpm *medidas* están en el
diagnóstico de **[Datos avanzados](Advanced-Data-Tab-es)**.

**¿Por qué no puedo cambiar la velocidad de corte durante un corte?**
No existe un comando en la nube para ello — en la aplicación oficial ese control es solo por Bluetooth. La velocidad
de corte se aplica al **inicio** de un corte. El toolkit no muestra un control deslizante que no haría
nada.

**¿Por qué dice «precisión» y no «exactitud»?**
Porque son cosas distintas, y el número que informa el robot es la primera. La **precisión**
es con qué firmeza cree el robot que conoce su posición — la cifra de ±0,02 m. La **exactitud** es lo
cerca que esa posición está realmente de donde está la máquina de verdad. Se puede ser extremadamente preciso y
estar completamente equivocado: una posición segura de sí misma pero desplazada un metro es precisa e inexacta. El toolkit solo
ve la estimación de precisión del propio robot, así que la llama así.

**¿Puedo configurar las protecciones de forma distinta en diferentes partes de mi jardín?**
Sí — las dos, por zona y por pasillo. Los límites de precisión pueden ser más laxos en campo abierto y
más estrictos junto a una carretera; a la protección de enlace se le puede decir que ignore los enlaces débiles, o que no pause en absoluto, en un
punto muerto de LoRa confirmado donde el robot se orienta bien con su cámara. Donde las zonas se solapan, gana el
ajuste más estricto. Consulta **[Mapas de calor de RTK y del enlace](RTK-and-Link-Heat-Maps-es)**.

**Mi estación está dentro de un garaje y el robot no sale. ¿Qué configuro?**
Sube **Omitir cerca de la estación** — disponible para la protección de precisión y la protección de enlace, hasta
15 m. Dentro de ese radio las protecciones se mantienen calladas, y es correcto: el acoplamiento y la salida propios de
Lymow usan la cámara, no el fix por satélite.

**He abierto una ventana de ajustes solo para mirar y ahora mis ajustes han cambiado.**
Usa **Cancelar** en lugar de Hecho — todas las ventanas de ajustes lo tienen, y deja todo exactamente
como lo encontraste, incluidos los colores del mapa y los interruptores de las capas. (Estas ventanas aplican los cambios en directo para
que la vista previa del mapa se actualice mientras arrastras, y por eso existe Cancelar).

**¿Por qué una zona sigue en rojo en Frescura aunque la he cortado?**
Frescura solo acredita las zonas que un corte **completado** ha informado realmente de haber cortado. Nunca
adivina. Un corte interrumpido no cuenta.

**¿Por qué la foto de satélite está desplazada respecto a mis zonas?**
Las imágenes de satélite suelen estar desplazadas un metro o dos. Usa **🔓 Bloquear / alinear imágenes** para arrastrar la
*foto* a su sitio — **tus zonas nunca se mueven**. La alineación es un solo ajuste por ubicación, compartido
por todos los robots que hay allí, todos los navegadores y los minimapas de la cámara.

**¿Puedo cortar zonas de dos mapas distintos en una sola ejecución?**
Sí — **Usar varios mapas**. Ambos mapas deben compartir la misma estación de carga y la misma base RTK. La aplicación oficial
no puede hacer esto en absoluto.

**¿Puedo renombrar una zona sin Bluetooth?**
Sí, a través de la nube, y el toolkit vuelve a leer el mapa para confirmar que se ha aplicado. El nuevo nombre
aparece también en la aplicación oficial.

**¿Admite el corte solo del perímetro o solo del interior?**
El orden de corte ofrece **Interior primero**, **Perímetro primero** y **Solo interior**. Consulta
**[Ajustes de corte](Cutting-Settings-Explained-es)**.

**¿Puedo exportar mis datos?**
Sí — los registros RTK se exportan a CSV/TXT, el Registro de eventos tiene un **📋 Copiar**, y las copias de seguridad del mapa se pueden
descargar como `.zip` desde un navegador de escritorio.

---

### ¿Por qué mi cámara por WiFi cambia siempre a 4G?

Casi siempre son los **ajustes de multidifusión (multicast) de tu router**. La imagen por WiFi va directamente de tu
móvil/PC al robot, y los dos se encuentran mediante multicast — así que si el router lo bloquea,
nunca se encuentran y la cámara recurre al 4G (que pasa por la nube).

Activa **los dos**: **multicast routing** (normalmente en LAN → IPTV) e **IGMP Snooping**
(normalmente en Wireless → Professional). Desactivar IGMP Snooping rompe la cámara por WiFi.

Sabrás que esta es la causa cuando **la cámara por WiFi de la aplicación oficial de Lymow también falla** — necesita
lo mismo. Detalles y un ejemplo que funciona: **[Solución de problemas](Troubleshooting-es)**.

Desde la v2.1.8 el Toolkit prueba primero su propio relé («WiFi a través del Toolkit»: el Toolkit toma la cámara
por tu red de casa y te la pasa a ti), así que un router que bloquea el multicast normalmente sigue dando
imagen por WiFi — el 4G es solo el último recurso.

## Privacidad y seguridad

**¿A dónde van mis credenciales?**
A la nube de Lymow, igual que con la aplicación oficial. Se guardan en **tu** máquina. Nadie
más las recibe.

**¿Se envían mis datos a algún sitio?**
Sin analíticas de terceros, sin telemetría al proyecto. Tu mapa, historial y ajustes se quedan en
la carpeta de datos del toolkit en tu ordenador.

**¿Es seguro el enlace remoto?**
Expone tu panel a internet, protegido por la contraseña de tu panel. Usa una segura y
única, o limítate al acceso por LAN/VPN. Está desactivado a menos que lo actives. Consulta
**[Acceso remoto](Remote-Access-and-Phone-es)**.

**¿Por qué Windows Defender marca el .exe?**
Falso positivo de instalador sin firmar. Usa el **`.msi`**. Detalles en
**[Instalar en Windows](Install-Windows-es)**.

---

## Actualizaciones y soporte

**¿Cómo actualizo?**
Vuelve a descargarlo de la [última versión](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)
e instálalo encima. Tus datos se conservan. Consulta **[Actualizar](Updating-es)**.

**¿Cómo sé qué ha cambiado?**
**[Historial de versiones](Release-History)** — escrito en lenguaje llano.

**¿Dónde consigo ayuda?**
El [grupo de Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) para preguntas,
[incidencias](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) para errores y
un [aviso privado](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)
para problemas de seguridad. Consulta **[Informar de errores](Reporting-Bugs-and-Security-es)**.

**¿Puedo contribuir o pedir una función?**
Sí — abre una
[solicitud de función](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
Los comentarios reales sobre la **recuperación de errores** son especialmente valiosos: qué código de error y qué
pasó.
