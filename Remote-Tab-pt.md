🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · **🇵🇹 Português**

# 📷 Separador Comando

Veja através da câmara do robô e conduza-o você mesmo.

> ⚠️ **Lâminas.** Girar as lâminas manualmente põe lâminas reais em movimento. Mantenha pessoas, animais e mãos afastados, e
> nunca o faça com o robô virado ao contrário ou levantado. Consulte
> **[Segurança e isenção de responsabilidade](Safety-and-Disclaimer-pt)**.

## Câmara em direto e condução 🧰

Veja a câmara em direto e conduza com um joystick no ecrã. As **setas só ficam disponíveis quando a
câmara está mesmo em direto**, para que veja sempre para onde o está a mandar. Rode o seu telemóvel —
ou clique no botão **⛶** sobre a imagem num computador — para uma vista em ecrã inteiro com um minimapa
de posição. Nos telemóveis, trata-se do **verdadeiro ecrã inteiro** do seu telemóvel (as barras do navegador
desaparecem; o iPhone pode pedir um toque). Se o telemóvel sair do ecrã inteiro — teclado, notificação, um
deslize acidental — um botão **⛶** centrado na imagem leva-o diretamente de volta. Premir
**✕ Sair** mantém-no fora até voltar a rodar o telemóvel ou tocar em **⛶** você mesmo.

**Velocidade de condução** — ajusta-se ali mesmo, no separador Comando.

> **Nota sobre a «velocidade de deslocação»:** a velocidade de *corte* do robô é definida no início de um corte, não
> em direto. Não existe nenhum comando na nuvem para mudar a rapidez com que ele se desloca a meio de um corte — esse comando é
> exclusivamente Bluetooth na aplicação oficial — por isso o Toolkit não finge oferecê-lo. A velocidade de condução do separador
> Comando controla a condução manual, e a velocidade de corte encontra-se em
> **[Definições de corte](Cutting-Settings-Explained-pt)**.

## Wi-Fi vs 4G — e a sua fatura de dados

A câmara transmite quer o robô esteja no **Wi-Fi** de sua casa quer esteja lá fora em **4G/rede móvel**.

- **Usa primeiro o Wi-Fi** (sem dados móveis) e passa sozinha para 4G, voltando ao
  Wi-Fi assim que o robô volta a estar acessível por essa via.
- O estado **diz-lhe sempre em qual das duas está**, para que saiba quando está a gastar
  dados móveis.
- **Fora de casa, ou quando a ligação direta não se estabelece, a imagem chega «via Toolkit»** (v2.1.8): o
  Toolkit vai buscar a câmara do corta-relva pela sua rede doméstica e retransmite-a para si pela sua própria
  ligação com sessão iniciada — através da ligação de acesso remoto, do Home Assistant e do Nabu Casa. As páginas
  seguras descodificam-na por software, os iPhones reproduzem-na como HLS da Apple, e num PC Windows numa página
  `http://` simples (Home Assistant na rede local, `http://<address>:8787`) é reproduzida por WebRTC através da
  porta **8788** (UDP + TCP) do computador do Toolkit, que o instalador do Windows abre. Quando a retransmissão
  não consegue mostrar imagem, o estado diz exatamente porquê.
- Um controlo **Ligação da câmara** (**Auto / Wi-Fi / 4G**) permite forçá-la. Deixe-o em **Auto**,
  ou escolha **4G** se o seu corta-relva só funciona por dados móveis. Está em ambas as vistas da câmara, em
  ecrã inteiro e em cada câmara da grelha — uma definição por corta-relva, guardada no servidor, por isso igual
  em todos os dispositivos em que iniciar sessão, e volta sempre à sua última escolha. Um corta-relva nunca
  definido usa Auto.
- **Os níveis de sinal são seus** (v2.1.5). Por predefinição a imagem reconecta quando o WiFi do cortador marca -70 dBm ou melhor, e o Auto sai do WiFi quando a imagem perde cerca de metade dos fotogramas. Se o seu cortador trabalha com sinal mais fraco numa parte do jardim, abra **Definições → Câmara** e mova os cursores: o nível de reconexão WiFi (-95 a -65 dBm), um sinal 4G mínimo opcional antes de cada tentativa 4G, a regra com que o Auto sai do WiFi (fotogramas perdidos por segundo ou um nível de sinal WiFi) e o nível a que o Auto volta. Definidos por cortador e guardados no Toolkit, por isso todos os dispositivos em que inicia sessão usam os mesmos níveis e uma atualização mantém-nos. Uma linha ao vivo mostra o sinal atual do cortador enquanto escolhe.

> ### 📍 O local onde instala o Toolkit é importante — apenas para a câmara
> Tudo o resto passa pela nuvem, por isso o Toolkit pode viver em **qualquer computador sempre ligado
> com internet**. A única exceção é o **caminho gratuito da câmara por Wi-Fi**, que só funciona quando
> o Toolkit está na **mesma rede que o robô**. Instale-o noutro sítio e a câmara
> vai **usar sempre 4G — ou seja, dados móveis do cartão SIM do seu robô**. Para a maioria das pessoas, executá-lo
> em casa, junto do robô, é o melhor: câmara por Wi-Fi gratuita em casa, 4G apenas quando o robô
> sai do alcance do Wi-Fi.

### Se a câmara não arrancar

- **A câmara por Wi-Fi passa sempre para 4G? Verifique primeiro as definições de multicast do seu router.** A
  imagem por Wi-Fi é uma ligação direta entre o seu telemóvel/PC e o robô, e eles encontram-se um ao outro
  por multicast. Ligue o **multicast routing** (LAN → IPTV) *e* o **IGMP Snooping**
  (Wireless → Professional). Com qualquer um deles desligado, a câmara por Wi-Fi nunca consegue ligar — no
  Toolkit *ou* na aplicação oficial Lymow — enquanto o 4G continua a funcionar. Consulte
  **[Resolução de problemas](Troubleshooting-pt)** para um exemplo comprovado.
- O robô tem de estar **acordado**. Uma câmara que indica «a iniciar…» e nunca chega é, na maior parte
  das vezes, um robô a dormir ou acoplado com a câmara sem alimentação — acorde-o e tente com o
  robô fora da estação.
- O arranque por 4G é vigiado: se não chegar vídeo, tenta novamente **uma vez** de forma automática e depois
  diz-lhe claramente que não conseguiu arrancar, em vez de ficar a rodar para sempre.
- Uma transmissão que cai a meio indica **«ligação perdida»** em vez de parecer que ainda está
  a arrancar.

Mais em **[Resolução de problemas](Troubleshooting-pt)**.

## Continua a ver o que o robô está a fazer 🧰

O robô comunica apenas **um** estado de cada vez, por isso, no momento em que assume o controlo remoto, ele comunica
«Controlo remoto» e nada mais — o que antes escondia se estava a carregar, ou se havia um corte
em espera à sua conta.

O Toolkit mostra agora o estado **real** enquanto conduz:

- **A carregar** ou **Carregado** quando está na estação a receber energia.
- **A regressar à estação** quando está a caminho de casa para recarregar.
- **Corte em espera** quando há um corte inacabado por baixo — com **Retomar** ainda disponível.
- **A aguardar** quando não há genuinamente mais nada a acontecer.

O código de estado em bruto continua a ser mostrado por baixo, para que nada lhe fique escondido.

Um **⚡ raio de carregamento** aparece também junto à bateria em todo o lado onde a bateria é mostrada. O robô comunica
o carregamento separadamente do seu estado, por isso o raio mantém-se correto no controlo remoto, a caminho da
estação e a meio de um corte — não pode ser mascarado pelo modo em que estiver.

---

## Girar lâminas manualmente 🧰

Gire as lâminas a pedido, à velocidade escolhida — **Eco, Normal, Potente, Turbo** — o que é útil
para testar se o motor das lâminas está saudável.

> ### 🛟 Regra de segurança incorporada
> **No separador Comando, as lâminas só giram enquanto está a chegar imagem da câmara em direto.** Se o
> vídeo parar — ligação caída, página fechada, falha da câmara — as lâminas param. Isto é
> imposto pelo próprio Toolkit, não pelo navegador, por isso fechar o portátil ou perder o Wi-Fi
> não pode deixar lâminas a girar numa máquina que ninguém está a vigiar.
>
> Isto aplica-se apenas ao giro **manual** das lâminas. O corte autónomo normal não é afetado.

**A velocidade das lâminas é um nível, não um número de rpm.** O robô aceita quatro níveis — Eco, Normal,
Potente, Turbo — por isso o Toolkit mostra nomes em vez de valores de rpm inventados. (As rpm *medidas*
a que as lâminas estão realmente a girar podem ser vistas no diagnóstico de
**[Dados avançados](Advanced-Data-Tab-pt)**.)

**O que vê é o que as lâminas estão a fazer.** O indicador de velocidade das lâminas mostra o estado real
do robô, não o que estiver selecionado na lista — escolher Turbo sem premir Aplicar não
afirma que as lâminas estão em Turbo. Quando a velocidade genuinamente não pode ser conhecida enquanto as lâminas
giram em modo manual, o Toolkit **pára-as** em vez de lhe mostrar um valor desconhecido.

### Controlos na câmara em ecrã inteiro (apenas no separador Comando)

Conduzir manualmente já não significa sair da imagem. Na vista em ecrã inteiro deste separador tem:

- **Botões de velocidade das lâminas** ao longo do lado direito, junto ao joystick — Eco, Normal, Pot., Turbo e **Desligado**.
  Se as lâminas já estiverem a girar, tocar numa velocidade muda-a de imediato. Se estiverem desligadas,
  tocar numa **liga-as**, por isso pede confirmação primeiro e continua a exigir a câmara em direto.
- **Velocidade de condução** e **altura de corte** ao longo da parte inferior. A velocidade de condução aplica-se de imediato (nada é
  enviado ao robô até realmente o dirigir); a altura de corte é enviada quando larga o controlo deslizante.
- **Botões de tarefa** — **Retomar / Pausa**, **Estação** e **Cancelar tarefa** — para que possa parar, enviar para a estação ou retomar o robô sem sair do vídeo. Se o robô parou devido a um erro, um aviso diz-lhe porquê e o botão Estação passa a **⚠ Limpar erro**. Estes mesmos botões estão também na câmara emergente da página Vista geral, que já não é apenas para visualização.

**O controlo remoto limpa um erro por si.** Um robô parado por um erro não se move quando mexe no joystick até o erro ser limpo. A partir da **v1.53.0**, abrir a câmara para conduzir o robô manualmente limpa automaticamente um erro que o tinha parado, por isso ele move-se assim que o dirige — recebe uma mensagem a avisar que aconteceu.

A partir da **v1.50.2**, o controlo deslizante da altura de corte **segue o estado do robô** — mostra a altura de corte, de corredor ou
de estação que o robô está realmente a usar, e é definida no robô quando a câmara do comando arranca. Um
interruptor opcional **Memorizar as minhas definições do Comando** usa, em vez disso, a altura que aplicou aqui da última vez. A
plataforma de corte nunca é movida enquanto um corte está ativamente a decorrer.

**Desligado** pára as lâminas e sai do controlo remoto — a câmara continua a transmitir e o
joystick mantém-se ativo, por isso movê-lo coloca-o imediatamente de volta.

### Tirar os controlos da frente *(v1.49)*

Após alguns segundos sem um toque, os interruptores do mapa e a barra Condução/Plataforma **desvanecem-se**, ficando
apenas a câmara à vista. **Usar o joystick fá-los desaparecer de imediato** — é quando mais precisa de
ver para onde vai. Um toque na imagem trá-los logo de volta, e **Manter os controlos visíveis**
(junto aos interruptores do mapa) desliga o desvanecimento de vez.

Os **botões das lâminas, o Sair e a linha de estado em direto nunca desaparecem.** Um controlo de paragem numa máquina com
lâminas a girar fica sempre onde lhe consegue chegar.

Quando o vídeo não preenche o ecrã, os interruptores do mapa ficam na barra preta ao lado, em vez de
sobre a relva, e a barra Condução/Plataforma fica mesmo no limite inferior, onde a própria plataforma do robô
já tapa a vista.

**Velocidade máxima de condução** está junto das outras definições do robô e é a velocidade a que o robô se desloca quando
empurra o joystick. Não é a velocidade de corte — essa é definida por zona em
**[Definições de corte](Cutting-Settings-Explained-pt)**.

## Conectividade ✅

Também estão na aplicação oficial, por isso são definições reais do robô:

- **Ligação de reserva 4G / rede móvel** — ligue ou desligue a ligação móvel do robô.
- **Luz** — o botão redondo 💡 na câmara liga ou desliga as luzes. Mostra o que o
  **próprio robô** reporta: o seu toque é mantido até o relato posterior do próprio robô concordar e, se o
  robô deixar cair o comando, o Toolkit reenvia-o, até três vezes, antes de mostrar o estado do robô
  e de o dizer no registo de eventos. Toques rápidos terminam onde o seu último toque ficou, e o botão
  pulsa enquanto um comando está a caminho. Um botão tracejado significa que o robô ainda não reportou a sua
  luz e está a ser perguntado. **Enquanto o robô está a carregar na estação, mantém a sua própria luz apagada**,
  por isso um toque nessa altura responde «As luzes ficam apagadas durante o carregamento» em vez de enviar o
  comando; no estado A aguardar, enquanto corta e no controlo remoto a luz funciona. O robô acende a luz sozinho
  em cada regresso à estação; o Toolkit nunca a apaga — o robô precisa dela para ver a estação. *(v2.6-beta)*

O mesmo botão fica ao lado do estado do robô na **[Visão geral](Overview-Tab-pt)**. Para luzes
com temporizador, consulte **Conduzir à noite com luzes** em **[Definições](Settings-Tab-pt)** — esse agendamento
fica guardado no próprio robô.
