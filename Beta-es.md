🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Esta wiki y sus descargas son para la BETA v2 del Lymow Toolkit.** El Toolkit estable (v1.54.x) tiene sus propias páginas: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Para quién es la beta

La v2 es el **modo flota**: manejar dos o más cortacéspedes como uno solo. También funciona con un solo cortacésped, pero por ahora se recomienda a quienes tienen **dos o más** — ellos reciben las novedades y son quienes pueden decirnos si aguanta. Quien tiene uno no pierde nada quedándose en el Toolkit estable hasta que la v2 sea el Toolkit estable.

## Qué significa "beta"

- La línea v2 está completa y probada en la flota del autor. Ahora necesita flotas reales, redes reales y errores reales.
- Las betas se publican en **este** repositorio y se actualizan desde el Toolkit como cualquier versión — pero solo a betas más nuevas. El Toolkit estable nunca ve una beta, y una beta nunca ve el canal estable.
- Cuando bastante gente esté satisfecha, la v2 pasará a ser el Toolkit estable y este canal beta se cerrará. La última beta le dirá adónde ir.

## Qué cambia en su equipo

- La beta **se instala encima** de su Toolkit actual — mismo programa, mismo servicio en segundo plano, misma carpeta de datos. Su inicio de sesión, mapas, ajustes, programaciones, historial y mapas de calor se conservan.
- **Volver atrás:** instale de nuevo el Toolkit estable desde https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Sus datos se conservan en ambos sentidos.
- **Home Assistant:** la beta es un **repositorio de add-on aparte** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant lo trata como un segundo add-on con sus propios datos, así que inicia sesión de nuevo dentro y debe **detener el add-on v1** mientras corre la beta — ambos usan la red del host en el puerto 8787. Vea [Instalación — Home Assistant](Install-Home-Assistant-es).
- **Docker:** la imagen beta es `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Los archivos compose del paquete beta ya apuntan a ella.
- **No hay carpeta de Google Drive** para las betas; las descargas están solo en la página de versiones.

## Números de versión

Las betas son `2.0.0-beta`, luego `2.1.0-beta` para funciones nuevas y `2.0.1-beta` (y así sucesivamente) para correcciones — siempre con el sufijo `-beta`. El aviso de actualización del Toolkit las ordena correctamente.

## Cómo informar de un problema

1. Abra **Datos avanzados → Registro de eventos** y copie las líneas en torno al momento — cada comando que envió el Toolkit, cada fallo que informó el cortacésped y cada escritura confirmada o rechazada están ahí con su nombre.
2. Anote el cortacésped (nombre), qué hizo (qué página, qué botón) y qué esperaba.
3. Abra una incidencia: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — o publique en el [grupo de Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/).

Problemas de seguridad: vea [Informar de errores y seguridad](Reporting-Bugs-and-Security-es).

## Límites conocidos de esta beta

- La cuadrícula de cámaras del mapa ejecuta un relé por cámara en su equipo; una flota muy grande en una máquina pequeña (una Pi) puede sufrir con muchas cámaras WiFi a la vez.
- Los cortacéspedes de otra ubicación solo se muestran cuando esa ubicación (o "Todas las ubicaciones") está elegida en la cabecera.
- Una programación creada en modo flota se guarda por cortacésped; borrar la copia propia de un cortacésped lo saca de ella.
