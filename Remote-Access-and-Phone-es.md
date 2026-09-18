🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Acceso remoto y tu móvil

Dos cosas distintas, que se confunden a menudo:

1. **En tu propia Wi-Fi** — accede al toolkit en `http://<IP-del-ordenador>:8787`. Funciona sin
   configurar nada; nada sale de tu red.
2. **Fuera de casa** — un enlace seguro y gratuito que funciona desde cualquier sitio, **sin crear
   ninguna cuenta, sin configurar el router y sin abrir puertos**.

## En la Wi-Fi de casa

Averigua la dirección del ordenador que ejecuta el toolkit:

| SO | Cómo |
|---|---|
| Windows | `ipconfig` en PowerShell → **Dirección IPv4** |
| macOS |  → Ajustes del Sistema → Wi-Fi → Detalles |
| Linux | `hostname -I` o `ip addr` |
| Home Assistant | la IP de tu máquina de Home Assistant |

Después, en tu móvil (misma Wi-Fi): `http://<esa-IP>:8787`.

Si no conecta, casi siempre es el **cortafuegos** del equipo — consulta
**[Solución de problemas](Troubleshooting-es)**.

## Fuera de casa — el enlace permanente

En **[Ajustes](Settings-Tab-es)** → móvil y acceso remoto, el toolkit te da un enlace que
funciona desde cualquier sitio a través de internet.

- **Permanente.** La dirección **sigue siendo la misma** después de reiniciar el robot o el toolkit. (En
  versiones anteriores la dirección cambiaba con cada reinicio, que es lo que hacía que los códigos QR guardados dejaran
  de funcionar. Eso está corregido.)
- **Verificado antes de mostrarse.** El toolkit comprueba que el enlace conecta de verdad antes de
  mostrar el código QR — así nunca escaneas un enlace muerto.
- **Sin cuenta, sin cambios en el router.** Tu ordenador llama *hacia fuera*; no se abre ningún puerto.
- **Sigue detrás de la contraseña de tu panel.** El enlace no elimina la autenticación.

## Desactivar el acceso desde fuera de casa

Algunas personas prefieren que el toolkit sea accesible **solo** desde su propia red — por ejemplo si
ya usas una VPN para entrar en casa. Hay un interruptor para eso, justo al lado del botón **QR** en la
barra superior del panel, con la etiqueta **Acceso remoto**. Está **activado** por defecto.

**Qué hace «desactivado» en realidad.** No se limita a ocultar el enlace — **apaga el túnel de acceso
desde fuera de casa**. La dirección `mower-xxxx.lymowtk.cc` deja de funcionar para todo el mundo, incluido tú, y nada
tuyo es accesible desde internet. El QR para el móvil pasa entonces a dar tu dirección de casa
(`http://tu-ip:8787`) y nada más.

**Una VPN sigue funcionando.** Con el interruptor desactivado aún puedes llegar al toolkit por VPN, porque una VPN
mete tu móvil en tu red de casa — la dirección de casa simplemente funciona, sin configuración adicional.

**No puedes desactivarlo mientras estás fuera.** Si estás viendo el panel *a través* del enlace para fuera
de casa, el interruptor aparece atenuado, para que no cortes tu propia conexión sin querer. Hazlo desde
casa o por tu VPN.

**Volver a activarlo funciona desde cualquier sitio** — el enlace para fuera de casa vuelve solo en unos segundos.

**Qué significa la marca junto al interruptor.** ✅ el enlace exterior funciona. ⌛ **Iniciando**: se está conectando. Una ❌ roja viene con un motivo breve: **Clave rechazada por el relay — volviendo a registrar** se cura sola en unos 30 segundos. **Dirección en uso por otro Toolkit de esta cuenta** significa que un segundo toolkit con sesión en la misma cuenta Lymow (por ejemplo un add-on de Home Assistant y un PC) ya tiene tu dirección; solo puede tenerla uno a la vez, y este vuelve a comprobar cada 30 segundos y toma el relevo cuando el otro desaparece. **Recuperando la dirección de una copia antigua de este Toolkit** significa que un túnel que dejó la versión anterior en este equipo aún retenía la dirección y la nueva versión la está recuperando, lo que tarda unos segundos. **El relay rechazó esta dirección — registrando de nuevo** significa que no hay nadie detrás de la dirección y el relay aún no conoce la clave de este Toolkit para ella; se registra de nuevo por sí solo. **Relay inaccesible** significa que este ordenador no llega ahora al servidor relay. **El servicio no está en marcha** significa que el acceso fuera de casa está desactivado o su ayudante no se ejecuta en este ordenador.

**Se recuerda.** El ajuste sobrevive a reinicios del programa, del equipo y a actualizaciones. Si lo desactivas, se queda
desactivado hasta que lo vuelvas a activar.

## Añádelo a la pantalla de inicio de tu móvil

1. Abre el toolkit en tu móvil — escanea el **código QR** en Ajustes o escribe la dirección.
2. Usa la opción **Añadir a pantalla de inicio** de tu navegador:
   - **iPhone/iPad (Safari):** botón Compartir → *Añadir a pantalla de inicio*
   - **Android (Chrome):** menú ⋮ → *Añadir a pantalla de inicio* / *Instalar aplicación*
3. Ahora se comporta como el icono de una aplicación — a pantalla completa, sin la interfaz del navegador.

Escanea el QR una vez y guárdalo. Seguirá funcionando.

## 🔒 Seguridad — lee esta parte, por favor

El enlace para fuera de casa hace que tu panel sea accesible **desde internet**. Sigue
protegido por la contraseña de tu panel, pero esa contraseña es ahora lo único que hay entre
internet y una máquina con cuchillas.

- **Usa una contraseña de panel fuerte y única.** No una que uses en otro sitio.
- **Solo LAN o una VPN es más seguro.** Si en realidad nunca necesitas acceso fuera de casa, no actives
  el enlace remoto. Si te manejas con una VPN hacia tu red de casa, esa es la opción
  más segura de todas.
- **Desactívalo cuando no lo necesites.** Usa el interruptor **Acceso remoto** junto al botón
  QR (ver [más arriba](#turning-away-from-home-access-off)) — desactivado apaga el túnel
  por completo, y una VPN sigue dejándote entrar.
- **Las contraseñas incorrectas tienen límite de intentos.** Cinco inicios de sesión fallidos bloquean ese dispositivo durante 15
  minutos. Es por dispositivo, así que alguien que pruebe contraseñas en tu enlace para fuera de casa no puede bloquearte *a ti*.
- **Cualquiera con el enlace y tu contraseña puede conducir tu robot.** Trátalo en consecuencia.

No hay ninguna cuenta compartida ni ningún servicio de terceros que guarde tus credenciales de Lymow — el
enlace solo hace de túnel hasta *tu* toolkit — pero la exposición es real, así que haz que la contraseña valga.

### Desactivarlo

Desactiva el enlace remoto en **[Ajustes](Settings-Tab-es)**. En Linux y macOS también puedes saltarte
por completo la instalación del ayudante en el momento de instalar:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

El acceso por LAN no se ve afectado en ningún caso.

## ¿Necesito esto para la programación?

**No.** Las programaciones se lanzan desde el ordenador que ejecuta el toolkit, puedas ver el
panel o no. El acceso remoto es solo para que *tú* lo mires y pulses botones desde otro sitio.

## Solución de problemas

**El código QR o el enlace no aparece.**
Aparece una vez que has iniciado sesión en tu cuenta de Lymow, y solo después de que el toolkit haya
verificado que el enlace conecta. Dale un momento tras el arranque.

Si la pantalla del móvil sigue mostrando solo tu **dirección de la Wi-Fi de casa** (`http://192.168.x.x:8787`),
lee lo que dice debajo — desde la **v1.46.3** te dice si el ayudante de acceso remoto
todavía se está descargando o por qué el acceso remoto no puede arrancar.

Ese ayudante viene incluido en Windows, Docker y Home Assistant, y se descarga en **Linux y
macOS**. Si esa descarga no terminó cuando instalaste, el acceso remoto nunca pudo arrancar —
en versiones anteriores a la v1.46.3 sin ningún mensaje. **Actualiza a la v1.46.3 o posterior**: el toolkit
instala el ayudante por sí mismo al arrancar y cada vez que vuelves a activar el acceso remoto. Nada que
instalar a mano.

Para comprobarlo directamente, en la máquina del toolkit:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` significa que el ayudante está bien y el problema está en otra parte; `missing`, `broken` o `failed` es
el propio ayudante. El instalador también escribe lo que hizo en `vendor/cloudflared/install.log`
dentro de tu carpeta del toolkit.

**Funcionaba y ahora no.**
Comprueba que el toolkit sigue en ejecución y que la máquina tiene internet. Si tu conexión a internet
se cayó, el enlace se restablece por sí solo cuando vuelve.

**Prefiero no usarlo en absoluto.**
Mira «Desactivarlo» más arriba — el acceso por LAN sigue funcionando perfectamente.

Más en **[Solución de problemas](Troubleshooting-es)**.
