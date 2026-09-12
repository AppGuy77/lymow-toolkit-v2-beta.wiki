🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Modo flota

El modo flota maneja **dos o más cortacéspedes como uno solo**. Es la razón de ser de la v2. Todo lo de aquí necesita el interruptor 🚜 de la cabecera, que solo aparece cuando su cuenta Lymow tiene más de un cortacésped.

## El interruptor

🚜 en la cabecera. **Activado:** cada cortacésped de la ubicación elegida se muestra en un solo mapa y los controles de corte actúan sobre la flota. **Desactivado:** el Toolkit de un solo cortacésped tal como antes, con el selector de cortacésped en la cabecera. La elección se recuerda en el servidor: sobrevive a reinicios, otros navegadores y actualizaciones.

## Ubicaciones

**Ajustes → Ubicaciones.** Cree sitios con nombre ("Casa", "Alquiler") y asigne cada cortacésped a uno. En modo flota el selector de cortacésped de la cabecera pasa a ser un **selector de ubicación**: el mapa, las cámaras, los selectores de flota y cada selector de cortacésped muestran solo los cortacéspedes de esa ubicación. "Todas las ubicaciones" muestra todos. Un cortacésped sin asignar solo aparece en "Todas las ubicaciones".

**Ajustes → Zona horaria → Zonas horarias de las ubicaciones:** cada ubicación puede tener su propia zona. Los cortes programados, la luz nocturna y los horarios de la app oficial de los cortacéspedes de ese sitio se rigen por ella. Deje una ubicación en "Zona horaria del toolkit" para usar la zona de arriba; sin ubicaciones, esa única zona cubre a todos.

## El mapa de flota

Las zonas de cada cortacésped en un solo mapa, el contorno de cada uno en su **propio color**, más su posición en directo mientras corta o su base cuando está parado. El mapa se ajusta a la ubicación al abrirse. Las capas que active — área cortada, frescura, calor de precisión, calor de enlace — se dibujan para cada cortacésped. Área cortada y frescura vienen del historial en la nube de cada uno, así que toda instalación muestra la misma imagen.

**Colores de cortacésped:** el punto junto al nombre de un cortacésped en el resumen es un selector de color. Un color que ya usa otro cortacésped se rechaza. El color se guarda en el servidor y se usa en el mapa, la leyenda, el calendario y la cuadrícula de cámaras.

**La píldora de estado** sobre el mapa cuenta la flota: "1 Cortando · 1 Cargando · 0 En pausa", más En espera, Volviendo a la base, Fallo o Mando cuando algún cortacésped está en ese estado.

## Controles de corte en modo flota

La barra flotante se queda. Lo que cambia es adónde va un comando:

- **Iniciar corte:** el botón Cortar está siempre en la barra, incluso mientras otro cortacésped está fuera o en pausa, para que pueda sacar los cortacéspedes de uno en uno. Elija zonas en el mapa de flota — de cualquier cortacésped — y cada zona se envía al cortacésped al que pertenece. Sin elegir nada = usted elige qué cortacéspedes cortan todas sus zonas. En ambos casos el selector solo ofrece los cortacéspedes que pueden empezar ahora — uno que ya está cortando, yendo a la estación o con un corte sin terminar por reanudar no aparece en la lista.
- **Pausa, Reanudar, Base, Cancelar tarea, Borrar fallo:** se abre un selector con **solo los cortacéspedes a los que la acción se aplica ahora** — los que cortan para Pausa, los pausados para Reanudar, los con fallo para Borrar fallo. Toque para elegir y confirme. Un cortacésped en pausa siempre tiene un botón **Reanudar**, en cada página, incluso mientras otro corta.
- A un cortacésped cargando con un **corte sin terminar** se le ofrece **Reanudar**, nunca Iniciar corte (Iniciar tiraría el resto del corte). Base se oculta mientras un cortacésped vuelve, carga o está cargado.
- **Multipasada** en modo flota: elija zonas, fije las pasadas, Iniciar — cada cortacésped ejecuta su propia multipasada con sus zonas.

Cada comando que envía la flota queda en el registro de eventos de ese cortacésped: "Comando enviado: Borrar fallo (selector de flota)".

## Pestañas por cortacésped

En modo flota, **Mando**, **Datos avanzados** y **Ajustes** reciben arriba un selector de **Cortacésped** con los de la ubicación elegida. Elija uno y toda la pestaña se recarga para él: Mando reconecta su socket y su cámara, Datos avanzados recarga cada registro y panel, Ajustes recarga sus secciones por cortacésped (Avisos y errores, Recarga automática, Parámetros, Mapas). Cambiar la ubicación en la cabecera vuelve a rellenar los selectores y pasa cada pestaña a un cortacésped de esa ubicación.

## El calendario

El calendario lista las zonas de todos los cortacéspedes. Elija zonas de cualquiera — cada uno hace las suyas — o programe "todas las zonas" para cada cortacésped de la ubicación. La programación se guarda por cortacésped (una copia cada uno, enlazadas), así que Activar, Ejecutar ahora, Omitir y Eliminar actúan sobre la copia de cada uno. Las selecciones multimapa también se agrupan por cortacésped.

## Cámaras

- **Selector de cámara:** la cámara del mapa tiene un desplegable de cortacéspedes — apúntela a cualquiera.
- **Cuadrícula de cámaras:** 📷 en el mapa en modo flota abre la cámara de cada cortacésped a la vez. Toque una imagen para ver solo esa cámara a pantalla completa (las demás señales se detienen); ⊞ Cuadrícula la devuelve y las reinicia. Cada tarjeta tiene su propio enlace **Auto / WiFi / 4G** (un ajuste por cortacésped, compartido con la pestaña Control remoto y la cámara de Resumen, guardado en el servidor), una **✕** roja para quitar una señal, un interruptor **Mantener** (esa cámara sigue en directo con la página en segundo plano; las demás se detienen y se reinician cuando vuelve), el botón de la luz, la píldora de telemetría y los botones de tarea del cortacésped.
- **Fuera de casa** (el enlace para fuera de casa, Nabu Casa) cada tarjeta usa el relé del Toolkit de inmediato en vez de intentar un
  enlace directo que no puede cruzar el túnel (v2.1.8) — las imágenes llegan en segundos, no al cabo de medio minuto.
- **Teléfonos:** la cuadrícula es una columna en vertical y dos en horizontal; deslice para el resto. La pantalla completa es **solo horizontal**: toque ⛶ en vertical y la imagen se muestra de lado hasta que gire el teléfono; vuelva a vertical y la pantalla completa termina.
- Las señales 4G usan el plan de datos del cortacésped. No hay límite por parte del Toolkit — cada tarjeta decide por sí misma.

## Difundir parámetros de corte

**Ajustes → Difusión** (o un guardado global en el panel de corte sin zonas elegidas): los parámetros de corte globales van a los cortacéspedes que elija — todos están seleccionados al principio. **Conservar personalizados** deja en paz las zonas personalizadas de cada uno; **Sobrescribir zonas** elimina todo ajuste de zona personalizado en los elegidos. La escritura de cada cortacésped se relee y se confirma en su registro de eventos. Los ajustes por zona nunca se difunden: cada cortacésped tiene sus propias zonas en su propio mapa.

## Avisos y errores (por cortacésped)

**La reanudación automática tras una parada** ahora funciona por sí sola. Un fallo detiene el cortacésped, el Toolkit espera su retardo, borra el fallo y envía Reanudar, hasta **Intentos por fallo** veces. En la lista de fallos **desactiva un fallo** (el cortacésped entonces le espera) o le da su propio número de intentos. **Activar auto-pausa de seguridad** solo rige si el Toolkit detiene él mismo el cortacésped cuando aparece un fallo o resistencia en pleno corte. Cada fallo se registra con su nombre digan lo que digan los interruptores, junto con lo que hizo el Toolkit.
