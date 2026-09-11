🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Desinstalar

Todas las plataformas separan **quitar el programa** de **borrar tus datos** (inicio de sesión, copias
de seguridad del mapa, ajustes, historial). Quitar el programa deja tus datos intactos a propósito, para
que una reinstalación continúe donde lo dejaste. Borrar los datos es un paso deliberado y aparte — y
es **irreversible**.

> **Desinstalar el toolkit no toca tu robot.** Tus mapas, zonas y los ajustes propios del robot
> viven en el robot y en tu cuenta de Lymow. Las programaciones que creaste *en el toolkit*
> dejan de ejecutarse, porque se lanzan desde tu ordenador — pero cualquier programación que hicieras en la
> aplicación oficial de Lymow no se ve afectada.

## Windows

1. Configuración → **Aplicaciones** → **Lymow Toolkit** → **Desinstalar**.

Eso detiene y elimina el servicio `LymowToolkit`, los archivos del programa, los accesos directos y la
regla del cortafuegos.

2. Para borrar también tus datos — **irreversible**:

```
C:\ProgramData\Lymow
```

Borra esa carpeta. El desinstalador la conserva intencionadamente.

## macOS

Desde la **v1.44.0** macOS instala un servicio en segundo plano y una aplicación de escritorio, así que desinstalar necesita
`sudo` — y hay que ejecutarlo desde la **carpeta de instalación real**, que es `/usr/local/lymow-toolkit` si
el instalador se movió allí durante la instalación.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Después borra la propia carpeta de instalación.

Saltarse `uninstall.sh` deja el servicio en segundo plano en su sitio: está configurado para reiniciarse solo, así que
seguiría arrancando en cada inicio desde una carpeta que ya has borrado.

En **versiones anteriores** (antes de la v1.44.0) no había servicio — bastaba con `bash uninstall.sh` sin `sudo`,
y luego simplemente borrabas la carpeta `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Después elimina la carpeta `lymow-ubuntu` si quieres que desaparezca del todo.

## Docker

Detén y elimina el contenedor junto con las imágenes que construyó:

```bash
docker compose down --rmi all
```

Tu carpeta **`./data`** no se toca con eso. Para borrar también tu inicio de sesión guardado, mapas y
ajustes — **irreversible**, y `docker compose down` deliberadamente *no* lo hace por ti:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Para empezar completamente de cero, limpia también las capas de compilación en caché:

```bash
docker builder prune
```

## Home Assistant

En la página de la aplicación Lymow Toolkit, pulsa **Desinstalar**. Eso elimina la aplicación y sus datos a la vez.

Para dejar también de seguir el repositorio: **Ajustes → Aplicaciones → Instalar aplicación → ⋮ → Repositorios** →
elimina `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 cambió el nombre de **Complementos** a **Aplicaciones**. En una versión anterior ese menú es
**Ajustes → Complementos → Tienda de complementos → ⋮ → Repositorios**.)*

## Haz una copia de seguridad primero

Si hay alguna posibilidad de que vuelvas, lo que merece la pena guardar son tus **copias de seguridad del mapa**. En
**[Ajustes](Settings-Tab-es)** → Mapas, usa **Hacer copia de seguridad del mapa actual** para guardar un punto de restauración en la nube
de cada mapa antes de borrar nada — se quedan en tu cuenta y pueden restaurarse más tarde,
incluso en una instalación nueva. Consulta **[Mapas, zonas y copias de seguridad](Maps-Zones-and-Backups-es)**.
