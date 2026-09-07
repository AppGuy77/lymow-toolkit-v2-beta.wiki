🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Instalar en Linux / Ubuntu / Raspberry Pi

Se instala como **servicio en segundo plano 24/7** en Ubuntu, Debian, Raspberry Pi OS y similares.
Funciona en máquinas Intel/AMD y ARM. Es la mejor configuración para la programación, porque la
máquina suele estar siempre encendida.

¿Prefieres un contenedor? Usa **[Docker](Install-Docker-es)** en su lugar — es la misma aplicación.

## 1. Descargar y descomprimir

De la **[última versión](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Instalar

```bash
sudo bash install.sh
```

Eso es toda la instalación. Prepara un entorno local de Python, instala el pequeño asistente de cámara **go2rtc** (necesario para
la cámara en directo por WiFi), instala el servicio en segundo plano, abre el cortafuegos, descarga opcionalmente
el asistente de acceso remoto y, al final, muestra tu **enlace local y un código QR**.

Cada paso informa de lo que ha ocurrido realmente — si algo no se ha podido instalar, lo dice y
muestra el error real en lugar de un mensaje genérico. El enlace que muestra se comprueba antes de
mostrarlo.

El asistente de acceso remoto se descarga en segundo plano para que nunca retrase la instalación, y lo que
ha hecho queda escrito en `vendor/cloudflared/install.log`. Si esa descarga no termina, el toolkit
instala el asistente por sí mismo la próxima vez que arranque (v1.46.3 y posteriores) — no hace falta reinstalar.

Se puede volver a ejecutar sin problema — es idempotente, y volver a ejecutarlo es exactamente la forma de actualizar.

## 3. Abrirlo

- En esta máquina: **http://127.0.0.1:8787**
- Desde un móvil u otro dispositivo en la misma WiFi: el enlace `http://<esta-ip>:8787` que
  mostró `install.sh`.

En el móvil, usa **Añadir a la pantalla de inicio** para tenerlo como un botón de aplicación. Luego sigue
**[Primer arranque e inicio de sesión](First-Run-and-Sign-In-es)**.

## Iniciar sesión con Google — escritorio *y* servidor sin pantalla

El inicio de sesión con correo y contraseña funciona igual en todas partes, sin pasos adicionales. **«Iniciar sesión con
Google»** necesita un navegador real para recoger la respuesta de Google, y `install.sh` prepara el
caso que corresponda al tuyo:

- **Ubuntu de escritorio** (esta máquina tiene un escritorio gráfico): registra un manejador de inicio de sesión,
  así que el inicio de sesión con Google termina por sí solo — haces clic, eliges tu cuenta y listo. Verás
  `[2b] Desktop detected — Google sign-in handler registered`.
  Abrir el panel desde tu **móvil u otro PC** también funciona: el toolkit se da cuenta de que
  quien lo ve no está en esta máquina y muestra el navegador de inicio de sesión dentro del propio panel.
- **Servidor sin pantalla** (Ubuntu Server, una Pi sin escritorio): no hay navegador local que
  recoja la respuesta, así que `install.sh` instala un pequeño navegador en la propia máquina (Chromium) y «Iniciar sesión
  con Google» se abre **dentro del propio panel** — inicias sesión ahí y termina por sí
  solo, sin nada que copiar ni pegar. Verás
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Si Chromium no se puede instalar, recurre a pegar la dirección devuelta — y
  **el inicio de sesión con correo y contraseña evita todo esto** en un servidor.

## El servicio

El instalador crea un servicio de systemd que se inicia al arrancar y se reinicia si falla:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Déjalo en ejecución.** Los cortes programados, las protecciones de seguridad y la captura del historial se ejecutan desde
esta máquina — la pestaña del navegador no tiene que estar abierta, pero el servicio sí tiene que estar activo.

## Opciones

| Variable | Efecto |
|---|---|
| `LYMOW_PORT=8791` | Cambia el puerto en el que escucha — la regla del cortafuegos, el enlace mostrado y el servicio se ajustan a él |
| `LYMOW_NO_REMOTE=1` | Omite la descarga del asistente de acceso remoto durante la instalación |

Por ejemplo: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Actualizar

Desde la **v1.44.0**, el Toolkit te avisa cuando hay una versión nueva y puede instalarla por ti —
**Ajustes → Actualizaciones**, o el ⚠️ de la cabecera. Para actualizar a mano, descarga la versión
más reciente, descomprímela encima o junto a la carpeta antigua y vuelve a ejecutar `sudo bash install.sh`. Reutiliza
tu inicio de sesión y tus copias de seguridad. Consulta **[Actualizar](Updating-es)**.

## Detenerlo

Usa el botón **Apagar** del Toolkit, junto a Cerrar sesión. Pregunta antes, porque mientras el
Toolkit está apagado nadie vigila el robot.

En un servidor sin pantalla, recuerda que necesitarás acceso por terminal o SSH para volver a iniciarlo:

```bash
sudo systemctl start lymow
```

Reiniciar la máquina también lo vuelve a iniciar — apagarlo no desactiva el servicio.

## Desinstalar

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Consulta **[Desinstalar](Uninstalling-es)**.

## ¿Problemas?

- **Accesible en `localhost` pero rechazado desde otros dispositivos** → cortafuegos. Comprueba
  `sudo ufw status verbose`; si el 8787 no está permitido:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (El 8788, UDP + TCP, lleva la imagen de la cámara por WiFi a los navegadores de otros PC de tu red.)
- **No se puede acceder en absoluto** → comprueba `sudo systemctl status lymow` y
  `sudo journalctl -u lymow -n 50`.

Más en **[Solución de problemas](Troubleshooting-es)**.
