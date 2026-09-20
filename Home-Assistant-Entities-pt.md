🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · **🇵🇹 Português**

# O seu robô no Home Assistant

Duas coisas diferentes partilham aqui o nome «Home Assistant», e vale a pena saber qual delas
quer:

| | O que é |
|---|---|
| **[A aplicação (add-on)](Install-Home-Assistant-pt)** | Todo o painel do Toolkit, a correr na sua máquina Home Assistant. |
| **Esta página** | Publica o seu robô **dentro** do Home Assistant como um dispositivo com entidades sobre as quais pode criar automações. |

Funcionam em conjunto, e pode usar qualquer uma delas isoladamente. Esta página é sobre a segunda.

---

## O que obtém

Um dispositivo com cerca de **70 entidades**: bateria, estado e erros, posição RTK, precisão, satélites
e idade das correções, WiFi ou 4G com intensidade do sinal, altura de corte, velocidade das lâminas e de deslocação, área,
tempo e progresso da sessão, totais acumulados, inventário de mapas, firmware e números de série.

**RTK fix** é o veredicto do Toolkit, não o indicador em bruto: o indicador de posicionamento do corta-relva, elevado pela leitura recente do próprio recetor RTK quando este diz Fixo ou Flutuante — o mesmo valor que a proteção de precisão avalia (v2.2.2). O indicador em bruto continua disponível como **Position quality**.

As duas mais úteis são **Current zone** e **Current channel**. O robô não comunica nenhuma delas — o
Toolkit calcula-as a partir da posição dele em relação ao seu mapa. Onde as zonas se sobrepõem, Current zone é a zona que está a ser cortada — a zona que o corte em curso selecionou e ainda não terminou — e não qualquer polígono que por acaso contenha o robô. **In dock channel** a ligar-se é um
gatilho limpo para o portão da garagem, muito melhor do que adivinhar só pelo estado.

Ativar o **controlo** (desligado por defeito) acrescenta: Dock, Dock & cancel task, Cancel task, Clear error,
Self-check, um interruptor WiFi/4G, um interruptor Lights, um controlo Cut height e botões de
condução. **A reposição de fábrica nunca é exposta.**

> A partir da v1.50.2 não há entidade de câmara nem interruptor Camera separados — a câmara em direto vive no
> cartão de controlo remoto do painel (o próprio separador Comando do Toolkit, incorporado abaixo). Se tinha a antiga
> entidade de câmara, a atualização remove-a por si.

---

## Precisa de um broker MQTT

O Home Assistant comunica com dispositivos como este por MQTT, por isso precisa de um broker. A escolha habitual é a
aplicação **Mosquitto broker**, instalada a partir da loja do Home Assistant como qualquer outra aplicação.
Anote o nome de utilizador e a palavra-passe que lhe atribuir.

---

## Configurar

**Definições → Home Assistant** no Toolkit.

1. Ative **Publicar no Home Assistant**.
2. Preencha o endereço, a porta, o nome de utilizador e a palavra-passe do seu broker.
3. Opcionalmente, marque **Permitir que o Home Assistant controle o robô**. Deixe desligado se só quiser
   leituras — com isto desligado, os botões e interruptores não são sequer publicados.
4. Prima **Guardar**.

Só isso já lhe dá o dispositivo e as suas entidades: o Home Assistant descobre-as sozinho, e
não há YAML para escrever.

### Deixe o Toolkit fazer o resto

No topo do mesmo painel está **Configurar Home Assistant**. Cole um token de acesso, prima o botão,
e ele vai:

- **instalar e iniciar o Mosquitto broker** e criar o respetivo início de sessão — não precisa de todo do passo «Precisa
  de um broker MQTT» acima
- adicionar a **integração MQTT** ao Home Assistant
- arquivar o robô numa área **Lawn**
- construir um **painel** para o robô

**Verifica primeiro o que já tem** e lista-o, depois faz apenas o que falta — por isso premir
de novo numa instalação a funcionar demora segundos. Cada passo mostra o **tempo restante**, e o trabalho
corre no próprio Toolkit: pode sair da página, mudar de separador ou recarregar que ele continua. Num
Raspberry Pi a primeira execução demora alguns minutos, quase todos a instalar o broker.

**Obter um token:** no Home Assistant, clique no seu nome de utilizador no fundo da barra lateral, abra
o separador **Security**, desça até **Long-lived access tokens** e clique em **Create Token**. Copie-o
e cole-o no Toolkit. Fica guardado apenas na sua máquina.

**O endereço** pode ficar em branco — usa `homeassistant.local` na porta `8123`. Escreva antes um endereço IP se
esse nome não resolver na sua rede. Não precisa de descobrir se usa HTTPS —
o Toolkit tenta ambos e fica com o que responder.

Prima o botão de novo sempre que quiser. **Atualiza** o que já lá está em vez de fazer
cópias, por isso é seguro voltar a correr depois de uma atualização — e se tiver vários robôs, cada um recebe
o seu próprio painel, com o nome do robô.

---

## O painel que ele constrói

Sensores, controlos e — no topo — o próprio **separador Comando** do Toolkit: a câmara em direto com
o joystick por cima, a telemetria que importa enquanto conduz, as luzes, e os mesmos
controlos de altura de corte e lâminas que tem no Toolkit. Dock e Cancel funcionam enquanto conduz,
e **Stop** sai do controlo remoto em vez de deixar o robô nele.

> ### ⚠️ Lâminas e câmara
> Tal como no Toolkit, a condução remota só é desbloqueada enquanto a imagem da câmara em direto está a chegar,
> e as lâminas param por si próprias se ela parar. Consulte
> **[Segurança e isenção de responsabilidade](Safety-and-Disclaimer-pt)**.

### Se chega ao Home Assistant por HTTPS

Um navegador não mostra uma página `http` dentro de uma `https` — não há forma de contornar isso, nem
definição que o mude. Assim, quando o seu Home Assistant é publicado por `https` (um nome DDNS, um
proxy inverso, Nabu Casa), o cartão de controlo remoto usa a sua **ligação de fora de casa**, que é
`https`. O Toolkit descobre isso sozinho ao perguntar ao Home Assistant como é acedido.

Se o **Acesso remoto** estiver desligado não há endereço `https` para usar, por isso o cartão é omitido
e o relatório da configuração diz-lhe porquê. Tudo o resto — sensores, botões, altura de corte —
continua a funcionar. Volte a ligar o Acesso remoto e o cartão regressa por si.

---

## Notificações no telemóvel

Com **Publicar no Home Assistant** ligado, o Toolkit envia cada movimento do robô como notificação push para a aplicação Home Assistant no telemóvel: começou a cortar, chegou a uma zona selecionada para o corte e começou a cortá-la (as zonas que apenas atravessa pelo caminho não são anunciadas), zona concluída, marcos de progresso, corte concluído com os totais, a regressar à estação, de volta à estação, carga completa, em pausa, erros com o nome da falha, preso, levantado, sem ligação — mais o que o próprio Toolkit fez (um arranque agendado, uma retoma automática, uma pausa por RTK ou por guarda da ligação, um regresso à estação por bateria fraca, uma paragem de segurança). Cada mensagem nomeia o robô, por isso numa frota lê-se «Johnny 5: de volta à estação, a carregar (62%)».

Passam pelo próprio Home Assistant para cada telemóvel com a aplicação Home Assistant Companion (no add-on não é preciso token de acesso). Em **Definições → Home Assistant → Notificações no telemóvel** escolhe os telemóveis, liga ou desliga os quatro grupos de eventos, define os marcos de progresso e o nível de carga completa, e prime **Enviar uma notificação de teste** para ver exatamente o que o Home Assistant respondeu.

**Cada notificação tem o seu próprio interruptor** (v2.2.0). **Escolher notificações…** abre a lista completa das 66 mensagens que o Toolkit pode enviar — uma linha por mensagem, não apenas os quatro grupos — cada uma com um interruptor, o texto exato que o telemóvel vai mostrar, e um botão **Testar** que envia essa mensagem para os seus telemóveis agora. «Ligar todas» / «Desligar todas» por grupo, «Predefinições» e uma caixa de pesquisa; a contagem ao lado do botão mostra quantas estão ligadas. É uma lista única para toda a conta, guardada no Toolkit, por isso todos os navegadores veem o mesmo. Uma mensagem só é enviada quando «Notificações push» está ligado, o seu grupo está ligado e o seu próprio interruptor está ligado; a entidade de evento continua a disparar em cada evento. As mensagens, os seus botões de ação e os textos de exemplo chegam no idioma definido nas Definições. Os botões **Pausa, Retomar, Estação, Cancelar tarefa e Limpar erro** vão na notificação e usam o mesmo caminho de comandos dos botões do painel, por isso precisam de **Permitir que o Home Assistant controle o robô**. Cada evento dispara também uma **entidade de evento** do Home Assistant por robô, para as suas automatizações e avisos por altifalante.

As mensagens do próprio robô também são enviadas — chuva detetada, carregamento anómalo, bloqueio por geovedação, novo firmware, o seu próprio arranque agendado, na estação devido a um erro — cada uma com a sua própria linha na lista, no grupo a que pertence.

As notificações não dependem do registo de eventos: são enviadas mesmo com «Registar eventos» desligado.

---

## Recomeçar do zero — Limpar dados

Ao lado de Configurar está **Limpar dados**. Remove tudo o que o Toolkit colocou no Home Assistant — a integração
MQTT, o painel deste robô (e a sua antiga entidade de câmara, se ainda a tiver), a área Lawn, o início de sessão que criou e o
add-on Mosquitto — e depois limpa as definições do broker, o endereço e o token guardados na sua máquina. Pergunta
primeiro e lista exatamente o que vai remover.

O seu robô, os seus mapas e o seu histórico nunca são tocados, e nada mais no Home Assistant é
tocado. Ligue o robô antes de usar isto se quiser que o painel seja removido também — esses
têm o nome de um robô específico, por isso só os encontra quando um está ligado.

## Problemas?

**«Home Assistant already has an MQTT integration…»** — o Home Assistant permite apenas uma integração
MQTT, e nenhuma das entidades do seu robô chegou pela que ele tem, por isso ela aponta para um
broker diferente. Remova-a em **Settings → Devices & Services → MQTT** e prima Configurar de novo.
Se acabou de ligar a publicação, espere alguns segundos e tente de novo primeiro.

**Nada aparece no Home Assistant** — confirme que **Publicar no Home Assistant** está ligado e que o painel
diz ligado. O endereço do broker, o nome de utilizador e a palavra-passe são os suspeitos do costume.

**Faltam os botões e interruptores** — **Permitir que o Home Assistant controle o robô** está desligado.
Com isto desligado não são sequer publicados, por isso não há nada no Home Assistant para encontrar.

**«Home Assistant rejected the token»** — os tokens podem ser revogados e não sobrevivem a alguns restauros.
Crie um novo e cole-o de novo.

**«Not connected. Check the address, port, username and password.»** — normalmente o início de sessão do broker foi
apagado no Home Assistant. Prima **Configurar Home Assistant** de novo: ele repara que o início de sessão já não
funciona, cria um novo e volta a ligar. Um broker seu nunca é tocado.

Mais em **[Resolução de problemas](Troubleshooting-pt)**.
