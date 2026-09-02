🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · **🇵🇹 Português**

# Atualizar

A partir da **v1.44.0**, o Toolkit avisa quando sai uma versão nova e, no Windows, macOS e
Linux, pode instalá-la por si. O Docker e o Home Assistant mostram o aviso e são atualizados da
forma de sempre.

**Os seus dados são sempre mantidos.** O início de sessão, as cópias de segurança do mapa, as definições, o histórico, os mapas de calor e a
pintura da área cortada sobrevivem a todas as atualizações em todas as plataformas. Nunca tem de iniciar sessão de novo nem
refazer os agendamentos.

Consulte o **[Histórico de versões](Release-History)** para ver o que mudou em cada versão.

## Canal beta

Uma versão beta só se atualiza para betas mais recentes deste repositório; o Toolkit estável nunca oferece uma beta. Para sair da
beta, instale o Toolkit estável a partir de https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — os seus
dados são mantidos. Home Assistant: a beta é um add-on separado (veja [Beta](Beta-pt)).

## O aviso de atualização

Um **⚠️** a piscar aparece ao lado do **📖** no cabeçalho quando há uma versão nova disponível.
Clique nele para ver o que mudou e depois em **Atualizar agora** (Windows, macOS, Linux).

Vai vê-lo parar, instalar e voltar — a página recarrega-se sozinha quando termina. Demora
cerca de um minuto.

**Nunca atualiza enquanto o robô está a trabalhar.** Se o robô estiver a cortar, em pausa, a acoplar ou
a regressar, a atualização espera até ele estar acoplado ou inativo. Uma atualização automática que calhasse
durante um corte é adiada, não saltada.

## Definições → Atualizações

| Definição | O que faz |
|---|---|
| **Procurar atualizações** | Verifica já, em vez de esperar pela próxima verificação agendada |
| **Frequência** | Horas, dias, semanalmente, mensalmente — ou nunca |
| **Instalar atualizações automaticamente** | Desativado por predefinição. Instala à hora que escolher |
| **Instalar às** | A hora do dia para as instalações automáticas — escolha uma em que o robô esteja normalmente acoplado |
| **Versão a reverter** | Voltar a uma versão anterior |

**«Instalar às» usa o [fuso horário do Toolkit](Settings-Tab-pt), não o relógio da máquina onde
corre.** Antes da v1.45.0 usava o relógio do anfitrião, por isso «3:00 AM» num NAS ou servidor configurado em UTC significava
algo completamente diferente. Defina primeiro o fuso.

Só são oferecidas versões reais. As versões de teste (versões `-inc`) nunca são anunciadas.

## Reverter

**Definições → Atualizações → Versão a reverter** instala uma versão anterior.

**Só é possível reverter para a v1.44.0 ou mais recente.** As versões anteriores não têm atualizador, por isso
voltar a uma delas deixá-lo-ia sem forma de atualizar de novo a não ser descarregando à mão.
O seletor não as oferece.

A lista fica vazia até ter uma versão para onde voltar — é normal numa instalação nova, e
a página di-lo em vez de esconder a opção.

Andar para trás é mais arriscado do que andar para a frente: uma versão mais recente consegue ler definições antigas, mas uma
versão mais antiga nunca viu nada mais recente. Só volte atrás se uma versão nova lhe tiver realmente causado
um problema.

## Windows

Use **Atualizar agora**, ou descarregue o **`.msi`** mais recente e execute-o. Instala-se diretamente por
cima — qualquer versão sobre qualquer outra — e limpa tudo depois. O serviço reinicia sozinho
e o ícone da bandeja volta a aparecer.

Vem de uma instalação antiga por **`.exe`**? Desinstale-a primeiro em Definições → Aplicações e depois instale
o `.msi`.

**Espaço em disco.** Até à v1.46.1, todas as máquinas que alguma vez tinham atualizado guardavam o último instalador usado —
cerca de **143 MB**, com o registo de instalação — e nada o removia. A partir da v1.46.2, ambos são
eliminados assim que a atualização fica concluída, e o que já tiver ficado para trás na sua máquina é limpo no
próximo arranque. Uma atualização falhada guarda o instalador e o registo durante uma semana, para que a falha ainda possa ser
diagnosticada. O tamanho mostrado em **Adicionar ou remover programas** também está agora correto; antes era indicado
bem acima do que está realmente instalado.

## macOS

Use **Atualizar agora**. Para atualizar à mão, descarregue a versão `lymow-mac` mais recente e execute:

```bash
sudo bash install.sh
```

O `sudo` é obrigatório a partir da v1.44.0 — consulte **[Instalar no macOS](Install-macOS-pt)** para saber porquê.

## Linux / Ubuntu / Raspberry Pi

Use **Atualizar agora**, ou descarregue a versão `lymow-ubuntu` mais recente, descompacte-a e volte a executar:

```bash
sudo bash install.sh
```

É idempotente — reutiliza o seu início de sessão e as cópias de segurança, atualiza a aplicação e reinicia o serviço.

## Docker

O Toolkit mostra o aviso, mas um contentor não se consegue substituir a si próprio — isso exigiria acesso ao
socket do Docker, que é root no anfitrião. Atualize-o da forma normal:

```bash
docker compose pull
docker compose up -d
```

### Atualizar a partir de uma versão anterior à v1.44.0 — faça isto uma vez

As instalações antigas **constroem a imagem na sua própria máquina** em vez de descarregarem uma pré-construída, por isso
`docker compose pull` não faz nada nelas e cada atualização reconstrói tudo do zero.

Substitua o seu `docker-compose.yml` pelo que vem na nova transferência `lymow-docker`, ou altere a
linha build você mesmo:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Depois, `docker compose pull && docker compose up -d`. A partir daí, as atualizações são uma transferência.
A sua pasta `./data` — início de sessão, definições, cópias de segurança do mapa — fica intacta.

**Para atualizar automaticamente**, execute o [Watchtower](https://containrrr.dev/watchtower/) ao lado dele:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

A sua pasta `./data` não é tocada por nada disto.

## Home Assistant

O Home Assistant mostra um botão **Update** na página do add-on quando sai uma versão nova. Clique
nele — é todo o processo.

**Para atualizar automaticamente**, ative **Auto update** nessa mesma página do add-on. O **Watchdog**,
ao lado, reinicia o add-on se ele alguma vez parar — vale a pena tê-lo ligado para um robô que está a ser monitorizado.

As atualizações do add-on pertencem ao Supervisor, que já sabe fazê-las em segurança, por isso o Toolkit
não tenta fazê-lo sozinho.

## Como sei em que versão estou?

Aparece no cabeçalho do painel. Se alguma vez mostrar **0.0.0**, algo correu mal na
instalação — diga-o num [relatório de erro](Reporting-Bugs-and-Security-pt).

## Devo atualizar?

Sim, em geral — a maioria das versões são correções de problemas que as pessoas encontraram no terreno, e o
[registo de alterações](Release-History) está escrito em linguagem simples para que consiga ver se uma correção o
afeta. Só a versão mais recente é suportada para relatórios de erros e correções de segurança.
