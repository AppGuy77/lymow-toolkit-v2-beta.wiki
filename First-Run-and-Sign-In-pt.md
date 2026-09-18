🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · **🇵🇹 Português**

# Primeira execução e início de sessão

Existem **dois inícios de sessão distintos**, e confundi-los é a dúvida mais comum na primeira execução:

1. **Uma palavra-passe do painel** — é você que a inventa no primeiro arranque. Protege a própria
   página web do Toolkit, porque a página fica acessível a partir da sua rede.
2. **A sua conta Lymow** — o mesmo e-mail e palavra-passe (ou conta Google ou Apple) que usa na
   aplicação oficial Lymow. É isto que permite ao Toolkit ver e controlar o seu robô.

## Passo 1 — Abrir o painel

| Onde o instalou | Endereço |
|---|---|
| Windows | `http://localhost:8787` (ou o atalho no ambiente de trabalho) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, ou a ligação que o `install.sh` mostrou |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** na página do add-on |

A partir de um telemóvel ou de outro computador, use `http://<IP-desse-computador>:8787`.

## Passo 2 — Definir a palavra-passe do painel

No primeiro arranque, pede-lhe para criar uma palavra-passe. Escolha uma **forte** — é a única
coisa que separa o seu robô de qualquer pessoa que consiga chegar a esse endereço, e é também
o que protege a ligação de fora de casa, se a ativar mais tarde.

Depois disso, a sessão fica iniciada nesse navegador; não anda a escrevê-la a toda a hora.

**Como é guardada.** A sua palavra-passe nunca é guardada como texto. Passa por 600 000 rondas de
PBKDF2-HMAC-SHA256 com um salt aleatório, e só esse resultado é conservado — na sua própria máquina, num ficheiro
que o instalador nunca inclui. Ao atualizar a partir de uma versão mais antiga, a palavra-passe existente continua a funcionar; é
reforçada automaticamente na próxima vez que iniciar sessão.

**Bloqueio por palavra-passe errada.** Cinco tentativas falhadas bloqueiam esse dispositivo durante 15 minutos, e o ecrã de
início de sessão mostra quantas tentativas ainda lhe restam. É **por dispositivo**, de propósito: se alguém começar a
adivinhar na sua ligação de fora de casa, fica bloqueado enquanto você continua a poder iniciar sessão normalmente a partir de
casa. O bloqueio sobrevive a um reinício do Toolkit, por isso não pode ser anulado desligando-o e voltando a ligá-lo.

**Esqueceu-se dela?** Use *Esqueceu-se da palavra-passe?* no ecrã de início de sessão — consulte [Resolução de problemas](Troubleshooting-pt).
Apaga a palavra-passe do painel e termina a sessão do Toolkit na sua conta Lymow, para que um estranho não possa
chegar ao seu robô só com uma palavra-passe nova.

## Passo 3 — Iniciar sessão com a sua conta Lymow

Escolha a sua **região** e inicie sessão. A região tem de corresponder àquela em que a sua conta Lymow foi
criada:

- **EUA**
- **Europa**
- **Sydney**
- **Hong Kong**

> **O robô não aparece?** Em nove de cada dez casos é a região errada. Use **Terminar sessão** no
> cabeçalho e inicie sessão novamente com outra.

### E-mail e palavra-passe

Funciona em todo o lado, sem passos extra. A opção mais simples, sobretudo num servidor sem ecrã.

### Iniciar sessão com o Google

Suportado no Windows, macOS, Linux, Docker e no add-on do Home Assistant. A forma como termina
depende de onde você está:

- **No computador que executa o Toolkit** — abre-se uma janela de início de sessão, escolhe a sua conta
  Google e o processo termina sozinho. A janela pode **fechar-se por si própria** no momento em que o Google
  devolve o controlo; é normal. Volte ao separador do Toolkit e a sessão está iniciada.
- **A ver a partir do telemóvel ou de outro computador** — o navegador de início de sessão corre **no computador
  do Toolkit** e é transmitido para o painel. Duas coisas a esperar:
  - O **gestor de palavras-passe do seu telemóvel não vai preencher automaticamente**, porque o navegador não está no seu
    telemóvel. Tenha a palavra-passe do Google à mão para a escrever uma vez.
  - Tudo o resto termina sozinho — nada para copiar ou colar.

### Iniciar sessão com a Apple *(v2.5)*

Para as contas da aplicação Lymow que são Contas Apple. Funciona em todo o lado onde o início de sessão com o Google funciona — Windows,
macOS, Linux, Docker e o add-on do Home Assistant — e termina da mesma forma:

- **No computador que executa o Toolkit** — a página de início de sessão da Apple abre no seu próprio navegador. Introduza
  o e-mail e a palavra-passe da sua Conta Apple e, depois, o código de 6 dígitos que a Apple mostra no seu iPhone, iPad ou
  Mac. A opção **Iniciar sessão com o iPhone** da própria Apple também está disponível aqui.
- **A ver a partir do telemóvel ou de outro computador** — a página de início de sessão corre **no computador
  do Toolkit** e é transmitida para o painel. Inicie sessão com o e-mail e a palavra-passe da sua Conta Apple
  e o código de 6 dígitos; **Iniciar sessão com o iPhone não é oferecido aí**, porque essa opção exige que o
  navegador seja o dispositivo ao lado do seu iPhone, e este não é. O gestor de palavras-passe do seu telemóvel
  também não vai preencher automaticamente — tenha a palavra-passe à mão para a escrever uma vez.

### Manter sessão iniciada *(v1.49)*

O seu início de sessão Lymow tem uma validade definida pela própria nuvem da Lymow — cerca de um mês — e nada no
Toolkit a pode prolongar. Quando expira, o Toolkit diz **«O seu token expirou, inicie sessão novamente.»** e mostra este ecrã de novo, com o seu e-mail e região já preenchidos. O seu robô,
o mapa, as zonas e todas as definições ficam intactos, e a ligação de fora de casa guardada continua a
funcionar, por isso pode iniciar sessão onde quer que esteja.

Para que isso não volte a acontecer, marque **Manter sessão iniciada** antes de iniciar sessão. A partir daí, o Toolkit
volta a iniciar sessão sozinho. Para isso guarda a sua palavra-passe Lymow nesse computador, por isso pede-lhe
primeiro confirmação e explica o que a protege aí:

- **Windows e macOS** entregam-na à proteção do próprio sistema operativo.
- **Tudo o resto, incluindo qualquer Raspberry Pi**, associa-a ao hardware dessa máquina — um cartão
  SD copiado, uma pasta copiada ou uma cópia de segurança não abrem nada noutra máquina.

Está desativado por predefinição. Desmarque-o na próxima vez que iniciar sessão, ou use **Terminar sessão**, para remover a
palavra-passe guardada. **As contas Google e Apple não podem usar isto** — não há palavra-passe para guardar, por isso o Google e
a Apple voltam a pedir cerca de uma vez por mês.

O que alguém com acesso total a esse computador consegue ler, consegue lê-lo enquanto ele está a funcionar; isso
é verdade para qualquer aplicação que inicia sessão sozinha, incluindo a aplicação oficial Lymow. O que isto impede é que uma cópia
dos seus ficheiros seja útil noutro sítio.

Os detalhes de cada plataforma estão no respetivo guia de instalação: **[Windows](Install-Windows-pt)** ·
**[macOS](Install-macOS-pt)** · **[Linux](Install-Linux-pt)** · **[Docker](Install-Docker-pt)** ·
**[Home Assistant](Install-Home-Assistant-pt)**.

## Passo 4 — Escolher o seu robô

Se a sua conta tiver apenas **um** robô, o Toolkit liga-se a ele automaticamente. Com mais do que um,
escolha-o no cabeçalho — e da próxima vez abre **no robô que usou por último**.

> **Segurança com vários robôs:** quando muda de robô, o Toolkit mostra *«A carregar o mapa atual
> deste robô…»* até o mapa em direto desse robô ter chegado. É deliberado — torna
> impossível enviar um comando contra o mapa do robô errado, o que poderia fazer um robô perder
> a sua posição.

## Passo 5 — Deixá-lo aquecer

O **Calendário** e o mapa de **Frescura** leem o seu histórico *real* de cortes da nuvem Lymow, página
a página, mais o detalhe de cada corte. O Toolkit começa a preparar ambos no momento em que
se liga, por isso normalmente já estão prontos quando os abre — mas na primeira abertura, ou numa
ligação lenta, conte com um breve indicador de carregamento. Depois disso fica em cache, e manter o Toolkit
em execução mantém-no pronto.

## Passo 6 — Configurá-lo para uso real

Uma primeira passagem sensata:

1. **[Definições](Settings-Tab-pt)** → defina as unidades (Imperial/Métrico) e depois o **Fuso horário** (secção
   própria) — defina-o para o fuso em que o **robô** está. Rege todas as horas que o Toolkit mostra e
   todas as horas em que age: registos, o calendário de cortes, agendamentos, luzes noturnas e atualizações automáticas.
2. **[Definições](Settings-Tab-pt)** → ative as **[proteções de segurança](Safety-Guards-and-Auto-Recovery-pt)**
   que quiser. É a funcionalidade pela qual a maioria das pessoas instala o Toolkit.
3. **[Visão geral](Overview-Tab-pt)** → abra **Definições de corte** e verifique as suas
   **[definições de corte](Cutting-Settings-Explained-pt)**.
4. **[Calendário](Calendar-and-Scheduling-pt)** → crie um agendamento.
5. **[Acesso remoto e o seu telemóvel](Remote-Access-and-Phone-pt)** → leia o código QR e adicione-o ao
   ecrã principal.

## A única regra a lembrar

**O Toolkit só funciona enquanto está em execução.** Os agendamentos, a pausa automática de segurança e a recuperação
de erros, os mapas de calor e a captura do histórico acontecem todos no *seu computador*, não no robô.
O separador do navegador **não** precisa de estar aberto — mas o programa precisa de estar a correr. No
Windows e no Linux, os instaladores configuram-no como um serviço em segundo plano sempre ativo; no macOS
deixa o `./lymow` a correr; com o Docker e o Home Assistant, o contentor trata disso.

## Encravou?

A **[Resolução de problemas](Troubleshooting-pt)** cobre a página inacessível, a região errada, o robô que não
aparece na lista e a mensagem «outra aplicação está a usar esta conta».


## Autenticação de dois fatores na primeira execução

O ecrã **Criar uma palavra-passe da aplicação** tem um interruptor **Ativar autenticação de dois fatores** (v1.51.0). Ative-o e a configuração por QR para a sua aplicação de autenticação corre logo a seguir a definir a palavra-passe — consulte **[Autenticação de dois fatores](Two-Factor-Authentication-pt)** para o guia completo, códigos de recuperação incluídos.
