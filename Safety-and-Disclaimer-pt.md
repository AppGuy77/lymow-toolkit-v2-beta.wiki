🌐 [🇬🇧 English](Safety-and-Disclaimer) · [🇳🇱 Nederlands](Safety-and-Disclaimer-nl) · [🇩🇪 Deutsch](Safety-and-Disclaimer-de) · [🇫🇷 Français](Safety-and-Disclaimer-fr) · [🇪🇸 Español](Safety-and-Disclaimer-es) · [🇩🇰 Dansk](Safety-and-Disclaimer-da) · [🇫🇮 Suomi](Safety-and-Disclaimer-fi) · [🇸🇪 Svenska](Safety-and-Disclaimer-sv) · [🇨🇿 Čeština](Safety-and-Disclaimer-cs) · [🇸🇰 Slovenčina](Safety-and-Disclaimer-sk) · [🇭🇺 Magyar](Safety-and-Disclaimer-hu) · [🇪🇪 Eesti](Safety-and-Disclaimer-et) · [🇱🇻 Latviešu](Safety-and-Disclaimer-lv) · [🇱🇹 Lietuvių](Safety-and-Disclaimer-lt) · [🇮🇹 Italiano](Safety-and-Disclaimer-it) · **🇵🇹 Português**

# Segurança e isenção de responsabilidade

Leia isto uma vez, com atenção. É curto.

## ⚠️ Este software controla uma máquina real com lâminas em rotação

- **Use-o por sua conta e risco.**
- **Sem garantia.** O Lymow Toolkit é fornecido **«tal como está»** ao abrigo da GNU Affero General
  Public License v3. Os autores **não são responsáveis** por ferimentos, danos materiais ou por um robô
  perdido ou danificado.
- **Supervisione o seu robô.** **Não** trate o arranque/paragem remotos, a câmara ou as proteções de
  segurança como um substituto de manter pessoas, animais e mãos afastados das lâminas.
- **É responsável** por cumprir os termos da garantia do seu robô e quaisquer leis
  aplicáveis onde vive.

## Sobre as proteções de segurança em particular

As **[proteções de segurança](Safety-Guards-and-Auto-Recovery-pt)** — pausa automática, limpeza de erros,
retoma automática — são uma comodidade, não um sistema de segurança.

- **Só funcionam enquanto o toolkit está em execução.** Se o seu computador estiver desligado, em suspensão, ou o
  serviço parado, **nenhuma delas está ativa**.
- **Não conseguem ver o que o robô não vê.** Reagem ao que o robô comunica.
- **Limpam deliberadamente alguns erros de forma automática.** É isso que as torna úteis, e é
  também por isso que cada erro tem a sua **própria contagem de reinícios** — para que um robô realmente preso deixe de ser
  reiniciado.
- **O firmware do próprio robô tem sempre a última palavra.** Recusa-se a mover-se enquanto um perigo
  real, como ser levantado ou inclinado, persistir. O toolkit não consegue, nem tenta, contornar
  isso.

## Sobre a rotação manual das lâminas

A rotação manual das lâminas no **[separador Comando](Remote-Tab-pt)** liga lâminas reais a pedido.

- Mantenha pessoas, animais e mãos afastados.
- Nunca o faça com o robô levantado, inclinado ou virado ao contrário.
- O toolkit impõe uma regra: as **lâminas só rodam enquanto estiver a chegar uma imagem da câmara em
  direto** — se o vídeo se perder, param. Isso é uma rede de segurança, não uma licença para ser descuidado.

## Projeto independente

**Não é afiliado, aprovado nem suportado pela Lymow.** «Lymow» e «Lymow One» são usados
apenas para descrever aquilo com que este software é compatível. Não contacte o suporte da Lymow
sobre o toolkit — não foram eles que o escreveram e não podem ajudar.

## Os seus dados

- Inicia sessão com a **sua própria** conta Lymow. Nada é partilhado com mais ninguém e não há
  análises nem telemetria de terceiros.
- O seu **mapa é o limite GPS da sua propriedade**. Nunca cole dados brutos de mapa ou de posição num
  issue público ou numa publicação de fórum. Consulte
  **[Comunicar erros e problemas de segurança](Reporting-Bugs-and-Security-pt)**.

## Postura de segurança

- O painel é um **servidor web local protegido por palavra-passe**. Escolha uma palavra-passe forte.
- **O acesso remoto é opcional.** Ative-o apenas se compreender que torna o painel
  acessível a partir da internet — ainda protegido pela sua palavra-passe. Só na rede local ou por VPN é mais seguro. Consulte
  **[Acesso remoto e o seu telemóvel](Remote-Access-and-Phone-pt)**.
- Encontrou uma vulnerabilidade? Comunique-a **em privado** — consulte
  **[Comunicar erros e problemas de segurança](Reporting-Bugs-and-Security-pt)**. Não publique
  exploits funcionais em público.

## Licença

**GNU Affero General Public License v3.** Os forks e as redistribuições têm de permanecer abertos sob a
mesma licença.
