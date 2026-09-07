🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · **🇵🇹 Português**

# Instalar com Docker

Executa o toolkit num contentor em Linux, num NAS (Synology/QNAP), num Raspberry Pi, em macOS ou
em Windows. A imagem compila-se **nativamente para o seu CPU** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) e Apple Silicon.

Usa o Home Assistant OS? Use antes o **[add-on para Home Assistant](Install-Home-Assistant-pt)**.

## A única coisa a acertar: qual o ficheiro compose

Existem **dois** ficheiros compose, e escolher o errado é, de longe, o problema mais comum com o Docker.

| O seu sistema | Comando |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Porquê:** o `docker-compose.yml` predefinido usa `network_mode: host`, que é a configuração
fiável em Linux/NAS/Pi — aí, a rede bridge do Docker muitas vezes não reencaminha uma porta publicada para
o resto da sua rede local, dando o sintoma clássico de «funciona em `localhost`, recusado a partir do meu telemóvel».
No Docker Desktop (Mac/Windows), o modo host é apenas localhost, por isso esses usam
`docker-compose.desktop.yml`, que publica a porta 8787 corretamente (e a 8788, UDP + TCP, para a imagem da
câmara por WiFi noutros PCs da sua rede).

Dica para evitar escrever `-f` de cada vez:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Instalar o Docker

- **Linux:** Docker Engine + o plugin Compose — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (backend WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Permissões em Linux:** se o seu utilizador não for root nem pertencer ao grupo `docker`, anteponha
> `sudo` a todos os comandos `docker`. Para evitar isso: `sudo usermod -aG docker $USER`, depois termine a sessão
> e volte a iniciá-la.

## 2. Transferir e descompactar

A partir da **[versão mais recente](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**,
transfira **`lymow-docker-vX.Y.Z.tar.gz`**, descompacte-o e faça `cd` para a pasta.

## 3. Iniciar

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

A primeira execução compila a imagem, o que demora alguns minutos (mais num Pi). Depois disso
arranca de imediato.

## 4. Abrir

**http://localhost:8787** no anfitrião, ou **http://\<host-IP\>:8787** a partir de um telemóvel ou de outro
computador na mesma rede. Depois siga **[Primeira execução e início de sessão](First-Run-and-Sign-In-pt)**.

**Iniciar sessão com o Google** funciona aqui sem qualquer configuração extra: o contentor inclui o Chromium, pelo que
o navegador de início de sessão abre diretamente dentro do painel e termina por si só — sem copiar/colar.

## Os seus dados

Tudo o que lhe importa — início de sessão, cópias de segurança do mapa, definições, histórico — fica na pasta **`./data`**
ao lado do `docker-compose.yml` (montada no contentor em `/app/data`). Sobrevive a
`docker compose down`, `up` e a recompilações da imagem.

## Comandos do dia a dia

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Em Mac/Windows, acrescente `-f docker-compose.desktop.yml` a cada um.)

## O contentor está ativo mas a página não carrega

Siga estes passos por ordem. `0B / 0B` em NET I/O no `docker stats` é normal e
**não** significa que esteja em baixo.

1. **O anfitrião consegue chegar-lhe?**
   ```bash
   curl -v http://localhost:8787
   ```
   Funciona localmente mas não a partir de outros dispositivos → firewall ou IP errado (passos 3–4).
   Falha também localmente → passo 2.
2. **Arrancou sem erros, e a que endereço se ligou?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Firewall** —
   - Linux: `sudo ufw status verbose`; se a porta 8787 não estiver permitida,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (a porta 8788, UDP + TCP, transporta a imagem da câmara por WiFi para navegadores noutros PCs da sua rede)
   - Windows: permita TCP 8787 e UDP + TCP 8788 de entrada (aceite os pedidos do Docker, ou numa PowerShell elevada:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: aprove o pedido, ou Definições do Sistema → Rede → Firewall.
4. **IP certo?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), ou Definições do Sistema →
   Wi-Fi → Detalhes (macOS). Depois abra `http://<that-IP>:8787`.
5. **Porta já em uso?** No Docker Desktop, edite `docker-compose.desktop.yml` e altere o
   número da esquerda, p. ex. `- "8888:8787"`, e use depois `http://localhost:8888`.

## Atualizações automáticas

O Toolkit mostra um ⚠️ quando sai uma nova versão, mas um contentor não consegue substituir-se a si próprio — isso
exigiria o socket do Docker, que é root no anfitrião. Atualize-o com:

```bash
docker compose pull
docker compose up -d
```

Para que isso aconteça automaticamente, execute o [Watchtower](https://containrrr.dev/watchtower/) ao lado dele:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

A sua pasta `./data` — início de sessão, definições, cópias de segurança do mapa — não é afetada por nada disto.

## Desinstalar / começar do zero

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
A sua pasta `./data` não é afetada por isso.

Para eliminar também o início de sessão guardado, os mapas e as definições — **irreversível**, e o `docker compose
down` deliberadamente *não* o faz:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
E para limpar também as camadas de compilação em cache: `docker builder prune`.

## Lojas de aplicações de NAS: Unraid, UGREEN, Synology, QNAP

Desde a **v1.45.0**, a imagem é publicada também no Docker Hub, pelo que aparece quando **pesquisa**,
em vez de ter de colar um caminho de registo.

- **Unraid** — separador **Apps**, pesquise **lymow** e depois Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — na aplicação Docker, pesquise **lymow** no registo, ou obtenha
  `appguy77/lymow-toolkit` pelo nome.
- **Docker Desktop / linha de comandos**:

```bash
docker pull appguy77/lymow-toolkit
```

Fixe uma versão, se preferir: `appguy77/lymow-toolkit:1.45.1`.

**Defina o modo de rede como `host`** em qualquer um destes, tal como no ficheiro compose predefinido — as
bridges dos NAS muitas vezes não reencaminham uma porta publicada para o resto da sua rede local, e o Toolkit
parece então «iniciado mas inacessível». Consulte a nota no topo desta página.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` continua a funcionar e é o que o ficheiro compose e o add-on para Home Assistant
usam — os dois registos contêm a imagem idêntica, com os mesmos digests. O Docker Hub existe apenas
porque as interfaces dos NAS só conseguem pesquisar nele.

## Avançado: uma imagem para todos os CPUs

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
A maioria das pessoas não precisa disto — um simples `docker compose up -d` já compila para o seu CPU.
