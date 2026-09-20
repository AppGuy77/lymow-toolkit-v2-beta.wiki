🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · **🇵🇹 Português**

# Mapas, zonas e cópias de segurança

O seu mapa — zonas, corredores, zonas proibidas, a estação e a base RTK — vive no robô e na sua
conta Lymow. O Toolkit lê-o em tempo real, desenha-o com precisão e dá-lhe ferramentas de cópia de
segurança e restauro que a aplicação oficial não tem.

> **O Toolkit não cria nem edita a geometria do mapa.** Desenhar zonas, dividi-las e juni-las,
> e definir zonas proibidas continua a fazer-se na aplicação oficial Lymow (isso é um trabalho de
> mapeamento por Bluetooth). O que o Toolkit acrescenta é tudo o que está *à volta* do mapa: dar nomes, fazer cópias de segurança,
> restaurar, copiar entre robôs e cortar através de vários mapas.

## Selecionar e cortar zonas ✅

Toque nas zonas do mapa para as selecionar e depois use o botão flutuante **Cortar**.

**Não há limites artificiais.** O Toolkit permite-lhe selecionar e cortar **qualquer** zona — incluindo
zonas espalhadas por mais do que um mapa e zonas que acabou de juntar na aplicação oficial e que ainda não têm
nome. As zonas nunca ficam esbatidas como «inacessíveis». Uma zona é cortável sempre que o **robô**
a tem ativada, a mesma regra que a aplicação oficial usa. Se o robô realmente não conseguir chegar
a algum sítio, é *ele* que reporta «Zone not reachable» — essa decisão pertence ao firmware da
Lymow, não ao Toolkit.

**A sua seleção sobrevive ao fecho da aplicação.** A partir da v1.46.2, se escolher zonas, iniciar o corte e depois
fechar o Toolkit, ao reabri-lo as zonas selecionadas voltam **com os seus números de ordem de corte**, durante
todo o tempo em que o corte estiver a decorrer. Só são restauradas as zonas que existem no mapa atualmente carregado, e um
corte que iniciou a partir da aplicação oficial é restaurado a partir da própria lista de zonas do robô. Assim que o corte termina,
nada é restaurado — uma tarefa concluída nunca volta a pintar a sua seleção.

## Mudar o nome de uma zona ✅ — sem Bluetooth

Selecione **uma** zona e prima **Mudar o nome…**. O nome é enviado ao robô pela nuvem — o
mesmo canal que a aplicação oficial usa — e o Toolkit depois **relê o mapa** e confirma
que o novo nome foi mesmo aplicado antes de lhe dizer que resultou.

Isto é especialmente útil para uma zona acabada de juntar que ainda não tem nome, para que a possa escolher
facilmente mais tarde. A mudança de nome aparece também na aplicação oficial.

## 🧩 Usar vários mapas — cortar através de mais do que um mapa 🧰

O robô guarda **um mapa ativo de cada vez**, e é por isso que a aplicação oficial não consegue cortar através de
vários mapas de todo. O Toolkit contorna isso:

1. Ative **Usar vários mapas** e sobreponha as zonas de outro mapa guardado ao mapa atual.
2. Toque nas zonas de **ambos** os mapas, pela ordem em que as quer cortar.
3. Inicie o corte — decorre como **uma só tarefa**.

Nos bastidores, o Toolkit agrupa as zonas por mapa e sequencia-as: acopla (um ponto seguro
comum a todos os mapas), muda o mapa ativo, corta esse grupo e passa ao seguinte.

> **Requisito:** ambos os mapas têm de usar a **mesma estação**. Podem usar **bases RTK diferentes**
> *(v2.6-beta)*: cada mapa guardado regista a base com que foi criado e, quando a execução muda para um mapa
> feito com outra base, o Toolkit vincula o robô a essa base, espera que o robô o confirme
> e depois espera pela ligação RTK antes de cortar. Se o robô recusar a vinculação, a execução para e
> diz porquê. Uma propriedade grande com várias bases pode ser cortada numa só execução.

Como isto é orquestrado pelo Toolkit, o Toolkit tem de continuar a correr durante toda a execução. Há
um controlo de **abortar** caso precise de a parar a meio.

## 💾 Cópias de segurança do mapa ✅

Em **[Definições](Settings-Tab-pt)** → Mapas:

| Ação | O que faz |
|---|---|
| **Fazer cópia de segurança do mapa atual** | Guarda uma cópia do mapa atual do robô |
| **Dar nome a uma cópia de segurança** | Dê-lhe algo com significado — «Primavera, antes de juntar» |
| **Restaurar** | Repõe um mapa guardado no robô — e vincula a base RTK com que foi criado, se for diferente da que está vinculada agora |
| **Copiar entre robôs** | Move um mapa para um segundo robô que partilhe a mesma base RTK |

Ao restaurar, também pode escolher que **corredor** uma cópia de segurança usa.

### Quando fazer cópia de segurança

- **Antes de remapear ou juntar zonas** na aplicação oficial. Os erros de mapeamento são penosos de
  desfazer, e uma cópia de segurança demora segundos.
- **Antes de uma atualização de firmware.**
- **Antes de desinstalar o Toolkit**, se quiser guardar cópias (consulte
  **[Desinstalar](Uninstalling-pt)**).
- De vez em quando, só por precaução. O seu mapa representa horas reais a percorrer o limite.

### Restaurar

Restaurar substitui o mapa atual do robô. O robô deve estar **inativo e acoplado** quando o
fizer. Depois de um restauro, deixe o Toolkit reler o mapa — verá as zonas a serem redesenhadas — antes de
iniciar um corte.

Cada cópia de segurança da lista mostra a **base RTK** com que foi criada e se essa é a base a que o
robô está vinculado agora *(v2.6-beta)*. Restaurar um mapa feito com outra base vincula essa base
automaticamente, com o mesmo comando que a aplicação Lymow envia quando emparelha uma base; o Toolkit espera
que o robô a confirme e diz-lhe o resultado. Se o robô recusar, fica na sua base
atual.

> ⚠️ **Copiar um mapa para outro robô só funciona se ambos os robôs usarem a mesma base RTK**, uma vez que
> as coordenadas do mapa são relativas à posição real dessa base. Copie um mapa para um robô
> numa base diferente e as zonas ficarão no sítio errado no terreno.

## Onde vivem os dados do seu mapa, e porque são sensíveis

O seu mapa é o **limite GPS da sua propriedade**. O Toolkit guarda-o no seu próprio computador:

| Plataforma | Localização |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | dentro da pasta de instalação |
| Docker | a pasta `./data` junto ao `docker-compose.yml` |
| Home Assistant | a pasta de dados persistentes do add-on |

> 🔒 **Nunca cole dados de mapa ou de GPS em bruto num tópico público, publicação de fórum ou comentário do Facebook.**
> É a localização da sua casa. Consulte
> **[Reportar erros e problemas de segurança](Reporting-Bugs-and-Security-pt)**.

## Alinhar a fotografia de satélite 🧰

As imagens de satélite costumam estar desviadas alguns metros, o que faz as suas zonas parecerem erradas mesmo
quando estão perfeitas. No mapa, clique em **🔓 Bloquear / alinhar imagens**, arraste a **fotografia** até
que coincida com as suas zonas reais e volte a bloqueá-la.

**As suas zonas nunca se movem — só a imagem de fundo se move.** O alinhamento é memorizado por
robô.


### 🗺️ Nomes de estradas no mapa de satélite *(v1.46)*

Com **Satélite** e **Mapa de ruas** ambos ativados, obtém uma vista híbrida: estradas e nomes de lugares
desenhados sobre a fotografia aérea, para que veja o relvado e ainda distinga qual é cada estrada. Com o
satélite desativado, o Mapa de ruas é o fundo, como antes. Com ambos desativados, obtém um fundo simples que
funciona totalmente sem ligação.

As etiquetas nunca são movidas pelo **🔓 alinhamento de imagens** — isso desloca a *fotografia* para coincidir com as suas
zonas, e as etiquetas já estão no sítio certo.


## Segurança com vários robôs 🔒

O mapa de cada robô é mantido estritamente isolado. **Nenhuma alteração de mapa, e nenhum corte, pode ser enviado até que o
próprio mapa em direto desse robô tenha chegado** — para que um comando nunca possa atuar sobre o mapa de outro robô, o que poderia
fazer um robô perder a sua posição.

A partir da v1.46.2, a área do mapa já não fica em branco enquanto isso acontece. O seu **último mapa guardado para este
robô** é desenhado de imediato, com a etiqueta *«A mostrar o seu último mapa guardado — a aguardar o mapa atual do
robô antes de qualquer alteração…»*, e é substituído no momento em que o mapa em direto chega. Todas as ações de mapa
ficam bloqueadas até então, exatamente como antes — pode olhar, mas não pode alterar nada nem
iniciar um corte contra um mapa que o robô não confirmou.

Se esse fluxo for interrompido, o Toolkit agora **pede de novo por si próprio** em vez de ficar em
«A carregar o mapa atual deste robô…» indefinidamente. Esse estado costumava ser mais comum logo a seguir a
uma atualização, e obrigava a abrir a aplicação oficial para o desbloquear.
