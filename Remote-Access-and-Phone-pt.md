🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · **🇵🇹 Português**

# Acesso remoto e o seu telemóvel

Duas coisas diferentes, muitas vezes confundidas:

1. **Na sua própria rede Wi-Fi** — chegue ao Toolkit em `http://<computer-IP>:8787`. Funciona logo
   à partida, nada sai da sua rede.
2. **Fora de casa** — uma ligação segura e gratuita que funciona a partir de qualquer lugar, **sem conta
   para criar, sem configuração do router e sem redirecionamento de portas**.

## Na sua rede Wi-Fi doméstica

Descubra o endereço do computador que executa o Toolkit:

| SO | Como |
|---|---|
| Windows | `ipconfig` no PowerShell → **IPv4 Address** |
| macOS |  → System Settings → Wi-Fi → Details |
| Linux | `hostname -I` ou `ip addr` |
| Home Assistant | o IP da máquina do Home Assistant |

Depois, no telemóvel (mesma rede Wi-Fi): `http://<that-IP>:8787`.

Se não ligar, é quase sempre a **firewall** do anfitrião — consulte
**[Resolução de problemas](Troubleshooting-pt)**.

## Fora de casa — a ligação permanente

Em **[Definições](Settings-Tab-pt)** → telemóvel e acesso remoto, o Toolkit dá-lhe uma ligação que
funciona a partir de qualquer lugar através da internet.

- **Permanente.** O endereço **mantém-se o mesmo** depois de o robô ou o Toolkit reiniciarem. (Nas
  versões mais antigas, o endereço mudava a cada reinício, o que fazia com que os códigos QR guardados deixassem
  de funcionar. Isso está corrigido.)
- **Verificada antes de ser mostrada.** O Toolkit confirma que a ligação liga mesmo antes de
  mostrar o código QR — por isso nunca lê uma ligação morta.
- **Sem conta, sem alterações ao router.** O seu computador liga para *fora*; nada é redirecionado por portas.
- **Continua protegida pela palavra-passe do painel.** A ligação não remove a autenticação.

## Desligar o acesso fora de casa

Algumas pessoas preferem que o Toolkit esteja acessível **apenas** a partir da sua própria rede — por exemplo, se
já usa uma VPN para chegar a casa. Existe um interruptor para isso, mesmo ao lado do botão **QR** na
barra no topo do painel, com o nome **Acesso remoto**. Está **ligado** por predefinição.

**O que «desligado» faz mesmo.** Não se limita a esconder a ligação — **encerra o túnel de acesso fora de
casa**. O endereço `mower-xxxx.lymowtk.cc` deixa de funcionar para toda a gente, incluindo você, e nada
seu fica acessível a partir da internet. O QR do telemóvel passa então a dar o seu endereço doméstico
(`http://your-ip:8787`) e mais nada.

**Uma VPN continua a funcionar.** Com o interruptor desligado, ainda pode chegar ao Toolkit através de uma VPN, porque uma VPN
coloca o seu telemóvel na rede doméstica — o endereço doméstico funciona sem mais configuração.

**Não o pode desligar enquanto está fora.** Se estiver a ver o painel *através* da ligação
remota, o interruptor fica esbatido, para que não corte acidentalmente a sua própria ligação. Faça-o a partir
de casa ou através da sua VPN.

**Voltar a ligar funciona a partir de qualquer lugar** — a ligação remota regressa sozinha em poucos segundos.

**O que significa a marca ao lado do interruptor.** ✅ a ligação remota está ativa. ⌛ **A iniciar** — está a ligar. Uma ❌ vermelha vem com um motivo curto: **Chave recusada pelo relay — a registar de novo** resolve-se sozinho em cerca de 30 segundos. **Endereço em uso por outro Toolkit desta conta** significa que um segundo toolkit com sessão na mesma conta Lymow — por exemplo um add-on do Home Assistant e um PC — já detém o seu endereço; só um pode tê-lo de cada vez, e este volta a verificar a cada 30 segundos e assume quando o outro desaparece. **A recuperar o endereço de uma cópia antiga deste Toolkit** significa que um túnel deixado pela versão anterior neste computador ainda mantinha o endereço e a nova versão está a recuperá-lo, o que demora alguns segundos. **O relay recusou este endereço — a registar de novo** significa que não há ninguém por trás do endereço e o relay ainda não conhece a chave deste Toolkit para ele; regista-se de novo sozinho. **Relay inacessível** significa que este computador não consegue chegar ao servidor relay neste momento. **Serviço parado** significa que o acesso fora de casa está desligado ou o seu auxiliar não está a correr neste computador.

**Fica memorizado.** A definição sobrevive a reinícios, rearranques e atualizações. Se o desligar, mantém-se
desligado até o voltar a ligar.

## Adicione-o ao ecrã principal do telemóvel

1. Abra o Toolkit no telemóvel — leia o **código QR** em Definições ou escreva o endereço.
2. Use a opção **Adicionar ao ecrã principal** do seu navegador:
   - **iPhone/iPad (Safari):** botão Partilhar → *Adicionar ao ecrã principal*
   - **Android (Chrome):** menu ⋮ → *Adicionar ao ecrã principal* / *Instalar aplicação*
3. Passa a comportar-se como um ícone de aplicação — ecrã inteiro, sem elementos do navegador.

Leia o QR uma vez e guarde-o. Continuará a funcionar.

## 🔒 Segurança — leia esta parte, por favor

A ligação de acesso fora de casa torna o seu painel acessível **a partir da internet**. Continua
protegido pela palavra-passe do painel, mas essa palavra-passe é agora a única coisa entre a
internet e uma máquina com lâminas.

- **Use uma palavra-passe do painel forte e única.** Não uma que use noutro sítio qualquer.
- **Só na rede local ou por VPN é mais seguro.** Se nunca precisar mesmo de acesso fora de casa, não ligue
  a ligação remota. Se estiver à vontade com uma VPN para a sua rede doméstica, essa é a
  opção mais segura de todas.
- **Desligue-o quando não precisar.** Use o interruptor **Acesso remoto** ao lado do botão
  QR (ver [acima](#turning-away-from-home-access-off)) — desligado encerra o túnel
  por completo, e uma VPN continua a deixá-lo entrar.
- **As palavras-passe erradas têm limite de tentativas.** Cinco inícios de sessão falhados bloqueiam esse dispositivo durante 15
  minutos. É por dispositivo, por isso alguém a adivinhar na sua ligação remota não o pode bloquear a *si*.
- **Qualquer pessoa com a ligação e a sua palavra-passe pode conduzir o seu robô.** Trate-a em conformidade.

Não existe conta partilhada nem serviço de terceiros a guardar as suas credenciais Lymow — a
ligação apenas cria um túnel até ao *seu* Toolkit — mas a exposição é real, por isso faça a palavra-passe valer.

### Desligá-lo

Desligue a ligação remota em **[Definições](Settings-Tab-pt)**. No Linux e no macOS pode também não
instalar de todo o auxiliar no momento da instalação:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

O acesso na rede local não é afetado de qualquer das formas.

## Preciso disto para os agendamentos?

**Não.** Os agendamentos disparam a partir do computador que executa o Toolkit, quer consiga ver o
painel quer não. O acesso remoto serve apenas para *você* o ver e premir botões a partir de outro lugar.

## Resolução de problemas

**O código QR ou a ligação não aparecem.**
Surge assim que tiver a sessão iniciada na sua conta Lymow, e só depois de o Toolkit ter
verificado que a ligação liga. Dê-lhe um momento após o arranque.

Se o ecrã do telemóvel continuar a mostrar apenas o seu **endereço de WiFi doméstico** (`http://192.168.x.x:8787`),
leia o que diz por baixo — a partir da **v1.46.3** indica-lhe se o auxiliar de acesso remoto ainda
está a transferir ou porque é que o acesso fora de casa não consegue arrancar.

Esse auxiliar está incluído no Windows, no Docker e no Home Assistant, e é transferido no **Linux e no
macOS**. Se essa transferência não terminou quando instalou, o acesso fora de casa nunca conseguiria arrancar —
nas versões anteriores à v1.46.3, sem qualquer mensagem. **Atualize para a v1.46.3 ou mais recente**: o Toolkit
instala o auxiliar ele próprio no arranque e sempre que volta a ligar o acesso fora de casa. Nada para
instalar à mão.

Para verificar diretamente, na máquina do Toolkit:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` significa que o auxiliar está bem e o problema está noutro lado; `missing`, `broken` ou `failed` é
o próprio auxiliar. O instalador também escreve o que fez em `vendor/cloudflared/install.log`
dentro da pasta do seu Toolkit.

**Funcionava, agora não funciona.**
Verifique se o Toolkit ainda está a correr e se a máquina tem internet. Se a sua ligação à internet
caiu, a ligação restabelece-se sozinha assim que voltar.

**Prefiro não o usar de todo.**
Consulte «Desligá-lo» acima — o acesso na rede local continua a funcionar bem.

Mais em **[Resolução de problemas](Troubleshooting-pt)**.
