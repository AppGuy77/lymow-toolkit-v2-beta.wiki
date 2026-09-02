🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · **🇵🇹 Português**

# Wiki do Lymow Toolkit v2 Beta

Um painel complementar gratuito para o robô corta-relva **Lymow One**. Executa-o no seu próprio
computador, inicia sessão com **a sua própria conta Lymow** e ele controla o seu robô real — e ainda
faz uma série de coisas que a aplicação oficial não consegue: um agendador a sério, um calendário do
histórico de cortes, um mapa de frescura por zona, mapas de calor de RTK e da ligação de rádio, e
proteções de segurança que pausam e recuperam o robô por conta própria.

> **Projeto comunitário independente — não é afiliado, aprovado nem suportado pela Lymow.**
> «Lymow» e «Lymow One» são usados apenas para descrever aquilo com que funciona.

> **🧪 Esta é a BETA v2 — Fleet Mode.** Por agora recomendada a quem tem **dois ou mais robôs**. Leia
> primeiro **[Beta](Beta-pt)**: o que muda na sua máquina, como voltar atrás, como comunicar um problema. O Toolkit
> estável está em https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Transferir a beta mais recente](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Antes de começar

Este software controla uma **máquina real com lâminas em rotação** e é fornecido **sem qualquer
garantia**. Leia **[Segurança e isenção de responsabilidade](Safety-and-Disclaimer-pt)** — é curto.

---

## Ponha-o a funcionar em 5 minutos

1. **Instale-o** — escolha a sua plataforma abaixo.
2. **Abra o painel** num navegador, normalmente em `http://localhost:8787` (ou
   `http://<IP-desse-computador>:8787` a partir do seu telemóvel).
3. **Defina uma palavra-passe do painel** e depois **inicie sessão com a sua conta Lymow** — o mesmo e-mail e
   palavra-passe (ou conta Google) que usa na aplicação oficial Lymow.
4. **Deixe-o a correr.** O agendamento, as proteções de segurança e a captura do histórico correm todos *a partir do seu
   computador*. O separador do navegador **não** precisa de ficar aberto — mas o programa tem de estar
   em execução. Todos os instaladores podem configurá-lo como um serviço em segundo plano sempre ativo.

Passo a passo completo: **[Primeira execução e início de sessão](First-Run-and-Sign-In-pt)**

---

## Guias de instalação

| Plataforma | Guia | O que transfere |
|---|---|---|
| 🪟 **Windows 10/11** | **[Instalar no Windows](Install-Windows-pt)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel ou Apple Silicon) | **[Instalar no macOS](Install-macOS-pt)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Instalar no Linux](Install-Linux-pt)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (qualquer SO, NAS, Pi) | **[Instalar com Docker](Install-Docker-pt)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Instalar a aplicação HA (Add-on)](Install-Home-Assistant-pt)** | Repositório da loja de aplicações |

Também: **[Atualizar](Updating-pt)** · **[Desinstalar](Uninstalling-pt)**

---

## Fleet Mode (v2)

Operar dois ou mais robôs como um só: **[Fleet Mode](Fleet-Mode-pt)** — localizações, o mapa da frota, os controlos de frota,
os separadores por robô, o Calendário de frota, a grelha de câmaras e as definições difundidas.

## Como usar — os cinco separadores

O painel tem cinco separadores. Cada um tem a sua própria página aqui:

| Separador | O que contém |
|---|---|
| 📊 **[Visão geral](Overview-Tab-pt)** | Estado em direto, o mapa, as camadas e os controlos Cortar / Pausa / Estação |
| 📷 **[Comando](Remote-Tab-pt)** | Câmara em direto, conduza-o você mesmo, rotação das lâminas, LED, 4G ligado/desligado |
| 🗓️ **[Calendário e agendamento](Calendar-and-Scheduling-pt)** | Calendário do histórico de cortes, frescura e o agendador |
| 📜 **[Dados avançados](Advanced-Data-Tab-pt)** | Registo de eventos, diagnóstico, registos RTK, exportações |
| ⚙️ **[Definições](Settings-Tab-pt)** | Proteções de segurança, cópias de segurança do mapa, conta, luzes noturnas, **fuso horário**, unidades, acesso remoto |

## Para aprofundar

- **[Definições de corte explicadas](Cutting-Settings-Explained-pt)** — altura, velocidade, padrão, ordem de
  corte, espaçamento e a única regra que decide se uma definição é por zona ou global.
- **[Mapas, zonas e cópias de segurança](Maps-Zones-and-Backups-pt)** — mudar o nome das zonas, cortar em dois mapas,
  fazer cópias de segurança e restaurar, copiar um mapa para um segundo robô.
- **[Mapas de calor de RTK e da ligação](RTK-and-Link-Heat-Maps-pt)** — encontre pontos mortos, posicione a sua estação base RTK
  e apanhe automaticamente quebras aleatórias.
- **[Proteções de segurança e recuperação automática](Safety-Guards-and-Auto-Recovery-pt)** — o que pausa o
  robô, o que limpa erros por si e o que, deliberadamente, não faz.
- **[Acesso remoto e o seu telemóvel](Remote-Access-and-Phone-pt)** — a ligação permanente, o código
  QR e como o adicionar ao ecrã inicial como se fosse uma aplicação.

## 📖 Glossário integrado

Todos os termos da aplicação estão definidos **dentro da aplicação** — toque em **📖** ao lado da versão. Está agrupado por
separador, é pesquisável, explica todas as abreviaturas, descreve o que fazem as opções de cada definição e cobre
todos os 113 códigos de erro e de aviso do robô. Abre no separador em que já estiver.

## Quando algo corre mal

- **[Resolução de problemas](Troubleshooting-pt)** — comece por aqui.
- **[Perguntas frequentes](FAQ-pt)** — as perguntas que surgem com mais frequência.
- **[Comunicar erros e problemas de segurança](Reporting-Bugs-and-Security-pt)** — como comunicar e
  o que nunca deve colar em público.
- **[Histórico de versões](Release-History)** — o que mudou, do mais recente para o mais antigo.

---

## ☕ Donativos

Se o Toolkit lhe for útil, pode apoiar o seu desenvolvimento em
**<https://ko-fi.com/lymow_toolkit>**.

É gratuito e assim continuará — os donativos são bem-vindos, nunca esperados.

## Comunidade

👉 **Grupo do Facebook:** https://www.facebook.com/share/g/1Jc7YfPStf/

Perguntas, ideias de funcionalidades e «isto também lhe aconteceu?» têm lá o seu lugar. Os relatos de erros ficam
melhor como [issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Agradecimentos

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — a integração do Home Assistant
para o Lymow One e a referência de autoridade do protocolo do dispositivo em que este
projeto assenta. Um enorme obrigado a esse projeto e aos seus autores.
