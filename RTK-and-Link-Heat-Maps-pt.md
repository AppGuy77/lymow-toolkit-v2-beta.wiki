🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · **🇵🇹 Português**

# Mapas de calor de RTK e ligação

Duas sobreposições de calor independentes no mapa, cada uma com as suas próprias definições ⚙️. Mostre uma, ambas ou
nenhuma. São 🧰 exclusivas do Toolkit, são construídas a partir de **todos os cortes que faz** e não acrescentam **nenhum
consumo extra na nuvem** — os dados já estão a circular.

Respondem a duas perguntas diferentes, e saber qual é qual poupa muita adivinhação.

## Primeiro, as duas coisas que podem correr mal

O seu robô posiciona-se com **RTK GPS**: recebe sinais de satélite *e* um fluxo de correção
da sua **estação base RTK**, enviado através de uma **ligação de rádio LoRa**. Ambos têm de funcionar.

| Sobreposição | Pergunta a que responde | Causa típica de uma mancha má |
|---|---|---|
| 🛰 **Calor de precisão** | *O robô consegue ver o céu suficientemente bem aqui?* | Árvores, edifícios, vedações, sinal a refletir nas paredes |
| 📡 **Calor da ligação** | *O robô ainda consegue ouvir a estação base aqui?* | Distância, terreno, uma parede ou declive entre a base e o robô |

**Um robô que sai dos limites é normalmente um problema de Ligação, não de Precisão.** Quando
a ligação de rádio cai, as correções deixam de chegar e a posição desvia-se.

## 🛰 Calor de precisão

Uma grelha colorida que mostra a qualidade da **posição por satélite (RTK)** em toda a sua propriedade —
nítida / degradada / fraca.

Use-o para:

- **Posicionar a sua base RTK.** Mude-a de sítio, corte, compare. Esta é a forma mais rápida de encontrar um sítio
  genuinamente melhor, em vez de adivinhar.
- **Encontrar cantos problemáticos** — aquele canteiro debaixo das árvores onde fica sempre instável.
- **Decidir onde afrouxar ou apertar os limites** (abaixo).

## 📡 Calor da ligação

Quão saudável está a **ligação de rádio base ↔ robô** em cada ponto. Esta é a que encontra
as **zonas sem comunicação** e os verdadeiros **limites de alcance e de terreno** da sua instalação.

Se um canto afastado está sempre vermelho aqui, nenhum ajuste de GPS ajuda — o robô não consegue ouvir
a sua base ali. Coloque a base mais alta ou mais central, ou aceite que esse canto precisa de uma
abordagem diferente.

## Como lê-los

- Ambos dão **mais peso às passagens recentes**, por isso uma zona morta **persistente** destaca-se claramente
  enquanto uma falha pontual se desvanece. Isso é intencional — evita que uma tarde má manche
  o mapa para sempre.
- **Passe o rato sobre qualquer ponto** para ler os números exatos desse local.
- **Escolha as suas próprias cores** para cada banda a partir de uma paleta — sem escrever códigos hexadecimais.
- Só pintam **onde o robô realmente passou**. As áreas em branco significam que ainda não há dados, não
  que os dados sejam bons.

## 📡 Registo automático de quedas 🧰

Se o seu robô **perde aleatoriamente a ligação RTK e fica offline** — e depois volta minutos mais tarde,
às vezes depois de sair dos limites — isto capta-o por si.

O Toolkit regista **por si só cada queda e recuperação**, com:

- uma **data e hora**
- o **local** onde aconteceu
- os **valores da ligação** nesse momento

Assim, uma quebra pouco frequente e aleatória fica registada **sem que tenha de ficar sentado a observar um ecrã de
diagnóstico à espera dela**. Leia-o no **Calor da ligação ⚙️**.

Esta é a coisa mais útil que pode anexar ao reportar um problema do tipo «o meu robô fica sempre offline».

## 🛰 Limites de precisão RTK por zona 🧰

Pode definir **quão precisa tem de ser a posição GPS antes de o Toolkit pausar o robô** — e defini-lo
**separadamente para cada zona ou corredor**.

Porque é que isto importa: um único limiar global obriga a uma escolha impossível se a sua propriedade for mista.
Ser suficientemente rigoroso para a faixa junto à estrada faz com que o robô pare constantemente no campo aberto;
ser suficientemente folgado para o campo significa não haver proteção real onde ela conta.

Por isso:

- **Mais folgado** em áreas amplas e abertas onde um momento de desvio é inofensivo.
- **Mais rigoroso** perto de uma estrada, de um desnível, de um lago ou de um canteiro de flores.
- Onde as zonas se **sobrepõem**, aplica-se o limite **mais rigoroso**.
- Existe um **raio à volta da estação onde a verificação é ignorada**, porque a posição é normalmente
  má mesmo junto à estação — sem essa zona de tolerância, a proteção impediria o robô de alguma vez
  sair.

**Como definir um:** selecione **primeiro** as zonas ou corredores no mapa, depois abra as ⚙️, defina o
valor e prima **Guardar limite nas selecionadas**. As entradas guardadas mostram um crachá 📍 ao passar o rato sobre elas no
mapa. **Limpar substituição nas selecionadas** repõe-nas no limite global. Sem nada selecionado,
o valor que definir *é* o limite global.

### Definir os números

O limite e o raio da estação usam **botões ▼ ▲ com uma caixa onde pode escrever**, não um cursor deslizante. Mantenha um
botão premido para avançar rapidamente; o tamanho do passo torna-se mais fino quanto menor for o número, por isso 0,05 m é tão fácil de
acertar como 87 m — algo que um cursor a abranger toda a gama nunca conseguiria, sobretudo com o dedo.

**Ambos vão até 100 m.** Parece absurdo para um relvado, e para um relvado é. Existe para estações
dentro de uma garagem, de um celeiro ou escondidas atrás da casa, onde o robô pode reportar *dezenas de metros* de
incerteza até recuar para o espaço aberto. Definir um limite tão alto equivale a dizer
«não proteger aqui» — o que é exatamente o correto num sítio onde o robô navega pela câmara de qualquer forma.

> **Se definiu um limite folgado nalgum sítio e ainda assim ele pausa**, certifique-se de que está na v1.39 ou
> mais recente. Antes disso, uma leitura muito má fazia o Toolkit considerar a maior parte da sua propriedade de uma vez
> e depois aplicar o limite mais rigoroso que encontrasse em qualquer lado — por isso o limite folgado que definiu para esse
> ponto exato nunca podia ter efeito. Ganha o limite do sítio onde o robô está realmente agora.

## 📡 Pausa da ligação (LoRa) por zona 🧰

A mesma ideia, aplicada à **ligação de rádio** — e, para a maioria das pessoas, esta é a mais útil.

Os pontos mortos de LoRa seguem o **terreno**, não o seu relvado. Atrás de um alpendre, no fundo de um declive, para lá de um muro de
pedra: a ligação cai ali sempre, e em muitos desses sítios o robô continua a
seguir-se perfeitamente pela câmara. Parar o corte aí não é segurança, é apenas uma
interrupção. Mas duas zonas mais à frente, junto a uma estrada, uma ligação perdida é genuinamente um motivo para parar.

Por isso, cada zona e corredor pode ser definido para um de três comportamentos:

| Comportamento | O que acontece ali |
|---|---|
| **Pausar normalmente** (predefinição) | Usa a sua definição global de proteção da ligação |
| **Só numa descida completa** | Uma quebra real ainda pausa; uma ligação apenas *fraca* é ignorada **aqui** |
| **Nunca pausar aqui** | A proteção da ligação está totalmente desligada nesse ponto |

- Selecione zonas/corredores no mapa, abra o 📡 **Calor da ligação ⚙️**, escolha o comportamento e prima
  **Guardar comportamento nas selecionadas**. Os pontos guardados mostram um crachá 📡 ao passar o rato.
- Onde o robô possa estar em mais do que um ao mesmo tempo, aplica-se a escolha **mais rigorosa** — uma
  isenção nunca se sobrepõe a um vizinho mais rigoroso.
- Uma definição por zona só pode ser *mais folgada* do que a global, nunca mais rigorosa.
- **Ignorar perto da estação** também funciona aqui, pela mesma razão que a proteção de precisão: uma estação num
  edifício é um ponto morto permanente, e pausar ali deixa o robô encalhado no único sítio de onde ele tem
  de conseguir sair a conduzir.

> **Comece com pouco.** Isente o ponto morto específico que confirmou no mapa de calor da ligação — não
> metade da propriedade. A proteção existe porque um robô que perde as correções pode desviar-se para fora
> dos limites, e cada isenção é um sítio onde isso não pode acontecer.

As proteções que atuam sobre tudo isto — pausando e retomando o corte — estão na
página **[Proteções de segurança e recuperação automática](Safety-Guards-and-Auto-Recovery-pt)**.

## Um fluxo de trabalho prático

1. **Corte normalmente durante uma ou duas semanas.** Deixe ambos os mapas de calor preencherem-se.
2. **Veja primeiro o Calor da ligação.** Qualquer área consistentemente má é um problema de colocação da
   base ou de terreno — resolva isso antes de ajustar qualquer outra coisa.
3. **Depois veja o Calor de precisão.** As manchas fracas persistentes debaixo das árvores ou junto à casa são
   física; planeie em torno delas.
4. **Defina limites de precisão por zona** — rigorosos onde um erro sai caro, folgados onde não sai.
5. **Isente os pontos mortos de LoRa confirmados** — aqueles que o Calor da ligação mostra a vermelho sempre, onde
   sabe que o robô continua bem. Use *Só numa descida completa* primeiro; recorra a *Nunca pausar aqui*
   apenas onde nem sequer uma descida completa causa problemas.
6. **Ligue as proteções** na janela ⚙️ de cada mapa de calor, para que o robô pause mesmo em vez de cortar às
   cegas. Cada proteção funciona sozinha — nada nas Definições precisa de estar ligado, e a janela mostra em direto o
   que a proteção vê e faria.
7. **Consulte o registo de quedas** depois de qualquer incidente do tipo «ficou outra vez offline».

## Relacionado

- Números em direto e o gravador RTK: **[Dados avançados](Advanced-Data-Tab-pt)**
- O que pausa e retoma o corte: **[Proteções de segurança](Safety-Guards-and-Auto-Recovery-pt)**


## 🛰 Áreas Flutuante e Sem posição *(v1.46)*

Duas cores extra ao lado das três de precisão, ligadas em conjunto com **Mostrar áreas Flutuante / Sem posição**.
Respondem a uma pergunta diferente das cores de precisão: não *quão apertada foi a posição*, mas
*se havia alguma posição utilizável de todo*.

- **Posição flutuante** — o robô só conseguiu uma posição parcial ali, cerca de 40 cm em vez de centímetros.
  Normalmente árvores, uma parede ou um telhado a reduzir a sua vista do céu.
- **Sem fix** — sem solução RTK: ou nada dos satélites, ou apenas GPS normal,
  com precisão de metros — igualmente inútil para cortar até um limite.

**Os pontos sem posição nunca foram registados antes da v1.46.** Não têm nenhuma leitura de precisão para armazenar, por isso o
mapa simplesmente os descartava — o que significava que a única coisa mais digna de ver era a única coisa em falta. Agora são
registados, e **não** afetam os valores de precisão média e de pior caso mostrados nas
definições do mapa de calor, porque nunca mediram precisão.

As duas cores pintam **por cima** das cores de precisão, por isso uma mancha sem posição nunca fica escondida por baixo
de uma. Também funcionam sozinhas: desligue o calor de precisão e deixe estas ligadas, e só as áreas Flutuante
e Sem posição aparecem.
