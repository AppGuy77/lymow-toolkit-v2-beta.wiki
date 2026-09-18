🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · **🇵🇹 Português**

# Resolução de problemas

Comece por aqui. A maioria dos problemas cabe numa destas categorias.

---

## O mapa parece errado, ou o meu robô não aparece nele

**Antes da v1.49.1**, se o mapa do próprio robô ainda não tivesse chegado, o Toolkit podia desenhar uma **cópia
de segurança guardada anteriormente** — por vezes com meses — sem nada que a assinalasse como tal. Já não o faz:
as cópias de segurança servem apenas para restaurar. Se o mapa não puder ser mostrado, o Toolkit diz-lhe agora porquê
(a dormir, a voltar a ligar, outra aplicação a ocupar a ligação à nuvem da sua conta, ou uma sessão expirada),
e quando mostra a cópia da sua conta Lymow indica a idade dessa cópia.

**Um ícone do robô em falta** num mapa de resto correto era uma falha distinta, também corrigida na v1.49.1: um
robô estacionado no ponto de origem do seu mapa comunicava a posição de uma forma que o mapa descartava. Se o ícone
continuar ausente depois de atualizar, o mapa passa a indicar que nenhuma posição foi comunicada — alguns
robôs só a comunicam enquanto cortam.

## «Refresh Token has expired» / o Toolkit parece ligado mas nada funciona

A sua sessão Lymow expirou. A nuvem da Lymow dá a cada início de sessão uma validade de cerca de um mês e
nada aqui a pode prolongar.

**A partir da v1.49** o Toolkit avisa e mostra por si o ecrã de início de sessão, com o seu e-mail e
região já preenchidos — inicie sessão e está feito. Marque **Manter sessão iniciada** enquanto lá está e
não voltará a perguntar ([como isso é protegido](First-Run-and-Sign-In-pt)).

**Na v1.48.2 e anteriores** não tinha forma de o avisar: a lista de robôs falhava, os botões não faziam nada,
e a solução era **Terminar sessão** (canto superior direito) e voltar a iniciar sessão — a única ação que limpava a
sessão guardada.

Nada no robô é afetado, e a sua ligação guardada para acesso fora de casa continua a funcionar, por isso pode iniciar
sessão onde quer que esteja.

## 🌐 Não consigo abrir o painel de todo

**1. Está mesmo a correr?**

| Plataforma | Verificação |
|---|---|
| Windows | `Get-Service LymowToolkit` no PowerShell — ou use o ícone **Lymow Tray** |
| Linux | `sudo systemctl status lymow` |
| macOS | a janela do Terminal com `./lymow` ainda está aberta? |
| Docker | `docker compose ps` e `docker compose logs --tail 50` |
| Home Assistant | a página do add-on tem de dizer **Started** |

**2. O próprio computador consegue chegar-lhe?**

```bash
curl -v http://localhost:8787
```

- **Funciona localmente, falha noutros dispositivos** → firewall ou IP errado → secção abaixo.
- **Também falha localmente** → consulte os registos:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / o separador **Log** do add-on
  - Procure `Uvicorn running on http://0.0.0.0:8787` — se essa linha faltar, nunca
    arrancou, e o erro acima dela diz porquê.

**3. Usa Docker e funciona em `localhost` mas é recusado a partir do telemóvel?**
Quase de certeza está a usar o ficheiro compose errado. Linux/NAS/Pi usam `docker-compose.yml`;
Docker Desktop em macOS/Windows usa `docker-compose.desktop.yml`. Consulte
**[Instalar com Docker](Install-Docker-pt)**.

---

## 📱 Funciona no computador, mas não a partir do telemóvel

1. **Endereço certo?** Use o **IP na rede local** do computador, não `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Definições do Sistema → Wi-Fi → Detalhes (macOS).
2. **Mesma rede Wi-Fi?** Os telemóveis adoram mudar silenciosamente para a rede móvel, ou para uma rede de convidados
   isolada do resto da rede local.
3. **Firewall** — o suspeito do costume:
   - **Linux:** `sudo ufw status verbose`; se a porta 8787 não estiver permitida:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** aceite o pedido do Docker/Windows, ou num PowerShell com privilégios elevados:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (O instalador `.msi` adiciona estas regras por si — se as removeu, isto volta a criá-las.
     A porta 8788 transporta a imagem da câmara por WiFi para navegadores noutros PCs da sua rede.)
   - **macOS:** Definições do Sistema → Rede → Firewall → permitir ligações recebidas.

---

## 🔑 Problemas de início de sessão

**O meu robô não aparece na lista.**
Nove em cada dez vezes é a **região errada**. Use **Terminar sessão** no cabeçalho e depois inicie sessão
de novo escolhendo **US**, **Europe**, **Sydney** ou **Hong Kong** — a região em que a sua conta Lymow
foi criada.

**Iniciar sessão com o Google ou a Apple não termina.**
- Está a ver a partir de um **telemóvel ou de outro computador**? O navegador de início de sessão corre no **computador
  do Toolkit**, por isso o gestor de palavras-passe do seu telemóvel não consegue preencher automaticamente — escreva a palavra-passe uma vez.
- **Apple a partir de um telemóvel ou de outro computador:** use o e-mail e a palavra-passe da sua Conta Apple mais o
  código de 6 dígitos. A opção **Iniciar sessão com o iPhone** da Apple só é oferecida quando inicia sessão no
  próprio computador do Toolkit.
- A janela de início de sessão **fechar-se sozinha** é normal. Volte ao separador do Toolkit; normalmente
  já tem a sessão iniciada.
- Num **servidor Linux sem ecrã**, o início de sessão usa um Chromium instalado na própria máquina. Se não foi possível instalá-lo,
  use antes **e-mail/palavra-passe** — não precisa de nada disto.
- Consulte **[Primeira execução e início de sessão](First-Run-and-Sign-In-pt)**.

**Esqueci-me da palavra-passe do painel.**
Use **Esqueceu-se da palavra-passe?** no ecrã de bloqueio. Limpa a palavra-passe para que possa definir uma nova e, por
segurança, também termina a sessão do Toolkit na sua conta Lymow — para que ninguém chegue ao seu robô apenas com
uma palavra-passe nova. Depois volta a iniciar sessão na Lymow; os seus mapas, cópias de segurança e definições são mantidos.

Até voltar a iniciar sessão na Lymow, os cortes agendados e as proteções de segurança ficam parados.

---

## 🔌 «Outra aplicação está a usar esta conta» / desliga-se constantemente

**A nuvem da Lymow permite uma ligação por conta.** Se a aplicação oficial no telemóvel, uma segunda
instalação do Toolkit (digamos, um NAS *e* um add-on do Home Assistant) ou outra integração tiverem sessão iniciada
ao mesmo tempo, revezam-se a atirar-se mutuamente para fora de linha.

O Toolkit deteta isto e lida com a situação com elegância — avisa no cabeçalho, abranda
em vez de lutar pela ligação, e regista cada queda no **Registo de eventos**. Comandos
como o interruptor da luz aguentam uma queda breve em vez de falharem.

**A solução:** corra **uma** única instância do Toolkit e feche a aplicação oficial Lymow quando não a estiver
a usar ativamente.

O cabeçalho também distingue **«a voltar a ligar…»** de uma ligação inativa saudável, para que consiga
distinguir um problema real de um momento de sossego.

---

## 🎯 Uma zona é cortada com o padrão ou as definições erradas

Antes da v1.50.3, iniciar um corte podia apagar silenciosamente parte das definições guardadas de uma zona no
robô (o robô substitui as definições de uma zona por inteiro, e o Toolkit escrevia apenas um subconjunto) — uma
zona com ângulo personalizado passava a cortar com o padrão global. A v1.50.3 corrige as escritas, mas uma zona
que já tinha sido apagada continua apagada até ser escrita de novo: **abra as definições dessa zona e
prima Guardar uma vez**. O registo de eventos mostra então «Definições da zona enviadas» e «Definições da zona confirmadas no
robô» com tudo o que a zona vai realmente usar.

## 📷 A câmara não arranca

1. **O robô está acordado?** Um robô na estação, a dormir, não consegue alimentar a câmara. Acorde-o e tente
   com o robô **fora da estação**.
2. **Wi-Fi vs 4G.** O caminho gratuito da câmara por Wi-Fi só funciona quando o **Toolkit está na mesma
   rede que o robô**. Instalado noutro lado, a câmara usa sempre **4G — dados móveis**.
   A linha de estado diz-lhe qual dos dois está a usar.

2b. **O SEU ROUTER TEM DE PERMITIR MULTICAST.** Esta é, de longe, a causa mais comum de «a câmara por Wi-Fi
   nunca liga, cai sempre para 4G» — e parece exatamente uma câmara avariada, tanto no
   Toolkit **como** na aplicação oficial Lymow. A câmara por Wi-Fi é uma **ligação direta entre o seu
   telemóvel/PC e o robô**, e os dois encontram-se através de **multicast** (mDNS). Se o seu router
   bloquear ou podar o multicast entre dispositivos sem fios, nunca se conseguem encontrar, e a imagem nunca
   arranca. Verifique isto no seu router (os nomes variam consoante a marca):

   | Definição | Valor a definir |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Um exemplo que funciona (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Desligar o IGMP Snooping estraga a câmara por
   Wi-Fi** — tem de estar LIGADO, juntamente com o multicast routing.

   Certifique-se também de que o robô e o seu telemóvel/PC estão na **mesma rede** — não numa rede de convidados ou IoT,
   que a maioria dos routers isola deliberadamente de tudo o resto.

   Quando isto acontece, não há nada de errado com o seu robô nem com o Toolkit: o **4G continua a funcionar** porque
   sai pela nuvem em vez de atravessar a sua própria rede.

2c. **Um sinal Wi-Fi FRACO é um problema diferente.** Se o Toolkit disser *«Sinal WiFi demasiado fraco para
   vídeo»* com uma leitura igual ou inferior a **-75 dBm**, nenhuma definição do router vai ajudar — o próprio
   Wi-Fi do robô é demasiado fraco para transportar um fluxo de vídeo do sítio onde está. Aproxime o robô, acrescente
   um ponto de acesso / repetidor perto do relvado, ou use 4G para a câmara. (A telemetria e os comandos são
   minúsculos e sobrevivem a uma ligação fraca muito depois de o vídeo parar.)
3. **Forçar.** O controlo **Ligação da câmara** (Auto / Wi-Fi / 4G) deixa-o escolher. Se o seu
   corta-relva só funciona por dados móveis, defina **4G**. A escolha é por corta-relva e partilhada pelo separador
   Comando, pela câmara da Visão geral e pela grelha, em todos os dispositivos em que iniciar sessão.
3b. **Uma imagem recusada diz porquê.** Quando o Toolkit não mostra uma imagem WiFi, o estado indica o
   motivo — por exemplo, que o corta-relva ainda não comunicou o seu próprio endereço e o registo na nuvem para
   ele é o endereço de outro corta-relva — e tenta novamente sozinho assim que o corta-relva responde. O conselho
   genérico «mesma rede / multicast» só aparece quando nada respondeu de todo.
3c. **«Via Toolkit» é a retransmissão** (v2.1.8). Fora de casa, através do Home Assistant ou do Nabu Casa, ou quando
   a ligação direta não se estabeleceu, o Toolkit vai buscar a câmara pela sua rede doméstica e retransmite-a para si.
   Se o estado disser *«WiFi via Toolkit recusado: …»*, as palavras a seguir são o motivo dado pelo próprio Toolkit —
   por exemplo, o disco de dados estar cheio (o Toolkit indica o espaço livre que ainda tem). Um iPhone que mostre
   **«Toque para iniciar a imagem em direto»** significa que foi o próprio telemóvel a bloquear a reprodução
   automática (Modo de baixo consumo): toque na imagem. Um PC Windows numa página `http://` simples reproduz a
   retransmissão por WebRTC através da porta 8788 do computador do Toolkit; *«não conseguiu alcançar a porta de
   vídeo do computador do Toolkit»* significa que essa porta está bloqueada na firewall do computador do Toolkit
   (o instalador do Windows abre-a; o Docker Desktop precisa dos mapeamentos `8788` do ficheiro compose).
4. **Tenta de novo uma vez por si** em 4G, e depois diz claramente que não conseguiu arrancar em vez de
   ficar a girar para sempre. Uma emissão que cai a meio diz **«ligação perdida»**.
5. **Em macOS ou Linux, antes da v1.44.0, a câmara por Wi-Fi nunca funcionou de todo.** Um componente de que
   precisa (ffmpeg) não era instalado, por isso caía silenciosamente para **4G — dados móveis**, em todas as
   sessões. Atualizar corrige-o — e a partir da v1.50.2 o ffmpeg deixou de ser usado: a câmara por Wi-Fi corre num
   auxiliar muito mais pequeno (go2rtc) que o instalador configura por si, avisando se não conseguir.
6. **Em macOS, instale com `sudo`.** Sem isso o Toolkit corre como uma aplicação de segundo plano comum,
   e o macOS impede essas aplicações de chegar aos dispositivos da sua própria rede — a câmara falha com
   **«No route to host»** apesar de o robô estar acessível. Consulte
   **[Instalar em macOS](Install-macOS-pt)**.

A partir da v1.44.0 o Toolkit diz *porque é que* a câmara falhou em vez de culpar sempre o Wi-Fi — um componente
em falta, um robô inacessível e um fluxo recusado leem-se agora de forma diferente.

Consulte **[Separador Comando](Remote-Tab-pt)**.

---

## 🌍 O código QR só mostra o meu endereço IP local

O ecrã do telemóvel mostra `http://192.168.x.x:8787` e a ligação para acesso fora de casa nunca aparece.

A ligação para fora de casa precisa de um pequeno programa auxiliar. Vem incluído no Windows, Docker e Home Assistant,
e é descarregado quando instala em **Linux ou macOS** — por isso, se essa transferência não terminou, o acesso
fora de casa nunca podia arrancar. Antes da **v1.46.3** nada o dizia, e foi isso que fez parecer que a
ligação era simplesmente lenta.

**Atualize para a v1.46.3 ou mais recente.** O Toolkit instala por si o auxiliar no arranque e sempre que
volta a ligar o acesso fora de casa, verifica se funciona antes de o usar, e o ecrã do telemóvel diz-lhe agora
se está a descarregar ou porque não consegue arrancar. Não há nada para instalar à mão.

Duas outras coisas que vale a pena verificar: tem de ter **sessão iniciada na sua conta Lymow** para a ligação ser
criada, e o interruptor **Acesso remoto** (ao lado do botão QR) tem de estar ligado. Todos os detalhes em
**[Acesso remoto e telemóvel](Remote-Access-and-Phone-pt)**.

---

## 🔁 A marca do Acesso fora de casa alterna sem parar entre A iniciar e Serviço parado

A marca ao lado do interruptor **Acesso fora de casa** alterna de poucos em poucos segundos entre ⌛ A iniciar e ❌ Serviço parado — e, mesmo assim, o endereço mower-xxxx continua a abrir no seu telemóvel.

Antes da **v2.5.1-beta** o relay guardava apenas uma chave por conta Lymow. Com dois toolkits com sessão na mesma conta — um add-on do Home Assistant e um PC, ou um PC novo enquanto o antigo ainda corre — cada um expulsava o outro do relay mais ou menos a cada 30 segundos, e o seu endereço continuava a funcionar a partir daquele que o detinha nesse momento. O toolkit que piscava era o recusado.

**Atualize para a v2.5.1-beta ou mais recente.** Ambos os toolkits ficam agora registados e a marca diz o que realmente se passa: **Chave recusada pelo relay — a registar de novo** resolve-se sozinho em cerca de 30 segundos; **Endereço em uso por outro Toolkit desta conta** significa que o outro toolkit detém o seu endereço (só um pode tê-lo de cada vez, e este volta a verificar a cada 30 segundos); **Relay inacessível** significa que este computador não consegue chegar ao servidor relay neste momento. Se só queria ter um toolkit, termine a sessão — ou desinstale — o que já não usa. Todos os detalhes em **[Acesso remoto e telemóvel](Remote-Access-and-Phone-pt)**.

---

## 🗓️ Um corte agendado não correu

Por ordem de probabilidade:

1. **O Toolkit não estava a correr** — computador desligado, em suspensão, serviço parado, contentor em baixo.
   Os agendamentos disparam a partir do *seu computador*. Esta é a causa número um.
2. **Fuso horário** — **Definições → Fuso horário** (com secção própria desde a v1.45.0); os agendamentos disparam a
   essa hora local, não no fuso horário do navegador nem da máquina que aloja o Toolkit.
3. **O robô não conseguiu arrancar** — na estação com um erro, bateria fraca, ou chuva com «cortar à chuva»
   desligado.
4. **Uma tarefa encadeada no mesmo dia** ainda estava à espera de que o corte anterior terminasse.
5. **Disputa pela ligação** — consulte a secção acima.

O **Registo de eventos** em **[Dados avançados](Advanced-Data-Tab-pt)** diz qual delas foi.

---

## 🌱 A frescura / o Calendário parece errado ou lento

**Demora um bocado na primeira abertura.** Está a ler o seu histórico de cortes **real** a partir da nuvem
da Lymow, página a página. Começa a aquecer assim que se liga e guarda em cache depois disso. Deixar o
Toolkit a correr mantém-no quente.

**Uma zona que cortei continua vermelha.** A frescura só credita zonas que um corte **concluído** comunicou de facto
ter cortado — nunca adivinha. Um corte interrompido, ou um corte que não comunicou nenhuma lista de zonas,
não colore nada. Isto é deliberado: um verde demasiado otimista é pior do que um vermelho desatualizado.

**Está tudo verde / está tudo vermelho.** Verifique os seus limites de dias em
**[Definições](Settings-Tab-pt)** e experimente alternar **Avançado** (que inclui todos os robôs da
conta). Se continuar claramente errado, vale a pena
[comunicar](Reporting-Bugs-and-Security-pt).

---

## 🖌️ A pintura da área cortada parece errada

- **Quase nada pintado, apesar de o progresso dizer 50-60%?** Isso era um erro, corrigido na
  **v1.45.1** — [atualize](Updating-pt). Antes disso o Toolkit desenhava o relatório do robô como um rasto
  fino de pontos em vez das áreas que ele descreve, por isso só se preenchiam faixas estreitas e o
  relvado aberto parecia intocado.
- **A pintura parece muito mais fina do que antes?** É deliberado, desde a **v1.45.2**. Antes era
  desenhada cerca de quatro vezes mais larga — uma banda com cerca de 1,7 m para um robô que corta 16 polegadas — o que
  escondia falhas. Agora é desenhada com a largura de corte real do robô, para que as faixas falhadas e as sobreposições apareçam
  com honestidade. A área cortada preenchida em si não mudou; vem diretamente do robô.
- **Verde por todo o lado exceto algumas manchas dentro de uma zona?** Essas manchas estão corretas — o robô
  comunica os pedaços que teve de saltar (obstáculos, terreno a que não conseguiu chegar), e o Toolkit mostra-os
  em vez de fingir que a zona está inteira.
- **Uma zona concluída mostra agora falhas onde antes ficava verde sólido?** É deliberado, desde a
  **v1.48.2**. Concluir uma zona costumava preencher toda a sua forma, o que pintava por cima de terreno a que o
  robô nunca chegou de facto. O mapa mostra agora apenas o que o robô comunicou ter cortado, por isso uma
  zona concluída pode parecer irregular — e, onde parece, o relvado também está irregular.
- Mostra a **sessão de corte atual** e **apaga-se automaticamente quando começa um novo corte** —
  a partir do Toolkit, da aplicação oficial ou de um agendamento.
- O **botão 🗑️** apaga-a permanentemente até voltar a cortar; esse apagamento sobrevive a reinícios.
- Desligar o interruptor **Cortado** apenas a **oculta** — a gravação continua.
- A pintura só acontece onde o robô corta de facto, por isso os corredores aparecem a azul e as zonas proibidas
  ficam vazias. Isso está correto, não é um erro.

---

## ⏸️ O robô está sempre a pausar (ou nunca pausa)

**Pausa constantemente num mesmo sítio.** Esse sítio está a dizer-lhe algo real — verifique-o em
**[Calor da ligação e Calor de precisão](RTK-and-Link-Heat-Maps-pt)**. Se o robô se orienta mesmo
bem ali com a câmara, defina essa zona ou corredor para **Só em queda total** ou **Nunca pausar
aqui** (proteção da ligação), ou dê-lhe um limite de precisão mais folgado. Defina-o para *esse sítio*, não globalmente.

**Pausa no instante em que o corte começa, mesmo com «Ignorar perto da estação» definido.** Corrigido na v1.41. Duas
falhas distintas: a definição nunca era aplicada na estação, e o valor da proteção de precisão nunca era
guardado, pelo que voltava a 0 a cada nova ligação e reinício. Atualize e depois confirme que o valor continua lá
após um reinício.

**Não sai da estação.** Se a estação fica numa garagem, num barracão ou encostada à casa, a
posição e a ligação de rádio são ambas fracas precisamente aí. Aumente **Ignorar perto da estação** — ambas as proteções têm
um, até 100 m.

**Fez pausa segundos depois de sair da base com «Só GPS» no ecrã, e a app oficial dizia Fixo.** Antes da v2.2.2 a proteção de precisão avaliava só o indicador de posicionamento do corta-relva, e esse indicador mostra Só GPS durante 5 a 30 segundos após cada saída enquanto o recetor RTK continua Fixo com precisão centimétrica. Desde a v2.2.2 o veredicto vem das duas leituras, por isso atualize. Se continuar a acontecer, abra os registos RTK: uma linha com **Qual. pos.** 1 e **RTK** 2 é essa quebra, avalizada pelo recetor; uma linha com **Posição** 0 ou 1 e **RTK** 0 é uma perda real de posição nesse ponto.

**Defini um limite folgado e continua a pausar.** Nas versões anteriores à v1.39, uma leitura muito má fazia o
Toolkit pesar a maior parte do terreno de uma vez e aplicar o limite mais rigoroso que encontrasse em qualquer lado, pelo que um
limite folgado definido para esse sítio exato nunca podia ter efeito. Atualize. Verifique também se nada que *se sobreponha*
a esse sítio tem uma definição mais rigorosa — o mais rigoroso ganha sempre.

**Nunca pausa.** Confirme que o interruptor principal da proteção está ligado na janela ⚙️, e que o Toolkit
está mesmo a correr — as proteções só funcionam enquanto ele corre.

**Pausas aleatórias, ambas as guardas RTK desligadas, nada da app oficial, Retomar funciona sempre.** Era a regra de resistência. O robô comunica «preso: a libertar-se» sempre que recua e vira para passar algo, e todas as versões anteriores à v2.2.3 pausavam-no no instante em que esse estado surgia — interrompendo uma manobra que o robô teria terminado sozinho — e, com a retoma automática desligada, ficava depois em pausa sem código de falha (logo sem notificação da app). Os pontos com mau RTK agravam: aí o robô desvia-se e derrapa mais. Desde a v2.2.3 a regra dá primeiro ao robô **30 segundos** para se libertar sozinho, como faz a app oficial. Atualize e abra o registo de eventos: cada linha **Corte em pausa** diz agora **quem o pausou** — o Toolkit (e que regra, guarda ou botão) ou «não ordenado pelo Toolkit», o que significa que o robô se pausou sozinho ou outra app o fez. Essa linha é a primeira coisa a ler para qualquer pausa inesperada.

## 🎮 O controlo remoto terminou o meu corte

Corrigido na v1.41. Sair do controlo manual costumava cancelar o corte e descartar o seu progresso. Agora
**pausa** o corte, pelo que basta premir **Retomar** e ele continua.

Desde a v2.2.3 essa pausa só acontece quando o robô estava realmente sob controlo remoto. As ações parar, regressar à base e cancelar do Home Assistant também tiram o robô do modo remoto por segurança, e antes da v2.2.3 esse passo pausava um robô que estava simplesmente a cortar. O registo de eventos diz **Saiu do controlo remoto — corte em pausa** ou **Saiu do controlo remoto — o corte não foi pausado**.

## 🔒 «Update check failed — certificate verify failed»

Corrigido na **v1.48.2**. Se estiver numa versão anterior, terá de atualizar à mão uma vez (obtenha
o instalador na [versão mais recente](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
depois disso, as atualizações a partir da aplicação funcionam normalmente.

O Toolkit conseguia iniciar sessão, mostrar o seu robô e funcionar na perfeição, mas falhava a verificar ou instalar
atualizações com um erro de certificado — e a sua própria mensagem sugeria, sem ajudar, que a culpa era de um antivírus ou proxy.
Normalmente não era nenhum dos dois. Partes diferentes do Toolkit verificavam os certificados da Internet
contra listas diferentes, e a parte que trata das atualizações usava uma que está vazia em algumas instalações.
Agora todas as ligações usam a mesma lista verificada, **acrescentada ao que o seu computador já
confia**, por isso nada do que funcionava antes deixa de funcionar.

Se a sua empresa ou o seu antivírus inspecionam mesmo as ligações seguras, o certificado deles não está em
nenhuma lista padrão. Guarde esse certificado num ficheiro e defina **`LYMOW_CA_BUNDLE`** para o seu caminho:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` e depois reinicie
  o serviço Lymow.
- **Linux/macOS:** acrescente `LYMOW_CA_BUNDLE=/path/to/root.pem` ao ambiente do serviço e reinicie-o.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` com o ficheiro dentro do seu `./data` montado.

Se o ficheiro não puder ser lido, o Toolkit avisa em vez de o ignorar silenciosamente.

---

## ⚙️ Uma definição não fica guardada

- **As definições do mapa exigem um robô inativo.** Ângulo de corte, espaçamento, ordem de corte, voltas de perímetro e
  afins são escritos no mapa, e o robô não pode estar a cortar.
- **Verifique a regra por zona.** Nada selecionado = **global**. Zonas selecionadas = só os valores
  que diferem do global se tornam as definições personalizadas **dessas zonas**. Se uma definição parecer
  «reverter», pode estar a olhar para um âmbito diferente daquele em que guardou, ou uma gravação global escolheu
  **Substituir zonas**. Consulte **[Definições de corte](Cutting-Settings-Explained-pt)**.
- **As definições por zona são guardadas no robô**, por isso mantêm-se quer o Toolkit esteja a correr
  quer não. **Análise da configuração do mapa** (Definições → Avançado) lista, para cada zona, o que ela guarda por
  si e com o que vai cortar.
- Cada escrita no mapa é **lida de volta e confirmada**. Se não se aplicou, o Toolkit avisa
  em vez de alegar sucesso.

---

## 🪟 O Windows Defender sinalizou o instalador

O **`.exe`** não assinado pode provocar um falso positivo (frequentemente `Trojan:Script/Wacatac.H!ml`). É
uma peculiaridade conhecida da aprendizagem automática que afeta instaladores não assinados em toda a indústria. **Use o `.msi`**
— é precisamente por isso que é o predefinido. Consulte **[Instalar no Windows](Install-Windows-pt)**.

---

## A versão mostra 0.0.0

Algo correu mal na instalação ou na construção do contentor. Reinstale a partir da
[versão mais recente](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest) e, se
persistir, [comunique-o](Reporting-Bugs-and-Security-pt).

---

## Continua com problemas?

1. Anote a sua **versão** (cabeçalho) e faça um **📋 Copiar** do **Registo de eventos** em
   **[Dados avançados](Advanced-Data-Tab-pt)**.
2. Pergunte no [grupo do Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/), ou abra um
   [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Não cole** as credenciais da sua conta nem dados brutos de mapa/GPS em nenhum sítio público.
