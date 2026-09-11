🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · **🇵🇹 Português**

# 🗓️ Calendário e agendamento

O separador que a aplicação oficial não tem: um calendário real do histórico de cortes, um mapa de frescura que lhe diz
o que está por fazer, e um agendador com regras que o próprio robô não consegue cumprir.

> ### 🖥️ Os agendamentos disparam a partir do *seu computador*
> Estas regras avançadas — sequência no mesmo dia, dias pares/ímpares, definições por tarefa, multimapa,
> rotação do ângulo — não existem no robô, por isso o toolkit dispara cada corte à hora certa
> a partir da máquina onde está instalado. **A página web não precisa de estar aberta**, mas o
> programa tem de estar em execução. Se o toolkit estiver desligado (ou o computador a dormir) à
> hora agendada, esse corte não arranca. No Windows e no Linux os instaladores configuram-no como um
> serviço em segundo plano sempre ativo; o Docker e o Home Assistant tratam disso ao manter o contentor a correr.

## Calendário do histórico de cortes 🧰

Um calendário **Dia / Semana / Mês** dos seus **cortes concluídos**, obtido a partir do histórico real de cortes
da sua conta Lymow — os mesmos dados que a aplicação oficial usa.

Cada dia mostra que zonas foram cortadas. Toque num para ver:

- **% de conclusão**, **área**, **tempo de execução** e **bateria gasta**
- uma **miniatura do percurso exato que o robô fez**, com o **ângulo de corte** real de cada zona
  desenhado por cima

**Tudo é registado por zona.** Cada zona de um corte recebe a sua própria cor de frescura verde/laranja/vermelho
— dias desde que *essa* zona foi cortada pela última vez, à data de hoje — e a cor geral do item segue
a sua **zona mais atrasada**. Assim, uma zona cortada de novo ontem pode aparecer a verde dentro do corte da semana passada.

Os cortes são marcados como **Concluído** ou **Interrompido**, e **só os cortes verdadeiramente concluídos contam**
para a frescura e o histórico.

## 🌱 Camada de frescura

No mapa, o interruptor **Frescura** colore cada zona conforme **há quanto tempo foi cortada por completo pela
última vez**:

- 🟢 **verde** — cortada recentemente
- 🟠 **laranja** — a ficar por cortar
- 🔴 **vermelho** — atrasada, ou nunca cortada

Os limites em dias são definidos por si. É a forma mais rápida de ver o que precisa de ser cortado a seguir. Passe o rato sobre uma zona
para ver a data 🗓 **«Último corte»**.

Ative **Avançado** para incluir **todos os robôs da sua conta**, de modo que uma zona partilhada conte
qualquer que seja o robô que a cortou por último.

> **Nunca adivinha.** A frescura só credita zonas que um corte **concluído** comunicou
> de facto ter cortado. Um corte que não comunicou nenhuma lista de zonas não colore *nada* — o toolkit não
> assume que «provavelmente fez tudo». É por isso que uma zona pode ficar a vermelho até um corte a
> cobrir de facto.

A sua escolha de ligado/desligado é memorizada e verificada de novo sempre que liga ou muda de robô.

> ### ⏳ Porque é que o primeiro carregamento demora um momento
> O Calendário e a Frescura não são simulados — leem o seu **histórico real de cortes da nuvem
> Lymow**, página a página, mais o detalhe de cada corte. O toolkit faz isso o mais depressa
> que consegue (uma ligação reutilizada, cache, carregamento em paralelo) e **prepara ambos no momento em que
> liga**, por isso normalmente já estão prontos antes de os abrir. Um corte acabado de terminar aparece de
> imediato. Mas numa primeira abertura, ou com uma ligação à Internet lenta, conte com um breve indicador de espera. Deixar o
> toolkit em execução mantém tudo pronto.

## 📅 O agendador

Comece por **Agendar um corte**, no separador Visão geral ou no Calendário.

### Regras de repetição

- **Uma vez**, **semanalmente** ou **dias pares/ímpares**.
- **Vários cortes no mesmo dia**, que correm **um a seguir ao outro** — o seguinte arranca quando
  o anterior termina. (A duração de um corte não é conhecida de antemão, por isso encadear é a
  única forma de fazer isto corretamente.)

### Definições por tarefa

Cada tarefa agendada pode levar a sua própria altura de corte, velocidade de corte, velocidade das lâminas, padrão, espaçamento,
voltas de perímetro e direção, definições de obstáculos e corredores, ângulo de corte e definições
de xadrez — ou pode simplesmente usar as suas definições guardadas. Consulte
**[Definições de corte explicadas](Cutting-Settings-Explained-pt)**.

> ⚠️ **Verifique a velocidade das lâminas nos agendamentos criados antes da v1.45.2.** A lista de velocidades das lâminas aqui usava uma
> numeração antiga, por isso escolher **Potente** agendava na verdade **Eco**, e **Turbo** agendava
> **Normal**. Isso está corrigido — mas um agendamento guardado com a lista antiga não se distingue de um
> correto, por isso aparece como Eco ou Normal até abrir a tarefa e escolher a velocidade de novo.

### Pormenores úteis

- **Rodar o ângulo de corte em cada corte** num valor à sua escolha (1–179°, antes eram 30° fixos), para que não faça
  exatamente as mesmas faixas de todas as vezes — melhor para o relvado e um desgaste menos visível.
- **Agendar em vários mapas** numa única tarefa.
- **Ignorar** uma única ocorrência, ou **Eliminar** uma série inteira.
- Um corte agendado em curso pode ser **parado em segurança** — regressa primeiro à estação quando essa é a
  coisa certa a fazer.

### Também conhece os agendamentos da aplicação oficial

O toolkit **lê os agendamentos que criou na aplicação oficial Lymow**, mostra-os no
calendário, **avisa-o quando um deles se sobrepõe a um corte do toolkit**, e pode **eliminar** um agendamento
da aplicação oficial por si. Isso evita o problema clássico de dois agendadores a disputar o mesmo
robô.

## 🔁 Cortar novamente

Em qualquer corte do calendário, **Cortar novamente** ou repete essas mesmas zonas **agora mesmo**, ou
abre o agendador **já preenchido** com as zonas e definições desse corte.

## Resolução de problemas com agendamentos

**Um corte agendado não correu.** Por ordem de probabilidade:

1. **O toolkit não estava em execução** nessa altura — computador desligado, a dormir, serviço parado ou
   contentor em baixo. É de longe a causa mais comum.
2. **Fuso horário.** Os agendamentos disparam à sua hora **local**, definida em **Definições → Fuso horário** — uma
   secção própria desde a v1.45.0, e que vale a pena verificar primeiro. Esse fuso também decide **em que dia** cada
   corte é arquivado neste calendário; antes da v1.45.0 usava o fuso do navegador, por isso um
   corte ao fim da noite podia aparecer no dia errado.
3. **O robô não conseguiu arrancar** — na estação com um erro, bateria fraca, ou «cortar à chuva» desativado
   durante a chuva. Consulte o **Registo de eventos** em **[Dados avançados](Advanced-Data-Tab-pt)**.
4. **Uma tarefa anterior do mesmo dia ainda não tinha terminado** — as tarefas encadeadas esperam pela anterior.
5. **Disputa pela ligação** — se a aplicação oficial ou uma segunda instalação do toolkit estava a ocupar
   a única ligação permitida da sua conta. Consulte **[Resolução de problemas](Troubleshooting-pt)**.

O **Registo de eventos** regista o que aconteceu, em linguagem simples, e é o sítio certo para olhar
primeiro.
