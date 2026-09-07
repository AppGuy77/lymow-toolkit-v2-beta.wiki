🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · **🇵🇹 Português**

# Perguntas frequentes

## O essencial

**O que é isto?**
Um painel complementar gratuito para o Lymow One. Corre no seu próprio computador; inicia sessão
com a sua conta Lymow e controla o seu robô real — e acrescenta um agendador, um calendário com o
histórico de cortes, um mapa de frescura, mapas de calor de RTK e da ligação rádio, e proteções de segurança automáticas.

**É feito pela Lymow?**
Não. É um projeto comunitário independente — **sem qualquer afiliação, aprovação ou suporte da
Lymow**. Não contacte o suporte da Lymow sobre ele.

**Custa alguma coisa?**
Não. É gratuito e de código aberto (GNU AGPL v3).

**Substitui a aplicação oficial?**
Não — complementa-a. O mapeamento (desenhar, dividir e juntar zonas) continua a ser feito na
aplicação oficial. Tudo o resto é, em geral, mais agradável aqui.

**Anula a garantia?**
Comunica com o seu robô da mesma forma que a aplicação oficial, usando a sua própria conta. Mas é você
o responsável por cumprir os termos da garantia e a legislação local. Consulte
**[Segurança e isenção de responsabilidade](Safety-and-Disclaimer-pt)**.

---

### Posso usar o Toolkit no meu idioma?

Sim. Definições → **Idioma** oferece 17 idiomas, e o ecrã de início de sessão tem o mesmo seletor.
A escolha é guardada no servidor, por isso todos os dispositivos que abrem o Toolkit seguem-na. As páginas da wiki
que existem no seu idioma são ligadas a partir do botão 📚 no seu idioma; as páginas ainda não traduzidas
abrem em inglês. Consulte [Definições](Settings-Tab#-language-).

## Pô-lo a funcionar

**O meu computador tem de ficar ligado?**
**Sim, para tudo o que é automático.** Os agendamentos, as proteções de segurança, os mapas de calor e a captura
do histórico correm todos a partir do seu computador. O **separador do navegador não precisa de estar aberto** — mas o
programa precisa de estar em execução.

**Qual é a melhor máquina para o executar?**
Algo sempre ligado e silencioso: um Raspberry Pi, um NAS ou o Home Assistant. Um PC de secretária serve
perfeitamente, desde que não o ponha em suspensão.

**Tem de estar na mesma rede que o robô?**
**Não** — tudo passa pela nuvem. A **única** exceção é o caminho gratuito da câmara por Wi-Fi.
Instale-o noutro sítio e a câmara usa sempre **dados 4G/rede móvel**. Consulte
**[Separador Comando](Remote-Tab-pt)**.

**Posso executá-lo em dois computadores ao mesmo tempo?**
Na prática, não — a nuvem Lymow permite **uma ligação por conta**, por isso duas instâncias (ou uma
instância mais a aplicação oficial) vão passar a vida a expulsar-se uma à outra. Escolha uma.

**Funciona com vários robôs?**
Sim. Escolha o robô no cabeçalho. O mapa de cada robô é mantido estritamente isolado, para que um comando
nunca possa atingir o robô errado.

**Que regiões são suportadas?**
EUA, Europa, Sydney e Hong Kong — escolha aquela a que a sua conta Lymow pertence.

---

## Segurança e controlo

**Pode cortar enquanto estou fora?**
Sim — é para isso que serve o agendamento. Mas leia, por favor,
**[Segurança e isenção de responsabilidade](Safety-and-Disclaimer-pt)**: um robô com lâminas a funcionar sem supervisão é
uma decisão sua e uma responsabilidade sua.

**O que acontece se a minha internet falhar a meio de um corte?**
O robô continua a cortar — é autónomo. O que para é a *supervisão* do Toolkit: as proteções
não o conseguem pausar e você não o consegue ver. Quando a ligação volta, o Toolkit volta a ligar-se e
recupera o histórico.

**As lâminas giram se a câmara falhar durante o controlo remoto?**
Não. A rotação manual das lâminas no separador Comando só é permitida **enquanto estiver a chegar uma imagem da câmara em
direto**, e é o próprio Toolkit que o impõe. Perde o vídeo e as lâminas param. O corte
autónomo normal não é afetado.

**Consegue parar o robô se o GPS ficar mau?**
Sim — é a **proteção de precisão RTK**, com uma **proteção da ligação** separada para quando a ligação
rádio à estação base falha. Consulte
**[Proteções de segurança](Safety-Guards-and-Auto-Recovery-pt)**.

---

## Funcionalidades

**Porque é que a velocidade das lâminas aparece como Eco/Normal/Potente/Turbo em vez de rpm?**
Porque é isso que o robô aceita de facto — quatro níveis. As versões anteriores ofereciam um número de
rpm que o robô limitava ao máximo, o que significava que a lâmina andava **sempre em Turbo**.
Mostrar os nomes é honesto. As rpm *medidas* estão no diagnóstico de
**[Dados avançados](Advanced-Data-Tab-pt)**.

**Porque não posso mudar a velocidade de corte durante um corte?**
Não existe comando na nuvem para isso — na aplicação oficial, esse controlo é só por Bluetooth. A velocidade de
corte aplica-se no **início** de um corte. O Toolkit não mostra um controlo deslizante que não faria
nada.

**Porque diz «precisão» e não «exatidão»?**
Porque são coisas diferentes, e o número que o robô comunica é o primeiro. **Precisão**
é quão bem o robô acredita conhecer a sua posição — o valor de ±0,02 m. **Exatidão** é quão
perto essa posição está de onde a máquina realmente se encontra. É possível ser extremamente preciso e
estar completamente errado: uma posição confiante que está um metro ao lado é precisa e inexata. O Toolkit só
vê a estimativa de precisão do próprio robô, por isso é assim que lhe chama.

**Posso configurar as proteções de forma diferente em diferentes partes do meu terreno?**
Sim — ambas, por zona e por corredor. Os limites de precisão podem ser mais folgados em espaço aberto e
mais apertados junto a uma estrada; à proteção da ligação pode dizer-se que ignore ligações fracas, ou que não pause de todo, num
ponto morto de LoRa confirmado onde o robô se orienta bem pela câmara. Onde as zonas se sobrepõem, ganha a
definição mais restritiva. Consulte **[Mapas de calor de RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**.

**A minha estação está dentro de uma garagem e o robô não sai. O que configuro?**
Aumente **Ignorar perto da estação** — disponível para a proteção de precisão e para a proteção de ligação, até
15 m. Dentro desse raio as proteções ficam caladas, e está correto: o acoplamento e a saída próprios da Lymow usam a
câmara, não o fix por satélite.

**Abri uma janela de definições só para ver e agora as minhas definições mudaram.**
Use **Cancelar** em vez de Concluído — todas as janelas de definições têm um, e repõe tudo exatamente
como estava, incluindo as cores do mapa e os interruptores das camadas. (Estas janelas aplicam as alterações em direto, para que
a pré-visualização do mapa se atualize enquanto arrasta, e é por isso que o Cancelar existe.)

**Porque é que uma zona continua vermelha na Frescura apesar de a ter cortado?**
A Frescura só credita zonas que um corte **concluído** reportou de facto ter cortado. Nunca
adivinha. Um corte interrompido não conta.

**Porque é que a fotografia de satélite está desviada das minhas zonas?**
As imagens de satélite costumam estar desviadas cerca de um metro. Use **🔓 Bloquear / alinhar imagens** para arrastar a
*fotografia* para o sítio — **as suas zonas nunca se movem**. O alinhamento é uma única definição por local, partilhada
por todos os robôs que lá estão, todos os navegadores e os minimapas da câmara.

**Posso cortar zonas de dois mapas diferentes numa só execução?**
Sim — **Usar vários mapas**. Ambos os mapas têm de partilhar a mesma estação e a mesma base RTK. A aplicação oficial
não consegue fazer isto de todo.

**Posso mudar o nome de uma zona sem Bluetooth?**
Sim, pela nuvem, e o Toolkit volta a ler o mapa para confirmar que foi aplicado. O novo nome
aparece também na aplicação oficial.

**Suporta corte só do perímetro ou só do interior?**
A Ordem de corte oferece **Interior primeiro**, **Perímetro primeiro** e **Apenas interior**. Consulte
**[Definições de corte](Cutting-Settings-Explained-pt)**.

**Posso exportar os meus dados?**
Sim — os registos RTK exportam para CSV/TXT, o Registo de eventos tem um **📋 Copiar**, e as cópias de segurança do mapa podem ser
descarregadas como `.zip` a partir de um navegador de computador.

---

### Porque é que a minha câmara por Wi-Fi muda sempre para 4G?

Quase sempre são as **definições de multicast do seu router**. A imagem por Wi-Fi vai diretamente do seu
telemóvel/PC para o robô, e os dois encontram-se através de multicast — por isso, se o router o bloquear,
nunca se encontram e a câmara recorre ao 4G (que passa pela nuvem).

Ative **ambas** estas opções: **multicast routing** (normalmente em LAN → IPTV) e **IGMP Snooping**
(normalmente em Wireless → Professional). Desativar o IGMP Snooping estraga a câmara por Wi-Fi.

Percebe que esta é a causa quando a **câmara por Wi-Fi da aplicação oficial Lymow também falha** — ela
precisa do mesmo. Detalhes e um exemplo comprovado: **[Resolução de problemas](Troubleshooting-pt)**.

A partir da v2.1.8, o Toolkit tenta primeiro a sua própria retransmissão («WiFi via Toolkit»: o Toolkit vai buscar a
câmara pela sua rede doméstica e passa-a para si), por isso um router que bloqueie multicast quase sempre consegue
mesmo assim uma imagem por WiFi — o 4G é apenas o último recurso.

## Privacidade e segurança

**Para onde vão as minhas credenciais?**
Para a nuvem Lymow, tal como na aplicação oficial. São guardadas na **sua** máquina. Mais ninguém
as recebe.

**Os meus dados são enviados para algum lado?**
Sem análises de terceiros, sem telemetria para o projeto. O seu mapa, o histórico e as definições ficam na
pasta de dados do Toolkit no seu computador.

**A ligação remota é segura?**
Expõe o seu painel à internet, protegido pela palavra-passe do painel. Use uma forte e
única, ou limite-se ao acesso por LAN/VPN. Está desativada a menos que a ative. Consulte
**[Acesso remoto](Remote-Access-and-Phone-pt)**.

**Porque é que o Windows Defender assinala o .exe?**
Falso positivo de instalador não assinado. Use o **`.msi`**. Detalhes em
**[Instalar no Windows](Install-Windows-pt)**.

---

## Atualizações e suporte

**Como atualizo?**
Volte a descarregar a partir da [versão mais recente](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)
e instale por cima. Os seus dados são mantidos. Consulte **[Atualizar](Updating-pt)**.

**Como sei o que mudou?**
**[Histórico de versões](Release-History)** — escrito em linguagem simples.

**Onde obtenho ajuda?**
O [grupo do Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) para perguntas,
[issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) para erros, e
um [aviso privado](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)
para problemas de segurança. Consulte **[Reportar erros](Reporting-Bugs-and-Security-pt)**.

**Posso contribuir ou pedir uma funcionalidade?**
Sim — abra um
[pedido de funcionalidade](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
O feedback real sobre a **recuperação de erros** é especialmente valioso: qual o código de erro e o que
aconteceu.
