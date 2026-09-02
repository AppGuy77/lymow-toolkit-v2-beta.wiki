🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt)

# Autenticación en dos pasos

La autenticación en dos pasos (2FA) es un segundo cerrojo en la **pantalla de inicio de sesión del propio Toolkit**: desbloquear el panel
requiere tu contraseña de la aplicación **más un código de 6 dígitos** de una aplicación de autenticación en tu móvil. Alguien
que averigüe tu contraseña sigue sin poder entrar sin tu móvil.

Es **opcional y está desactivada por defecto**, y protege solo el Toolkit — **el inicio de sesión de tu cuenta de Lymow
no cambia.**

**Sirve cualquier aplicación de autenticación estándar:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator o la integrada del iPhone (Ajustes → Contraseñas).

---

## Situación 1 — ya usas el Toolkit

1. Abre **Ajustes → Seguridad**.
2. Pulsa **Activar la autenticación en dos pasos**.
3. **Escanea el código QR** con tu aplicación de autenticación — o escribe la *clave de configuración* a mano en la aplicación.
4. **Introduce el código de 6 dígitos** que muestra ahora la aplicación. La autenticación en dos pasos solo se activa tras esta comprobación, así que
   nunca puedes activarla y quedarte fuera.
5. **Guarda tus 8 códigos de recuperación.** Se muestran exactamente una vez — ponlos en un gestor de contraseñas o
   en un sitio igual de seguro.

A partir de entonces, iniciar sesión pide: contraseña → código de 6 dígitos.

## Situación 2 — una instalación totalmente nueva

En la pantalla **Crear una contraseña de la aplicación** verás un interruptor **Activar la autenticación en dos pasos**.
Actívalo, establece tu contraseña y la misma configuración por QR (pasos 3–5 de arriba) se ejecuta ahí mismo —
antes de que llegues a ver el panel. Si dejas el interruptor apagado, siempre puedes activarla más tarde
con la Situación 1.

---

## En el día a día

- **Recordar este dispositivo durante 30 días** — márcalo al iniciar sesión en tu propio ordenador o móvil y ese
  navegador se salta el código durante un mes. Nunca lo marques en una máquina compartida o pública.
- **¿Has perdido el móvil?** Escribe uno de tus **códigos de recuperación** en lugar del código de 6 dígitos. Cada uno funciona
  exactamente una vez. Puedes generar un juego nuevo de 8 en Ajustes → Seguridad (lo que retira el juego anterior).
- **¿Has perdido o vendido un dispositivo recordado?** Ajustes → Seguridad → **Olvidar los dispositivos recordados**
  cierra la sesión de todos los navegadores recordados a la vez — a cada uno se le pedirá un código en su próximo inicio de sesión.
- **Desactivarla** requiere un código actual (o un código de recuperación), así que no puede apagarla
  cualquiera que se acerque a un panel desbloqueado.

## Conviene saber

- **A los usuarios de Home Assistant nunca se les pide un código dentro de HA** — Home Assistant ya te había identificado
  antes de abrir el panel. La dirección directa (`:8787`) conserva su contraseña + código.
- **¿Completamente bloqueado?** El restablecimiento **¿Has olvidado la contraseña?** de siempre sigue funcionando, y borra
  la autenticación en dos pasos junto con la contraseña. Como siempre, un restablecimiento también cierra la sesión del Toolkit en tu cuenta de Lymow
  — así que un restablecimiento por sí solo nunca permite a nadie llegar al robot.
- Los códigos son del tipo estándar de 6 dígitos / 30 segundos (TOTP). Los códigos incorrectos cuentan para el mismo
  bloqueo por fuerza bruta que las contraseñas incorrectas.
