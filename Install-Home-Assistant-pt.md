🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · **🇵🇹 Português**

# Instalar a aplicação para Home Assistant (add-on)

O painel completo do toolkit, a correr como uma aplicação do Home Assistant. É um excelente sítio para ele:
o Home Assistant está sempre ligado, por isso os agendamentos, as proteções de segurança e a captura do histórico continuam
a funcionar 24 horas por dia.

> **Precisa do Home Assistant OS ou Supervised.** As aplicações (add-ons) não existem no **HA Container**
> nem no **HA Core** — nesses, use antes o pacote **[Docker](Install-Docker-pt)**. É a mesma
> aplicação.

> ### 📛 «Add-ons» chama-se agora «Apps»
> O Home Assistant **2026.2** (fevereiro de 2026) mudou o nome de **Add-ons** para **Apps** em toda a
> interface. Nada mudou na forma como funcionam — apenas os rótulos. Esta página usa os novos
> nomes, com os antigos entre parênteses. Se o seu Home Assistant for anterior à 2026.2, procure
> **Add-ons** e **Add-on Store** onde vir **Apps** e **App Store** abaixo.


> **🧪 v2 Beta:** adicione o repositório beta `https://github.com/AppGuy77/lymow-toolkit-v2-beta` na loja de add-ons e
> instale **Lymow Toolkit v2 Beta**. O Home Assistant trata-o como um segundo add-on com os seus próprios dados: inicie sessão de novo
> dentro dele e **pare o add-on v1 enquanto a beta corre** (ambos usam a rede do anfitrião na porta 8787). Para voltar atrás,
> pare o add-on beta e inicie o v1 — os dados dele nunca foram tocados.

## 1. Adicionar o repositório

1. No Home Assistant, vá a **Settings → Apps** e selecione **Install app**.
   *(Antes da 2026.2: **Settings → Add-ons → Add-on Store**.)*
2. Abra o menu **⋮** (canto superior direito) → **Repositories**.
3. Cole este URL e clique em **Add**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Atalho:** [**abrir a loja de aplicações no seu próprio Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/)
— essa ligação descobre por si o endereço da sua instância, pelo que não há endereço para escrever. Também
continua a funcionar quando o Home Assistant muda as coisas de sítio, que foi exatamente o que aconteceu na
2026.2. Depois continue a partir do passo 2 acima.

## 2. Instalar

Procure **Lymow Toolkit** na lista da loja — atualize a página se não aparecer de imediato —
e clique em **Install**.

A aplicação é **transferida já pronta para a sua máquina** (desde a v2.1.7 deixou de ser construída no
dispositivo), pelo que a primeira instalação demora um ou dois minutos com uma boa ligação. O Home Assistant
remove a imagem da versão anterior em cada atualização. Arquiteturas suportadas: `amd64`, `aarch64`, `armv7`.

## 3. Iniciar e abrir

Clique em **Start**, depois em **Open Web UI**, e inicie sessão com a sua conta Lymow.

**«Iniciar sessão com o Google»** e **«Iniciar sessão com a Apple»** funcionam aqui sem configuração extra — abrem um navegador na própria
máquina, diretamente dentro do painel (a aplicação inclui o Chromium para isso), inicia sessão no Google ou na Apple aí, e
termina por si só. Sem copiar/colar. Para a Apple, use o e-mail e a palavra-passe da sua Conta Apple mais o código de
6 dígitos. Depois consulte **[Primeira execução e início de sessão](First-Run-and-Sign-In-pt)**.

> **Num sistema Home Assistant de baixa potência** (um Raspberry Pi mais antigo, uma VM pequena), o início de sessão com o Google ou a Apple
> pode ser **lento ou difícil** — executa um navegador real na máquina, e memória limitada ou um disco lento
> podem fazê-lo penar. Um computador, um Mac ou uma máquina mais rápida lida com isso facilmente. Se o início de sessão com o Google
> não aparecer numa máquina pequena, **inicie sessão com o seu e-mail e palavra-passe** — não precisa de nada
> desse navegador.

> **Configuração inicial depois de atualizar para a v1.50.0** (a versão que adicionou o painel na barra lateral): se o
> painel ou as entidades do seu robô parecerem errados logo após a atualização, abra a configuração **Home
> Assistant** do Toolkit, escolha **Limpar dados** e depois **Configurar Home Assistant** de novo — e **repita isto
> algumas vezes se necessário** até ficar tudo limpo. É um acerto único depois da mudança de
> ingress, não uma avaria do seu robô.

## Notas que vale a pena conhecer

- **Duas formas de entrar, ambas ativas.** A partir da **v1.50.0**, o Toolkit aparece na barra lateral do Home Assistant
  (ingress): clique nele e abre dentro do HA, com o seu início de sessão do Home Assistant — sem porta, sem segunda
  palavra-passe, e funciona através do acesso remoto Nabu Casa. O endereço direto abaixo continua a funcionar
  exatamente como antes, e ainda precisa dele para uma coisa: a ligação QR do telemóvel (um telemóvel que a lê
  não está dentro do Home Assistant). A antiga entidade de câmara separada foi retirada a partir da v1.50.2 — a câmara
  em direto vive no painel do Toolkit, e a atualização remove a entidade antiga por si.

- **Porta 8787.** A aplicação corre na própria rede do anfitrião Home Assistant, pelo que qualquer dispositivo na sua
  rede local pode aceder diretamente a `http://<home-assistant-ip>:8787` — é isso que faz o acesso pelo telemóvel
  funcionar logo à partida. Pode alterar a porta no separador **Configuration** da aplicação. A imagem da câmara
  por WiFi para um PC Windows que navegue numa página `http://` simples atravessa a mesma rede na porta
  **8788** (UDP + TCP); no Home Assistant OS não há nada para abrir.
- **Deixe-a iniciada.** *Start on boot* está ativado por predefinição. Os cortes agendados e a recuperação
  automática de erros correm a partir da aplicação, por isso, se estiver parada, não acontecem.
- **Os seus dados persistem.** O início de sessão, as definições e as cópias de segurança do mapa ficam na pasta de dados
persistente da aplicação e sobrevivem a todas as atualizações e recompilações.
- **Também quer entidades?** Esta aplicação é o painel do Toolkit. O Toolkit pode *também* publicar o seu
  robô no Home Assistant como um dispositivo com cerca de 70 entidades e botões, e construir-lhe
  um painel para ele — consulte **[O seu robô no Home Assistant](Home-Assistant-Entities-pt)**. Isso
  funciona quer o Toolkit corra como esta aplicação, quer em qualquer outra máquina.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** é outro caminho para
  entidades; todos estes coexistem, com uma ressalva abaixo.

> ### ⚠️ Uma ligação por conta Lymow
> A nuvem Lymow permite **uma ligação por conta**. Se a aplicação oficial para telemóvel, uma segunda
> instalação do toolkit (digamos, um NAS *e* esta aplicação) ou outra integração tiver sessão iniciada ao
> mesmo tempo, vão alternadamente expulsar-se umas às outras. O toolkit deteta isto e di-lo
> claramente no cabeçalho («outra aplicação está a usar esta conta») em vez de lutar pela
> ligação — mas a solução é correr **um** toolkit e fechar a aplicação oficial quando não a
> estiver a usar. Consulte **[Resolução de problemas](Troubleshooting-pt)**.

## Atualizações automáticas

O Home Assistant mostra um botão **Update** na página do add-on quando sai uma nova versão, e o
Toolkit mostra um ⚠️ no seu próprio cabeçalho.

Para atualizar sem carregar em nada, ative **Auto update** na página do add-on. O **Watchdog**,
ao lado, reinicia o add-on se alguma vez parar — vale a pena tê-lo ativo para um robô que está a ser monitorizado.

As atualizações do add-on pertencem ao Supervisor, que já sabe fazê-las em segurança, por isso o Toolkit
não tenta atualizar-se a si próprio aqui.

## Atualizar

Quando sai uma nova versão do toolkit, o Home Assistant mostra um botão **Update** na página
da aplicação. Clique nele — o seu início de sessão, definições e cópias de segurança são preservados.

## Desinstalar

Página da aplicação → **Uninstall**. Isso remove a aplicação e os seus dados. Para deixar também de seguir o
repositório: **⋮ → Repositories** → remova o URL.

## Problemas?

- **O toolkit não aparece na loja** → atualize a página e depois recarregue o navegador. Confirme
  que o URL do repositório foi adicionado exatamente como acima.
- **A instalação ou a atualização falha durante a transferência** → a causa habitual é uma ligação lenta ou
  interrompida. Tente de novo e veja o registo da aplicação para o erro real.
- **Procurar atualizações não mostra nada e as páginas Armazenamento ou Registos do Home Assistant não abrem**
  → o disco do Home Assistant está provavelmente cheio: abaixo de 2 GB livres o Home Assistant recusa atualizações
  de add-ons. Abra o Toolkit e veja **Dados avançados → Computador do Toolkit**, que mostra o espaço livre nesse
  disco. As versões anteriores à v2.1.7 deixavam uma imagem por atualização; recupere-o uma vez a partir da consola
  do Home Assistant (`login`, depois `docker image prune -a -f`) e reinicie o Home Assistant.
- **A Web UI não abre** → certifique-se de que a aplicação está **Started** e verifique depois o seu separador **Log**.

Mais em **[Resolução de problemas](Troubleshooting-pt)**.
