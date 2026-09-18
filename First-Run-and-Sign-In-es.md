🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Primer arranque e inicio de sesión

Hay **dos inicios de sesión distintos**, y confundirlos es la duda más común del primer arranque:

1. **Una contraseña del panel** — te la inventas en el primer arranque. Protege la propia página web del
   toolkit, porque esa página es accesible desde tu red.
2. **Tu cuenta de Lymow** — el mismo correo y contraseña (o cuenta de Google o de Apple) que usas en la
   aplicación oficial de Lymow. Es lo que permite al toolkit ver y controlar tu robot.

## Paso 1 — Abrir el panel

| Dónde lo instalaste | Dirección |
|---|---|
| Windows | `http://localhost:8787` (o el acceso directo del escritorio) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, o el enlace que mostró `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Abrir interfaz web** en la página del complemento |

Desde un móvil u otro ordenador, usa `http://<IP-de-ese-ordenador>:8787`.

## Paso 2 — Establecer la contraseña del panel

En el primer arranque te pide crear una contraseña. Elige una **segura** — es lo único
que se interpone entre tu robot y cualquier otra persona que pueda acceder a esa dirección, y también es
lo que protege el enlace para fuera de casa si lo activas más adelante.

Después permaneces con la sesión iniciada en ese navegador; no la estás escribiendo constantemente.

**Cómo se guarda.** Tu contraseña nunca se guarda como texto. Pasa por 600.000 rondas de
PBKDF2-HMAC-SHA256 con una sal aleatoria, y solo se conserva ese resultado — en tu propia máquina, en un archivo
que el instalador nunca distribuye. Al actualizar desde una versión anterior tu contraseña actual sigue funcionando; se
vuelve a asegurar automáticamente la próxima vez que inicies sesión.

**Bloqueo por contraseña incorrecta.** Cinco intentos fallidos bloquean ese dispositivo durante 15 minutos, y la pantalla
de inicio de sesión muestra la cuenta atrás de los intentos que te quedan. Es **por dispositivo**, a propósito: si alguien empieza a
adivinar en tu enlace para fuera de casa, se le bloquea mientras tú puedes seguir iniciando sesión con normalidad desde
casa. El bloqueo sobrevive a un reinicio del toolkit, así que no se puede quitar apagándolo y encendiéndolo.

**¿La has olvidado?** Usa *¿Has olvidado la contraseña?* en la pantalla de inicio de sesión — consulta [Solución de problemas](Troubleshooting-es).
Borra la contraseña del panel y cierra la sesión de tu cuenta de Lymow en el toolkit, para que un desconocido no pueda
llegar a tu robot solo con una contraseña nueva.

## Paso 3 — Iniciar sesión con tu cuenta de Lymow

Elige tu **región** e inicia sesión. La región tiene que coincidir con aquella en la que se creó tu cuenta de
Lymow:

- **Estados Unidos**
- **Europa**
- **Sídney**
- **Hong Kong**

> **¿No aparece el robot?** Nueve de cada diez veces es la región equivocada. Usa **Cerrar sesión** en
> la cabecera y vuelve a iniciar sesión con otra distinta.

### Correo y contraseña

Funciona en todas partes sin pasos adicionales. Es la opción más sencilla, sobre todo en un servidor sin pantalla.

### Iniciar sesión con Google

Compatible con Windows, macOS, Linux, Docker y el complemento de Home Assistant. Cómo se completa
depende de dónde estés sentado:

- **En el ordenador que ejecuta el toolkit** — se abre una ventana de inicio de sesión, eliges tu cuenta de
  Google y termina por sí solo. La ventana puede **cerrarse sola** en cuanto Google
  devuelve el control; es normal. Vuelve a la pestaña del toolkit y ya tienes la sesión iniciada.
- **Viéndolo desde tu móvil u otro ordenador** — el navegador de inicio de sesión se ejecuta **en el ordenador
  del toolkit** y se retransmite dentro del panel. Dos cosas que debes esperar:
  - El **gestor de contraseñas de tu móvil no rellenará nada**, porque el navegador no está en tu
    móvil. Ten tu contraseña de Google a mano para escribirla una vez.
  - Todo lo demás termina por sí solo — nada que copiar ni pegar.

### Iniciar sesión con Apple *(v2.5)*

Para las cuentas de la aplicación Lymow que son cuentas de Apple. Funciona en todos los sitios donde funciona el inicio
de sesión con Google — Windows, macOS, Linux, Docker y el complemento de Home Assistant — y se completa de la misma manera:

- **En el ordenador que ejecuta el toolkit** — la página de inicio de sesión de Apple se abre en tu propio navegador.
  Introduce el correo y la contraseña de tu cuenta de Apple y, después, el código de 6 dígitos que Apple muestra en tu
  iPhone, iPad o Mac. La propia opción **Iniciar sesión con iPhone** de Apple también está disponible aquí.
- **Viéndolo desde tu móvil u otro ordenador** — la página de inicio de sesión se ejecuta **en el ordenador
  del toolkit** y se retransmite dentro del panel. Inicia sesión con el correo y la contraseña de tu cuenta de Apple
  y el código de 6 dígitos; **ahí no se ofrece Iniciar sesión con iPhone**, porque esa opción necesita que el
  navegador sea el dispositivo que está junto a tu iPhone, y este no lo es. El gestor de contraseñas de tu móvil
  tampoco rellenará nada — ten la contraseña a mano para escribirla una vez.

### Mantener la sesión iniciada *(v1.49)*

Tu inicio de sesión en Lymow tiene una duración fijada por la propia nube de Lymow — alrededor de un mes — y nada en el
Toolkit puede prolongarla. Cuando se agota, el Toolkit dice **«Tu token ha caducado; vuelve a iniciar
sesión.»** y vuelve a mostrar esta pantalla, con tu correo y tu región ya rellenados. Tu robot,
su mapa, tus zonas y todos los ajustes quedan intactos, y tu enlace guardado para fuera de casa sigue
funcionando, así que puedes iniciar sesión desde donde estés.

Para que no vuelva a pasar, marca **Mantener la sesión iniciada** antes de iniciar sesión. A partir de entonces el Toolkit
vuelve a iniciar sesión por sí solo. Para hacerlo guarda tu contraseña de Lymow en ese ordenador, así que te pide
confirmación primero y te dice qué la protege ahí:

- **Windows y macOS** la entregan a la protección propia del sistema operativo.
- **Todo lo demás, incluida cualquier Raspberry Pi**, la vincula al hardware de esa máquina — una tarjeta SD
  copiada, una carpeta copiada o una copia de seguridad no abren nada en otra máquina.

Está desactivado de forma predeterminada. Desmárcalo la próxima vez que inicies sesión, o usa **Cerrar sesión**, para eliminar la
contraseña guardada. **Las cuentas de Google y de Apple no pueden usarlo** — no hay ninguna contraseña que guardar, así que Google y
Apple vuelven a preguntar más o menos una vez al mes.

Todo lo que pueda leer alguien con acceso total a ese ordenador, lo puede leer mientras está en ejecución; eso
es cierto para cualquier aplicación que inicia sesión por sí sola, incluida la aplicación oficial de Lymow. Lo que esto evita es que una copia
de tus archivos sirva de algo en otro sitio.

Los detalles de cada plataforma están en su guía de instalación: **[Windows](Install-Windows-es)** ·
**[macOS](Install-macOS-es)** · **[Linux](Install-Linux-es)** · **[Docker](Install-Docker-es)** ·
**[Home Assistant](Install-Home-Assistant-es)**.

## Paso 4 — Elegir tu robot

Si tu cuenta solo tiene **un** robot, el toolkit se conecta a él automáticamente. Con más de uno,
elígelo en la cabecera — y la próxima vez se abrirá con **el robot que usaste por última vez**.

> **Seguridad con varios robots:** cuando cambias de robot, el toolkit muestra *«Cargando el mapa actual
> de este robot…»* hasta que ha llegado el mapa en directo de ese robot. Es a propósito — hace
> imposible enviar un comando contra el mapa del robot equivocado, algo que podría hacer que un robot perdiera
> su posición.

## Paso 5 — Dejar que se caliente

El **Calendario** y el mapa de **Frescura** leen tu historial de cortes *real* de la nube de Lymow, página
a página, más el detalle de cada corte. El toolkit empieza a calentar ambos en cuanto te
conectas, así que normalmente ya están listos cuando los abres — pero la primera vez, o con una
conexión lenta, espera un breve indicador de carga. Después queda en caché, y dejar el toolkit
en ejecución lo mantiene caliente.

## Paso 6 — Configurarlo para el uso real

Una primera pasada razonable:

1. **[Ajustes](Settings-Tab-es)** → establece tus unidades (Imperial/Métrico) y luego la **Zona horaria** (su propia
   sección) — ponla en la zona en la que está el **robot**. Rige todas las horas que el Toolkit muestra y
   todas a las que actúa: registros, el calendario de cortes, las programaciones, las luces nocturnas y las actualizaciones automáticas.
2. **[Ajustes](Settings-Tab-es)** → activa las **[protecciones de seguridad](Safety-Guards-and-Auto-Recovery-es)**
   que quieras. Es la función por la que la mayoría de la gente instala el toolkit.
3. **[Resumen](Overview-Tab-es)** → abre **Ajustes de corte** y revisa tus
   **[ajustes de corte](Cutting-Settings-Explained-es)**.
4. **[Calendario](Calendar-and-Scheduling-es)** → configura una programación.
5. **[Acceso remoto y tu móvil](Remote-Access-and-Phone-es)** → escanea el QR y añádelo a
   tu pantalla de inicio.

## La única regla que hay que recordar

**El toolkit solo funciona mientras está en ejecución.** La programación, la pausa automática de seguridad y la
recuperación de errores, los mapas de calor y la captura del historial ocurren todos en *tu ordenador*, no en el robot.
La pestaña del navegador **no** tiene que estar abierta — pero el programa sí tiene que estar en ejecución. En
Windows y Linux los instaladores lo configuran como un servicio en segundo plano siempre activo; en macOS
dejas `./lymow` en ejecución; con Docker y Home Assistant se encarga el contenedor.

## ¿Atascado?

**[Solución de problemas](Troubleshooting-es)** cubre no-puedo-abrir-la-página, la región equivocada, el robot que no
aparece en la lista y el mensaje «otra aplicación está usando esta cuenta».


## Autenticación en dos pasos en el primer arranque

La pantalla **Crear una contraseña de la aplicación** tiene un interruptor **Activar la autenticación en dos pasos** (v1.51.0). Actívalo y la configuración por QR para tu aplicación de autenticación se ejecuta justo después de establecer la contraseña — consulta **[Autenticación en dos pasos](Two-Factor-Authentication-es)** para la guía completa, códigos de recuperación incluidos.
