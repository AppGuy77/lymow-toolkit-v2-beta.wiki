🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · **🇵🇹 Português**

# Definições de corte explicadas

Abra as **Definições de corte** a partir do mapa no **[separador Visão geral](Overview-Tab-pt)**. Está tudo em
comandos deslizantes (fácil no telemóvel), com uma **pré-visualização em direto do ângulo de corte** que desenha as faixas de corte nas
suas zonas à medida que arrasta.

Um único botão **Guardar todas as definições** guarda todo o painel, e as suas escolhas ficam **memorizadas** —
não voltam aos valores antigos e sobrevivem a um navegador novo.

> **Nada aqui altera um corte que já esteja a decorrer.** *(v1.47.1)* O robô guarda estas
> definições e usa-as a partir do **próximo** corte — é assim que a máquina funciona, não é uma limitação do
> Toolkit. Para experimentar uma definição diferente na relva que está a cortar agora: pare o corte, guarde e
> volte a iniciá-lo. As versões anteriores tinham um botão **Aplicar ao robô** que dava a entender o contrário; foi
> removido, juntamente com a divisão entre definições «em direto» e «de mapa».

---

## 🔑 A única regra que decide onde vai cada definição

> **Nada selecionado → as definições são GLOBAIS, para todas as zonas.**
> **Zonas selecionadas no mapa → apenas os valores que DIFEREM do global passam a ser as definições
> personalizadas dessas zonas.** Tudo o resto continua a seguir o global.

É a mesma regra que a aplicação oficial usa. Abrange a altura, a velocidade, o ângulo, o padrão, o corte cruzado,
o espaçamento, o perímetro e as definições de obstáculos.

**Guardar definições globais enquanto algumas zonas estão personalizadas pergunta o que fazer** *(v1.51.7)*:
**Manter personalizadas** — cada zona mantém apenas os valores que personalizou; todas as outras definições de cada
zona seguem o novo global. **Substituir zonas** — as definições personalizadas das zonas são eliminadas no
robô para que todas as zonas usem o global, e uma caixa de resultado mostra o que o robô realmente manteve.

**O Toolkit e a aplicação oficial partilham um único conjunto de definições.** Ambos leem e escrevem a mesma
configuração global e as configurações por zona no robô, e a última gravação prevalece, zona a zona. Um global guardado
no Toolkit aparece na aplicação; um global alterado na aplicação é adotado pelo Toolkit da próxima
vez que o robô enviar o seu mapa.

Zonas com definições diferentes **cortam juntas numa só corrida** — cada zona leva as suas próprias definições
no robô, por isso a corrida não tem de ser dividida.

As definições por zona são ✅ **guardadas no robô**: espaçamento das passagens, padrão, ângulo do corte cruzado, ordem
de corte, voltas e sentido do perímetro, voltas às zonas proibidas, deteção de obstáculos, seguimento de bordadura, descarga
exterior, altura de corte, velocidade de corte e velocidade das lâminas — tudo é guardado na zona que selecionou. As zonas que
não personalizou seguem as suas definições globais e mudam com elas. A **Análise da configuração do mapa**
(Definições → Avançado) lista, para cada zona, o que ela guarda por si própria e com que definições vai cortar.

---

## As definições de corte ✅

Estas são definições reais do robô, por isso a aplicação oficial Lymow também as vê. Todas elas são usadas a partir
do seu próximo corte.

| Definição | Notas |
|---|---|
| **Altura de corte** | A altura da plataforma de corte. |
| **Velocidade de corte** | A que velocidade se desloca enquanto corta. |
| **Espaçamento das passagens** | **25 / 30 / 35 cm** — os valores que o robô aceita. |
| **Velocidade das lâminas** | **Eco · Normal · Potente · Turbo**, mostrada como quatro botões com a sua definição destacada *(v1.47.1)* — ver abaixo. |

A **travessia de corredores** fica no fundo do painel, com o seu próprio cabeçalho: **altura da plataforma no corredor**,
**deteção de obstáculos no corredor** (predefinição **Inteligente**) e **levantar as rodas omnidirecionais**. Estas configuram
os próprios corredores, por isso aplicam-se a toda a máquina — valem quer tenha ou não zonas
selecionadas. São guardadas pelo Toolkit e **reaplicadas no início de cada corte**, para que não possam
voltar discretamente às predefinições do robô.

### A velocidade das lâminas é um nível, não uma RPM

O robô aceita **quatro níveis de lâmina** — **Eco**, **Normal**, **Potente** e **Turbo**. Desde
a v1.47.1 são quatro botões ao longo do painel com aquele em que está definido destacado, para que possa
ver a sua velocidade das lâminas sem abrir nada.

O Toolkit mostra apenas os nomes, de propósito. As versões anteriores ofereciam um número de RPM (3000–6000),
que o robô limitava ao seu máximo — o que significava que a lâmina funcionava em **Turbo o tempo todo**,
independentemente do que definisse. Isso está corrigido; se definiu uma RPM numa versão antiga, é migrada para
o nível correspondente.

(A RPM **medida** a que a lâmina está realmente a girar é uma leitura separada e real — está no
diagnóstico dos **[Dados avançados](Advanced-Data-Tab-pt)**.)

### Velocidade das lâminas por zona ✅

Pode definir um nível de lâmina **por zona**, que fica guardado no robô com as restantes definições dessa
zona, pronto para o próximo corte dessa zona.

---

## As definições de mapa ✅ *(guardadas no mapa quando não há zonas selecionadas)*

Estas são escritas no próprio mapa, da mesma forma cuidadosa com que a aplicação oficial o faz:

> **O robô tem de estar inativo**, e **só o que alterou é escrito** (ler-fundir-escrever) — por isso
> guardar uma definição não pode repor acidentalmente as outras.

| Definição | Opções |
|---|---|
| **Ângulo de corte** | **Otimizado**, ou um ângulo fixo de 0–180° |
| **Ângulo do corte cruzado** | O ângulo de cruzamento usado pelo Xadrez |
| **Cor da pintura do corte cruzado** | A cor com que o mapa pinta a passagem cruzada (v1.47) |
| **Transparência do corte cruzado** | Quão translúcida é essa cor, para poder comparar as duas passagens (v1.47) |
| **Espaçamento das passagens** | **25 / 30 / 35 cm** (os valores que o robô aceita) |
| **Ordem de corte** | **Interior primeiro**, **Perímetro primeiro** ou **Apenas interior** |
| **Voltas de perímetro** | Quantas voltas de bordadura |
| **Sentido do perímetro** | **Sentido horário**, **Sentido anti-horário** ou **Aleatório** |
| **Voltas à borda das zonas proibidas** | Voltas em torno das zonas proibidas |
| **Desvio de obstáculos** | Ligado/desligado |
| **Deteção de obstáculos no perímetro** | Ligado/desligado |
| **Seguimento de bordadura** | **Preciso** ou **Desvio** |
| **Descarga exterior** | Ligado/desligado |

**Cada uma destas é confirmada no robô depois de escrita** — incluindo as definições postas no seu
valor «desligado» ou zero. Isso é importante: antes eram descartadas silenciosamente a caminho do
robô, por isso escolher «Perímetro primeiro» (ou desligar algo) parecia guardar mas nunca
se aplicava de facto. Se uma gravação não confirmar, o Toolkit avisa-o em vez de afirmar que teve êxito.

---

## 🎨 Padrão de corte ✅

| Padrão | O que faz |
|---|---|
| **Ziguezague** | O vaivém padrão. |
| **Xadrez** | Corte cruzado / em xadrez — duas passagens que se cruzam, no ângulo de cruzamento que escolher. |
| **Ziguezague adaptativo** | Ziguezague que se adapta à forma da zona. |

O padrão em xadrez é enviado com a combinação exata de definições de que o robô precisa para traçar
corretamente as duas passagens cruzadas — verificado numa máquina real. Se o Xadrez nunca lhe pareceu
funcionar antes, é por isto.

### Ver o que a passagem cruzada cobriu *(v1.47)*

Um corte cruzado corta a mesma zona **duas vezes, em duas direções**. Antes ambas eram pintadas do mesmo
verde, por isso não havia forma de saber se a segunda passagem tinha falhado uma faixa.

A passagem cruzada é agora pintada com **a sua própria cor** — laranja por predefinição — por cima da primeira.
Onde ainda não chegou, continua a aparecer como cortado por baixo, para que uma falha se destaque enquanto
ainda vale a pena fazer alguma coisa a esse respeito.

Tanto a cor como **quão translúcida é** ficam mesmo ao lado da caixa **Corte cruzado**, aqui e
no painel de várias passagens. É uma só definição: altere-a num dos sítios e o outro acompanha. Baixe
a transparência para ver a primeira passagem através da segunda e compará-las.

Ambas as cores permanecem no mapa depois do corte — num corte concluído, num cancelado e num regresso
à estação. Iniciar um novo corte limpa a pintura **apenas nas zonas que esse corte vai realmente cortar**;
tudo o resto fica como o deixou. O botão 🗑️ continua a limpar tudo para esse robô.

> **Corrigido na v1.47.1:** na v1.47.0 esta cor podia aparecer num corte que **não** era um corte cruzado —
> o mapa pintava a verde à medida que o robô cortava, e depois recoloria parte dele a laranja atrás da máquina. Estava
> a tratar uma fronteira de passagem normal (do interior para as voltas de perímetro, ou o avanço para a próxima
> zona) como o início de uma passagem cruzada. A cor de cruzamento é agora usada apenas onde a zona está
> mesmo definida para corte cruzado. Se tiver laranja por causa disto, limpa-se sozinho quando atualizar — a sua
> cobertura não é afetada.

---

## ⧉ Corte de várias passagens (recuperação) 🧰

Para relva alta ou crescida — corte as mesmas zonas várias vezes numa só corrida, baixando a relva
gradualmente em vez de a escalpelar. Detalhe completo na página do **[separador Visão geral](Overview-Tab-pt)**.

**Cada passagem leva as suas próprias três definições:**

| Por passagem | |
|---|---|
| **Altura de corte** | quão baixo vai essa passagem |
| **Velocidade de corte** | mais lento corta melhor em relva espessa e é mais suave para o motor das lâminas |
| **Velocidade das lâminas** | Eco / Normal / Potente / Turbo para essa passagem |
| **Espaçamento das passagens** | a que distância essa passagem traça as suas linhas (25/30/35 cm) — corra mais largo no início para limpar o grosso, mais apertado no acabamento |

Assim, uma corrida de duas passagens pode arrastar-se pela primeira passagem em Turbo e a 4", e depois terminar mais depressa e mais silenciosa
a 2". As suas definições normais são repostas automaticamente quando a corrida termina.

**Zonas maiores do que uma carga funcionam.** Se a bateria se esgotar a meio de uma passagem, o robô acopla,
recarrega e termina essa passagem sozinho (o seu comportamento de Recarga automática e retoma) — a corrida mantém-se
e a passagem seguinte só é enviada quando a passagem atual termina genuinamente. A Visão geral mostra
«Passagem 1 de 2 em espera — a recarregar» enquanto aguarda. Se a Recarga automática e retoma estiver desligada no robô,
a corrida aguarda na estação até que retome você mesmo a passagem inacabada.

### Corte cruzado numa passagem

Defina-o **no próprio painel de várias passagens**, sob Perímetro (bordadura) — marque **Adicionar uma passagem
cruzada (xadrez)** e escolha:

- **Apenas na última passagem** — a escolha habitual. As passagens normais baixam a relva; a passagem de acabamento é
  em corte cruzado à sua altura final.
- **Apenas na primeira passagem**
- **Todas as passagens**

O ângulo de cruzamento também é definido ali mesmo. Uma passagem de corte cruzado passa automaticamente para o ângulo de corte
**Otimizado**, porque o padrão em xadrez precisa dele neste robô — um ângulo fixo fá-lo
cortar uma passagem e acoplar. O seu padrão normal é reposto quando a corrida termina.

O **Ângulo de corte da passagem normal** permite que as passagens sem cruzamento usem um ângulo fixo mesmo enquanto está a
fazer corte cruzado, e **Cortar cada passagem com um ângulo diferente** abre as passagens em leque *a partir do* seu ângulo (não
de 0°). Essa caixa só fica indisponível quando não há nada a partir do qual rodar — um ângulo Otimizado sem
passagem de corte cruzado.

## 🔄 Ajustar o desvio do ângulo de corte — nunca traçar duas vezes as mesmas faixas 🧰

Ao lado de **Várias passagens**, no separador Mapa, está **Ajustar o desvio do ângulo de corte**. Ligue-o e o robô
**desloca ligeiramente o ângulo de corte após cada corte concluído**, para nunca cortar duas vezes seguidas na mesma
direção — o acabamento fica mais uniforme e há menos probabilidade de sulcos.

Funciona **por zona, exatamente como qualquer outra definição de corte**: **selecione zonas** no mapa para a definir
apenas nessas zonas, ou **não selecione nada** para definir a **predefinição para todas as outras zonas**. Uma zona que
tenha personalizado prevalece sempre sobre a predefinição.

- **Rodar cada corte em** — quantos graus rodar cada corte (**1–179°**). O ângulo dá a volta aos 180°.
- Uma zona definida como **Otimizado** roda a partir da direção que o robô escolheria, por isso até as zonas
  de ângulo automático variam.
- As zonas em **Xadrez** e **Ziguezague adaptativo** ficam intactas — esses padrões escolhem a sua própria
  direção.
- **Repor rotação** devolve cada zona afetada ao seu ângulo original; a rotação continua depois a partir daí.

É executado **em vez de** uma recuperação de várias passagens, não em conjunto. O **[agendador](Calendar-and-Scheduling-pt)**
tem a mesma ideia para os cortes recorrentes: **Rodar o ângulo de corte em cada corte** permite-lhe agora escolher a rotação
por corrida (1–179°) em vez de 30° fixos.

## Receitas práticas

**«A relva fugiu-me do controlo.»**
Várias passagens, 3 passagens, alturas a descer por degraus (por exemplo, alta → média → a sua altura normal), marque
*Cortar cada passagem com um ângulo diferente*, Perímetro = *Apenas na última passagem*.

**«Quero faixas que não desgastem um padrão no relvado.»**
Ligue **Ajustar o desvio do ângulo de corte** no separador Mapa e escolha quantos graus rodar cada corte; ou para os
cortes agendados, use no **[agendador](Calendar-and-Scheduling-pt)** a opção **Rodar o ângulo de corte em cada corte**
com a rotação que quiser.

**«Uma zona é rústica e outra é uma zona de exibição.»**
Selecione a zona rústica → defina uma altura de corte mais alta, lâmina Potente, espaçamento mais largo → Guardar. Não selecione
nada → defina as suas definições normais como predefinição global → Guardar (escolha **Manter personalizadas** quando
for perguntado). Ambas as zonas cortam numa só corrida, cada uma com as suas próprias definições.

**«Escalpela junto à bordadura.»**
Experimente **Seguimento de bordadura: Desvio** e menos voltas de perímetro, e verifique a altura de corte nessa zona
especificamente.

**«O aspeto em xadrez não aparece.»**
Padrão = **Xadrez**, e defina um **ângulo do corte cruzado** claramente diferente do ângulo de corte
principal (45–90° de diferença lê-se melhor).


## Aparece nas pré-visualizações um padrão que nunca selecionou?

O robô mantém as suas definições até que algo as reescreva — por isso um corte cruzado que configurou há muito
tempo (no Toolkit ou na aplicação oficial) pode continuar GUARDADO no robô, mesmo que nada
no Toolkit o selecione. Desde a v1.51.1, as pré-visualizações e a caixa de padrão mostram esse estado
guardado honestamente. Para o limpar: desselecione todas as zonas, abra os Parâmetros de corte, escolha **Ziguezague**,
**Guardar** — o robô é reescrito e todas as pré-visualizações ficam limpas, definitivamente.
