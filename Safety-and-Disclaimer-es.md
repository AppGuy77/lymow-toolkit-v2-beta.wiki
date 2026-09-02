🌐 [🇬🇧 English](Safety-and-Disclaimer) · [🇳🇱 Nederlands](Safety-and-Disclaimer-nl) · [🇩🇪 Deutsch](Safety-and-Disclaimer-de) · [🇫🇷 Français](Safety-and-Disclaimer-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Safety-and-Disclaimer-da) · [🇫🇮 Suomi](Safety-and-Disclaimer-fi) · [🇸🇪 Svenska](Safety-and-Disclaimer-sv) · [🇨🇿 Čeština](Safety-and-Disclaimer-cs) · [🇸🇰 Slovenčina](Safety-and-Disclaimer-sk) · [🇭🇺 Magyar](Safety-and-Disclaimer-hu) · [🇪🇪 Eesti](Safety-and-Disclaimer-et) · [🇱🇻 Latviešu](Safety-and-Disclaimer-lv) · [🇱🇹 Lietuvių](Safety-and-Disclaimer-lt) · [🇮🇹 Italiano](Safety-and-Disclaimer-it) · [🇵🇹 Português](Safety-and-Disclaimer-pt)

# Seguridad y aviso legal

Léelo una vez, con atención. Es breve.

## ⚠️ Este software controla una máquina real con cuchillas giratorias

- **Úsalo bajo tu propia responsabilidad.**
- **Sin garantía.** El Lymow Toolkit se proporciona **«tal cual»** bajo la GNU Affero General
  Public License v3. Los autores **no se hacen responsables** de lesiones, daños materiales ni de la pérdida o
  los daños del robot.
- **Supervisa tu robot.** **No** trates el arranque/parada remotos, la cámara ni las protecciones
  de seguridad como un sustituto de mantener a las personas, las mascotas y las manos lejos de las cuchillas.
- **Eres responsable** de cumplir las condiciones de la garantía de tu robot y cualquier ley que
  se aplique donde vives.

## Sobre las protecciones de seguridad en concreto

Las **[protecciones de seguridad](Safety-Guards-and-Auto-Recovery-es)** — pausa automática, borrado de errores,
reanudación automática — son una función de comodidad, no un sistema de seguridad.

- **Solo funcionan mientras el toolkit está en ejecución.** Si tu ordenador está apagado, suspendido o el
  servicio está detenido, **ninguna de ellas está activa**.
- **No pueden ver lo que el robot no ve.** Reaccionan a lo que el robot informa.
- **Borran deliberadamente algunos errores de forma automática.** Eso es lo que las hace útiles, y
  también es la razón por la que cada error lleva su **propio contador de reinicios** — para que un robot atascado de verdad deje de
  reiniciarse.
- **El propio firmware del robot siempre tiene la última palabra.** Se niega a moverse mientras persista un
  peligro real, como estar levantado o inclinado. El toolkit no puede anular eso, ni
  lo hace.

## Sobre el giro manual de las cuchillas

El giro manual de las cuchillas en la **[pestaña Control remoto](Remote-Tab-es)** pone en marcha cuchillas reales a demanda.

- Mantén alejadas a las personas, las mascotas y las manos.
- Nunca lo hagas con el robot levantado, inclinado o boca abajo.
- El toolkit impone la regla de que **las cuchillas solo giran mientras llega imagen de la cámara en
  directo** — si se pierde el vídeo, se detienen. Es una red de seguridad, no un permiso para descuidarse.

## Proyecto independiente

**No está afiliado a Lymow ni respaldado o soportado por Lymow.** «Lymow» y «Lymow One» se usan
únicamente para describir con qué es compatible este software. Por favor, no contactes con el soporte de Lymow
por el toolkit — ellos no lo escribieron y no pueden ayudarte con él.

## Tus datos

- Inicias sesión con **tu propia** cuenta de Lymow. No se comparte nada con nadie más, y no hay
  analíticas ni telemetría de terceros.
- Tu **mapa es el límite GPS de tu propiedad**. Nunca pegues datos brutos del mapa o de posición en
  una incidencia pública o en un foro. Consulta
  **[Informar de errores y problemas de seguridad](Reporting-Bugs-and-Security-es)**.

## Postura de seguridad

- El panel es un **servidor web local protegido con contraseña**. Elige una contraseña segura.
- **El acceso remoto es opcional.** Actívalo solo si entiendes que hace que el panel sea
  accesible desde internet — aunque siga detrás de tu contraseña. Solo LAN o una VPN es más seguro. Consulta
  **[Acceso remoto y tu móvil](Remote-Access-and-Phone-es)**.
- ¿Has encontrado una vulnerabilidad? Infórmala **en privado** — consulta
  **[Informar de errores y problemas de seguridad](Reporting-Bugs-and-Security-es)**. Por favor, no publiques
  exploits funcionales en abierto.

## Licencia

**GNU Affero General Public License v3.** Las bifurcaciones y redistribuciones deben permanecer abiertas bajo la
misma licencia.
