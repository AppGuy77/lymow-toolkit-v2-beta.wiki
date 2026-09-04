🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · **🇵🇹 Português**

# Lymow Toolkit v2 Beta

**Esta wiki e os seus downloads são para a BETA v2 do Lymow Toolkit.** O Toolkit estável (v1.54.x) tem as suas
próprias páginas: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Para quem é a beta

A v2 é o **Fleet Mode** (modo frota): operar dois ou mais robôs como um só. Também funciona com um único robô, mas por agora é
recomendada a quem tem **dois ou mais robôs** — são eles que recebem as novas funções e são eles que nos podem dizer
se aguenta. Quem tem um só robô não perde nada ao ficar no Toolkit estável até a v2 se tornar o Toolkit estável.

## O que significa "beta"

- A linha v2 está completa e testada na frota do próprio autor. Agora precisa de frotas reais, redes reais e erros
  reais.
- As versões beta são publicadas **neste** repositório e atualizam-se a partir do Toolkit como qualquer versão — mas apenas
  para betas mais recentes. O Toolkit estável nunca vê uma beta, e uma beta nunca vê o canal estável.
- Quando houver pessoas suficientes satisfeitas, a v2 torna-se o Toolkit estável e este canal beta fecha. A última beta
  dirá para onde ir.

## O que muda na sua máquina

- A beta **instala-se por cima** do seu Toolkit atual — mesmo programa, mesmo serviço em segundo plano, mesma pasta de dados.
  O seu início de sessão, mapas, definições, agendamentos, histórico e mapas de calor são mantidos.
- **Voltar atrás:** instale de novo o Toolkit estável a partir de
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Os seus dados são mantidos em ambos os sentidos.
- **Home Assistant:** a beta é um **repositório de add-ons separado**
  (https://github.com/AppGuy77/lymow-toolkit-v2-beta). O Home Assistant trata-o como um segundo add-on com os seus próprios
  dados, por isso inicia sessão de novo dentro dele, e deve **parar o add-on v1** enquanto a beta corre — ambos usam a
  rede do anfitrião na porta 8787. Veja [Instalação — Home Assistant](Install-Home-Assistant-pt).
- **Docker:** a imagem beta é `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Os ficheiros compose no pacote beta
  já apontam para ela.
- **Não existe pasta do Google Drive** para betas; os downloads estão apenas na página de versões.

## Números de versão

As betas são `2.0.0-beta`, depois `2.1.0-beta` para novas funções e `2.0.1-beta` (e assim por diante) para correções — sempre com
o sufixo `-beta`. O aviso de atualização do Toolkit ordena-as corretamente.

## Como comunicar um problema

1. Abra **Dados avançados → Registo de eventos** e copie as linhas à volta da hora em que aconteceu — cada comando que o Toolkit
   enviou, cada falha que o robô comunicou e cada escrita confirmada ou rejeitada está lá pelo nome.
2. Anote o robô (nome), o que fez (que página, que botão) e o que esperava.
3. Abra um issue: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — ou publique no
   [grupo do Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/).

Problemas de segurança: veja [Comunicar erros e segurança](Reporting-Bugs-and-Security-pt).

## Limites conhecidos desta beta

- A grelha de câmaras do mapa corre um relay por câmara no seu computador; uma frota muito grande numa máquina pequena (um Pi) pode
  ter dificuldade com muitas câmaras WiFi ao mesmo tempo.
- Os robôs de outra localização só são mostrados quando essa localização (ou "Todas as localizações") está selecionada no cabeçalho.
- Um agendamento criado em Fleet Mode é guardado por robô; eliminar a cópia do próprio robô remove esse robô dele.
