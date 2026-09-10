🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · **🇵🇹 Português**

# Proteções de segurança e recuperação automática

🧰 **Apenas no Toolkit.** Isto corre em segundo plano, vigia tanto o **estado** do robô como os seus
**códigos de erro e de aviso**, e intervém automaticamente — pausando o corte quando as condições
pioram, e limpando falhas e retomando quando são os falsos alarmes do dia a dia.

Configure tudo em **[Definições](Settings-Tab-pt)**. Todas as opções têm um **?** que, ao passar o rato,
as explica em linguagem simples, e cada parte pode ser ligada ou desligada de forma independente.

> ### ⚠️ Leia isto antes de confiar em qualquer uma delas
> - **Só funciona enquanto o Toolkit estiver a correr.** É por isso que o serviço em segundo plano
>   sempre ativo é importante. Toolkit desligado = sem proteções.
> - **Não substitui a supervisão.** Nada aqui torna seguro deixar o robô sem vigilância
>   perto de pessoas, animais ou mãos. Consulte **[Segurança e isenção de responsabilidade](Safety-and-Disclaimer-pt)**.
> - **O próprio firmware do robô continua a ter a última palavra.** Recusa-se a mover-se enquanto
>   um perigo real — como estar levantado ou inclinado — persistir, independentemente do que o Toolkit peça. E é
>   exatamente como deve ser.

---

## Cada falha tem a sua própria definição de reinício

*(v1.46)* Em **Definições → Avisos e erros**, os erros e avisos que o robô pode comunicar estão
agrupados pela parte da máquina de onde vêm — **Lâminas e corte, Tração e rodas, Preso /
a deslizar / obstáculos, Acoplamento / carregamento / bateria, Navegação e trajeto, Sensores e câmara, Interno**.
Abra uma categoria para ver o que cada falha significa e escolher duas coisas: se o Toolkit reinicia o
corte nesse caso, e **quantas vezes**.

Isso significa que um toque no para-choques pode tentar uma dúzia de vezes enquanto uma câmara avariada não tenta
de todo. Antes da v1.46, um único interruptor e uma única caixa de «máximo de tentativas de reinício» cobriam todas as falhas ao mesmo tempo.

**Uma falha que está DESLIGADA não é ignorada.** O robô continua a parar, continua a receber o alerta, e ainda
vai para o registo de eventos. O Toolkit simplesmente não a reinicia por si — que é exatamente como o
robô se comporta sem o Toolkit instalado.

### Ligadas por predefinição

Os encravamentos e prisões em que reiniciar no local funciona mesmo: **Robô preso (#21, #66), Lâminas
encravadas (#45), Para-choques encravado (#44), Deslize detetado (#19, #84), Deslize no corredor (#83), Obstáculo
no corredor (#74, #75), Obstáculo no perímetro (#76, #77), Robô a libertar-se (W#24), Deslize das rodas (W#30), Lâminas
presas (W#32), Sobrecorrente das lâminas (W#12)**, e o próprio estado «preso — a libertar-se» do robô.

Tudo o resto está **desligado** até que o ligue.

### Falhas que precisam sempre de si

**Levantado, elevação bloqueada, queda perigosa, inclinação excessiva e fora dos limites.** Enquanto uma destas estiver ativa,
o Toolkit não envia **absolutamente nada** ao robô — não limpa o erro e não o reinicia.
O firmware parou por um motivo, e um robô levantado a reiniciar significa lâminas a girar onde estão
mãos. Não aparecem nas categorias, porque não há nada para configurar.

### Como funciona um reinício

O Toolkit **limpa o erro**, aguarda a contagem decrescente de **Aguardar antes de reiniciar**, envia **Retomar**, e
repete até à contagem própria dessa falha antes de desistir e o alertar. Os alertas nomeiam a falha real —
p. ex. *«Sinal da câmara perdido (#32)»*.

Um reinício não consegue afastar uma falha real. Se a causa continuar lá, o robô simplesmente volta a parar,
que é para isso que serve a contagem de tentativas.

**A retoma é confirmada, não presumida** (v1.45.0). Enviar o comando e comunicar sucesso não é
a mesma coisa que o robô mover-se — antes da v1.45.0 o Toolkit fazia o primeiro, e depois de
uma plataforma de corte elevada apenas cerca de um robô em quatro voltava mesmo a arrancar. Agora vigia o
estado do próprio robô e **continua a reenviar até que o robô esteja mesmo a trabalhar**, registando depois o
resultado no registo de eventos: **`resume_confirmed`** com o número de tentativas que precisou, ou
**`resume_not_confirmed`** com o estado em que o robô ficou preso. Se o seu robô não reiniciar,
é essa segunda entrada que deve procurar — e vale a pena incluí-la se a reportar.

### O que mudou na v1.46

Estas tinham as suas próprias caixas e são agora a definição na linha da sua própria falha. As suas escolhas
existentes foram mantidas.

| Era | Agora |
|---|---|
| Incluir avisos das lâminas na monitorização | As linhas W#11 / W#12 / W#13 / W#32 em **Lâminas e corte** |
| Limpar automaticamente o encravamento do para-choques (E44) + Máx. de limpezas E44 | A linha **Para-choques encravado (#44)** em Obstáculos e para-choques |
| Máx. de tentativas de reinício (um limite para tudo) | A contagem própria de cada falha |
| Com bateria fraca (#31), regressar à estação | A linha **Bateria fraca (#31)** — regressa para carregar, por isso não tem contagem de tentativas |

**Motor sobreaquecido (#2)** e **Sobreaquecimento das lâminas (W#11)** eram reiniciados como tudo o resto antes
da v1.46 e agora esperam por si, a menos que os ligue.

### Recuperação de falhas RTK

Os **erros** de RTK e posicionamento do próprio firmware são agora linhas normais na lista de falhas, em **RTK e posicionamento**, reiniciados a menos que os exclua — já não há um interruptor separado no separador Mapa. O que têm de especial não muda: um fix mau é uma **condição, não um evento**, portanto limpar um enquanto o fix ainda está mau apenas o volta a levantar. O Toolkit espera por isso que o fix volte e **fique** antes de cada tentativa, e uma tentativa retida não custa nada. É algo diferente das guardas de precisão e de ligação abaixo — essas vigiam a qualidade medida e esperam que **recupere**, sem contar.

## 🛟 Levantar a plataforma para desprender

Um robô atolado em relva densa costuma comunicar um **encravamento das lâminas**; um que ficou preso no terreno
comunica **preso** ou um **deslize das rodas**. Em ambos os casos, levantar a plataforma de corte é normalmente tudo o que é preciso
para o deixar sair.

Com isto ligado, a recuperação passa a ser: **limpar o erro → levantar a plataforma até à sua altura máxima → retomar**.
Depois volta à sua altura normal assim que o robô estiver a cortar **de forma limpa** durante o tempo que
definiu — qualquer nova falha reinicia esse relógio, por isso a plataforma nunca é baixada logo de volta para o sítio
que a encravou.

| Definição | |
|---|---|
| **Levantar a plataforma para desprender** | Ligado/desligado — **desligado por predefinição**, já que altera a altura de corte no seu relvado |
| **Tentativas de elevar a plataforma** | 1–5, predefinição **2** |
| **Voltar à altura normal após** | Segundos de corte limpo, predefinição **90** |

- Usado **apenas** para falhas de encravamento / preso / deslize. Uma falha de para-choques, bateria, GPS ou câmara nunca levanta a
  plataforma — uma plataforma mais alta não resolve nenhuma dessas.
- **Limitado de propósito.** Assim que as suas tentativas se esgotam, o Toolkit para, deixa o robô em pausa e
  alerta-o. Uma lâmina genuinamente encravada, ou um robô realmente preso mesmo à altura máxima, não
  pode ser reiniciado para sempre.
- A altura é **sempre reposta** — incluindo se o corte terminar, se cancelar, ou se o Toolkit reiniciar
  a meio de um resgate. Nunca fica deixada elevada.
- Cada elevação e regresso fica no **Registo de eventos** com as alturas e o número da tentativa.

## Resistência das lâminas — encravamento, preso, sobrecorrente, sobreaquecimento

Apanha uma lâmina em dificuldade ou parada **mesmo quando o robô ainda se reporta como «A cortar»**.
Pausa o robô e recupera com as mesmas definições de cima.

Esta é a que salva um motor das lâminas de se cozinhar a si próprio em relva molhada e densa.

## Encravamento do para-choques (erro 44 / «E44»)

O **falso alarme** mais comum nestas máquinas. Quando ativado, o Toolkit **limpa-o e
retoma**, voltando a tentar de poucos em poucos segundos — você define quantas tentativas, ou ilimitadas.

Desde a v1.45.0, espera primeiro por **Aguardar antes de reiniciar (segundos)**, como todas as outras falhas. Antes
limpava instantaneamente, fosse qual fosse o valor que aí tivesse definido, o que fazia a definição parecer avariada.

## Preso / resistência («A libertar-se»)

«Preso: a libertar-se» é a **manobra própria** do robô: bateu em algo, recua, vira e tenta de novo — normalmente livre em segundos. **Parar o robô quando encontra resistência** dá-lhe primeiro **30 segundos** para se libertar sozinho, como faz a app oficial, e só o pausa se continuar preso depois disso. Todas as versões anteriores à v2.2.3 pausavam-no no instante em que esse estado surgia. Um código de bloqueio da lâmina (lâmina encravada) continua a ser tratado de imediato. Reiniciar depois é decidido pela linha «Robô preso: a tentar libertar-se» em Preso, a deslizar e obstáculos.

O registo de eventos anota o momento em que começa: **O robô encontrou resistência — deixa-se libertar**. Se o vir várias vezes por dia no mesmo ponto, esse ponto tem um obstáculo ou um rebordo em que o robô fica sempre preso.

## 🛰 Proteção de precisão RTK

Pausa o corte quando a **qualidade da posição se degrada** — má vista do céu, posição a derivar — e retoma
quando recupera, para que não esteja a cortar sem ter a certeza de onde está.

A proteção funciona sozinha: nada nas Definições precisa de estar ligado. Você escolhe os gatilhos:

- um cursor de **precisão «pior do que»**
- **pausar com fix Float** (a leitura Float do robô, cerca de 40 cm)
- **pausa em Sem posição** (nenhuma posição por satélite, ou só GPS simples com precisão de metros). Avaliada com duas leituras: o indicador de posicionamento do corta-relva e o estado do próprio recetor RTK, que a proteção pede a cada poucos segundos — uma leitura recente Fixo ou Flutuante do recetor conta como posição, porque o indicador sozinho mostra Só GPS durante 5 a 30 segundos após cada saída da base enquanto o recetor continua Fixo com precisão centimétrica (v2.2.2)

As duas regras extra ficam a cinzento até a própria proteção estar ligada — uma opção nunca é ativável sem o
interruptor de que precisa, e um toque numa opção a cinzento nomeia esse interruptor. A janela mostra em direto o que
a proteção vê e faria, cada pausa é confirmada pelo estado Em pausa do próprio robô, e uma pausa que a proteção reteve
(dentro do raio de exclusão da estação, durante o acoplamento) ou não conseguiu confirmar é escrita no registo de
eventos.

Os limites podem ser definidos **por zona ou corredor** — rigorosos junto a uma estrada, folgados em campo aberto —
com um **raio de tolerância à volta da estação** onde a verificação é ignorada (a posição costuma ser fraca
mesmo junto à estação, e sem a tolerância o robô nunca conseguiria sair). Consulte
**[Mapas de calor RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**.

Cada pausa e retoma é **registada com a localização e a precisão** do momento.

## 📡 Proteção da ligação RTK

Uma proteção **separada e independente** que pausa o corte no momento em que a **ligação rádio entre a
estação base RTK e o robô cai**.

Este é o modo de falha em que um robô deixa de receber correções e **deriva para fora dos limites**,
e é um problema diferente de uma má posição por satélite — que é por isso que é uma proteção diferente.

- Ela **pausa no local**, espera, e **retoma automaticamente** assim que a ligação estiver estavelmente de volta.
- Deliberadamente **não acopla automaticamente**, porque o acoplamento também precisa da ligação.
- Opcional: *pausar também quando a ligação está apenas fraca*, não só totalmente caída.
- **Por zona e por corredor:** os pontos mortos LoRa acompanham o terreno, e em muitos deles o robô
  orienta-se bem pela câmara — por isso cada zona ou corredor pode ser definido para **pausar normalmente**, **só numa
  perda total** (ignorar aí uma ligação fraca), ou **nunca pausar aqui**. O mais rigoroso vence onde se
  sobrepõem, e uma definição por zona só pode alguma vez ser mais folgada do que a sua global.
- **Ignorar junto à estação:** uma estação numa garagem ou barracão é um ponto morto permanente; pode dizer à
  proteção para deixar o robô em paz dentro de uma distância definida dela, para que deixe de ficar preso no
  único sítio de onde tem de conseguir sair.

Ambas se definem no 📡 **Calor da ligação ⚙️** do mapa — consulte
**[Mapas de calor RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**.

Corra-a a par da proteção de precisão, sozinha, ou nenhuma delas — cooperam, por isso nunca
lutam uma com a outra sobre quando retomar. Cada pausa e retoma é registada com a localização e
os valores da ligação.

## Bateria fraca (#31) → regressar à estação

Um erro de bateria fraca envia o robô a **carregar e depois retomar automaticamente**, em vez de o deixar
preso algures no quintal.

---

## O próprio «regressar à estação num erro» do robô 🏠

O seu robô tem a sua **própria** definição que o manda para casa no momento em que embate em qualquer erro. É a mesma
definição da aplicação oficial Lymow, e o Toolkit agora mostra-a e define-a (**Definições → Segurança**)
para que as duas nunca possam discordar.

**Sobrepõe-se à retoma automática, e vence sempre.** O robô age em segundos após um erro, enquanto
a retoma automática espera deliberadamente (15 segundos por predefinição) antes de limpar e retomar. Por isso, com isto
ligado, o resultado habitual é um robô encontrado **a carregar na estação com um corte por terminar** em vez de
um que se pôs a andar de novo por si.

- Deixe-a **ligada** se prefere que um robô em apuros se estacione a si próprio, em segurança, em casa.
- **Desligue-a** se quer que a retoma automática o ponha a andar de novo onde parou.

Como as duas não podem funcionar ao mesmo tempo, **ligar Ativar Pausa automática de segurança desliga isto no
robô** — envia mesmo a ordem, e mostra o interruptor bloqueado em desligado com o motivo. Antes da v1.45.0 o
Toolkit dizia que o tinha feito, mas nunca enviava nada, por isso o robô continuava a conduzir-se sozinho para casa enquanto
o ecrã dizia o contrário.

De qualquer forma, o Toolkit regista a passagem de controlo no registo de eventos.

**Se depois manda o robô sair de novo é decisão sua, não do Toolkit.** A partir da v1.46.2, um
corte por terminar só é retomado depois de carregar quando **Ativar recarregar e retomar** está ligado
(**Definições → Recarga automática**, guardado no robô) — e sai ao **seu** nível de «Retomar após carregar até».
Com essa definição desligada, o corte fica estacionado até que o retome você mesmo.

**Acoplar é uma instrução.** Se mandar o robô para casa com o botão Acoplar, ele fica em casa mesmo
com o recarregar e retomar ligado. Só **Retomar**, ou iniciar um novo corte, o manda sair
de novo. Antes da v1.46.2 o Toolkit podia mandá-lo sair por si próprio depois de carregar — incluindo
quando o tinha acoplado de propósito, para o pôr fora da chuva.

## 📡 Sinal RTK fraco (#15)

Um sinal RTK fraco é uma **condição, não um evento pontual**. Limpar a falha enquanto o sinal ainda está
fraco simplesmente volta a levantá-la, por isso a partir da v1.46.2 a recuperação **espera que a posição volte e se mantenha**
antes de limpar. As tentativas retidas durante a espera **não contam para o seu limite de tentativas**, por isso um
robô que perde a posição debaixo de uma árvore durante alguns minutos não é dado como perdido ao fim de três tentativas.

O seu interruptor e a contagem de tentativas ficam com os outros controlos RTK, em **Calor de precisão** no Mapa — e não
na lista de Avisos e erros.

## O que fica registado

Cada pausa de segurança, retoma automática e nova tentativa vai para o **Registo de eventos** em
**[Dados avançados](Advanced-Data-Tab-pt)**, com uma data e hora, a localização, e as leituras que
a desencadearam. As ações de segurança são **sempre** registadas, mesmo que tenha desligado o fluxo
geral de erros/avisos.

**O registo é mantido em disco.** Sobrevive a reinícios, atualizações e ao fechar do navegador — por isso «o que fez
o Toolkit às 3 da manhã?» é uma pergunta a que consegue mesmo responder na manhã seguinte.

O **📋 Copiar** nesse registo é o que deve anexar a um relatório de erro.

## Configuração inicial sugerida

| Proteção | Sugerido |
|---|---|
| Limpeza automática do encravamento do para-choques (E44) | **Ligado** — é quase sempre um falso alarme |
| Reinícios de falha | Agora tudo reinicia por predefinição — desligue as falhas que prefere ver você mesmo, e mantenha as **Tentativas** globais modestas (um punhado, não dezenas) |
| Resistência das lâminas | **Ligado** |
| Proteção de precisão RTK | **Ligada**, folgada globalmente, rigorosa em zonas junto a estradas ou desníveis |
| Proteção da ligação RTK | **Ligada** se alguma vez teve o robô a ficar offline a meio de um corte — depois isente os pontos mortos específicos que confirmou no mapa de calor da ligação |
| Bateria fraca → estação | **Ligado** |
| Levantar a plataforma para desprender | **Ligado** se corta relva alta ou terreno irregular — 2 tentativas, regresso a 90 s |

Comece conservador e depois olhe para o **Registo de eventos** ao fim de uma semana. Se uma proteção está a
pausar constantemente, o problema não é a proteção — está a dizer-lhe algo de real sobre aquele sítio.

---

## ⚠️ Ajude a melhorar isto

A recuperação de falhas precisa de **feedback do mundo real** — há mais códigos de erro por aí do que
qualquer relvado alguma vez irá produzir. Se o seu robô lançar um código e o Toolkit o tratar bem, ou
o tratar mal, diga-o, por favor:

- **Qual o código** (o Registo de eventos nomeia-o)
- **O que aconteceu** — recuperou, entrou em ciclo, ou desistiu?
- **O que esperava**

Publique-o no [grupo do Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) ou abra uma
[issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose). É genuinamente
assim que a lógica de recuperação fica melhor.
