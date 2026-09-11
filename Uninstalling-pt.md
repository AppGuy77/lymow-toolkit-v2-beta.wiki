🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · **🇵🇹 Português**

# Desinstalar

Em todas as plataformas, **remover o programa** é separado de **apagar os seus dados** (início de sessão,
cópias de segurança dos mapas, definições, histórico). Remover o programa deixa os dados intactos de
propósito, para que uma reinstalação retome onde ficou. Apagar os dados é um passo deliberado e separado — e
é **irreversível**.

> **Desinstalar o toolkit não toca no seu robô.** Os seus mapas, zonas e as próprias definições do
> robô vivem no robô e na sua conta Lymow. Os agendamentos que criou *no toolkit*
> deixam de disparar, porque correm a partir do seu computador — mas qualquer agendamento feito na aplicação
> oficial Lymow não é afetado.

## Windows

1. Definições → **Aplicações** → **Lymow Toolkit** → **Desinstalar**.

Isso para e remove o serviço `LymowToolkit`, os ficheiros do programa, os atalhos e a
regra da firewall.

2. Para apagar também os seus dados — **irreversível**:

```
C:\ProgramData\Lymow
```

Apague essa pasta. O desinstalador preserva-a intencionalmente.

## macOS

A partir da **v1.44.0** o macOS instala um serviço em segundo plano e uma aplicação no ambiente de trabalho, por isso desinstalar exige
`sudo` — e tem de ser feito a partir da **pasta de instalação real**, que é `/usr/local/lymow-toolkit` se
o instalador se moveu para lá durante a instalação.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Depois apague a própria pasta de instalação.

Saltar o `uninstall.sh` deixa o serviço em segundo plano no lugar: está configurado para se reiniciar a si próprio, por isso
continuaria a arrancar a cada inicialização a partir de uma pasta que apagou.

Nas **versões mais antigas** (antes da v1.44.0) não havia serviço — `bash uninstall.sh` sem `sudo`
bastava, e apagava simplesmente a pasta `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Depois remova a pasta `lymow-ubuntu` se quiser eliminá-la por completo.

## Docker

Pare e remova o contentor, bem como as imagens que ele construiu:

```bash
docker compose down --rmi all
```

A sua pasta **`./data`** não é tocada por isso. Para apagar também o início de sessão guardado, os mapas e as
definições — **irreversível**, e o `docker compose down` deliberadamente *não* o faz por si:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Para uma limpeza completa, apague também as camadas de construção em cache:

```bash
docker builder prune
```

## Home Assistant

Na página da aplicação Lymow Toolkit, clique em **Uninstall**. Isso remove a aplicação e os respetivos dados em conjunto.

Para deixar também de seguir o repositório: **Settings → Apps → Install app → ⋮ → Repositories** →
remova `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(O Home Assistant 2026.2 mudou o nome de **Add-ons** para **Apps**. Numa versão mais antiga esse menu é
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Fazer primeiro uma cópia de segurança

Se houver alguma hipótese de voltar, o que vale a pena guardar são as suas **cópias de segurança dos mapas**. Em
**[Definições](Settings-Tab-pt)** → Mapas, use **Fazer cópia de segurança do mapa atual** para guardar um ponto de restauro na nuvem
de cada mapa antes de apagar seja o que for — ficam na sua conta e podem ser restaurados mais tarde,
mesmo numa instalação nova. Consulte **[Mapas, zonas e cópias de segurança](Maps-Zones-and-Backups-pt)**.
