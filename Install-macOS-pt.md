🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · **🇵🇹 Português**

# Instalar no macOS

Funciona em Macs **Apple Silicon** (série M / série A) e **Intel**.

## 1. Transferir e descompactar

Na **[versão mais recente](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**,
transfira **`lymow-mac-vX.Y.Z.tar.gz`** e descompacte-o (duplo clique, ou `tar xzf`). Fica
com uma pasta `lymow-mac`.

## 2. Instalar

Abra o **Terminal**, faça `cd` para essa pasta e execute:

```bash
sudo bash install.sh
```

### Porque é que isto precisa de `sudo`

Ninguém deve dar direitos de administrador sem uma razão, por isso aqui fica a razão exata.

O macOS tem uma funcionalidade de privacidade chamada **acesso à rede local** que impede as aplicações de comunicar com outros
dispositivos na sua própria rede a menos que as autorize. A câmara em direto do seu robô é exatamente isso:
uma ligação direta deste Mac ao robô no seu Wi-Fi.

O macOS só *pede* essa autorização para certos tipos de ligação, e a câmara não é
um deles. Instalado como uma aplicação normal em segundo plano, a ligação do Toolkit ao robô é
recusada pelo sistema antes de sair do Mac — comunicada como **"No route to host"** — e não
há nada nas Definições do Sistema para ativar. A câmara falha então para sempre numa rede que está
a funcionar perfeitamente.

Os serviços em segundo plano instalados com `sudo` não estão sujeitos a essa restrição. É essa toda
a razão.

O `sudo` é usado **apenas** para instalar o serviço em segundo plano (em `/Library/LaunchDaemons`) e a
aplicação no ambiente de trabalho. Nada é enviado para lado nenhum, nenhum outro software é instalado a nível do sistema, e
`sudo bash uninstall.sh` remove tudo isso.

### Pode mudar-se de sítio, e isso é intencional

Se o descompactou em **Transferências**, **Secretária** ou **Documentos**, o instalador copia-se a si próprio para
`/usr/local/lymow-toolkit` e continua a partir daí. O macOS impede os serviços em segundo plano de
ler essas pastas — mesmo como root — pelo que um Toolkit instalado numa delas nunca conseguiria arrancar. Avisa-o
quando se muda. Depois disso, a instalação real vive aí, e a cópia que descompactou pode ser
eliminada.

O instalador também transfere o pequeno auxiliar de câmara **go2rtc** (necessário para a câmara Wi-Fi em direto) e um
**Python** suportado, se o seu Mac não tiver um. Nada mais é instalado a nível do sistema.

## 3. Abrir

O Toolkit **já está em execução** — arranca no arranque do sistema e reinicia-se a si próprio se parar, tal
como as versões para Windows e Linux.

Faça duplo clique em **Lymow Toolkit** na sua Secretária. Abre **http://127.0.0.1:8787** e, se o serviço
estiver parado, inicia-o primeiro. Depois siga
**[Primeira execução e início de sessão](First-Run-and-Sign-In-pt)**.

A partir do seu **iPhone/iPad** no mesmo Wi-Fi, use a ligação `http://<IP-do-seu-Mac>:8787` que o
`install.sh` imprimiu e depois use o QR na aplicação → **Adicionar ao ecrã principal** para o manter como um botão
de aplicação. (Encontre o IP em  → Definições do Sistema → Wi-Fi → Detalhes.) Se o macOS pedir para permitir
ligações recebidas, clique em **Permitir**.

## Parar

Use o botão **Encerrar** no Toolkit, ao lado de Terminar sessão. Pergunta primeiro, porque enquanto o
Toolkit está desligado nada está a vigiar o robô — sem alertas, sem retoma automática, sem pausa automática de segurança.

Volte a iniciá-lo a partir da aplicação **Lymow Toolkit** na sua Secretária. Reiniciar o Mac também o inicia
de novo; encerrá-lo não o desativa.

## Iniciar sessão com o Google ou a Apple

O início de sessão com e-mail e palavra-passe simplesmente funciona. **«Iniciar sessão com o Google»** e **«Iniciar sessão com a Apple»** precisam de um
navegador para apanhar a resposta do início de sessão, e o `install.sh` configura isso por si:

- Cria uma pequena aplicação auxiliar — **"Lymow Sign-In.app"**, criada no seu próprio Mac durante a
  instalação — que apanha a resposta. Da primeira vez, o seu navegador pede autorização para abrir
  **"Lymow Sign-In"**: permita e marque **Permitir sempre** para que nunca mais pergunte.
  O `install.sh` imprime `[2b] macOS — Google/Apple sign-in handler registered`.
- Abrir o painel **a partir do telemóvel ou de outro computador** também funciona: o toolkit
  repara que não está no próprio Mac e mostra o navegador de início de sessão diretamente dentro do
  painel.

Mais detalhes: **[Primeira execução e início de sessão](First-Run-and-Sign-In-pt)**.

## Opcional: um ícone de aplicação clicável

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Abra o `.dmg` e arraste a aplicação para Aplicações.

## Mantê-lo em execução

A partir da **v1.44.0** o macOS corre-o como um serviço em segundo plano, tal como o Windows e o Linux. Arranca no
arranque do sistema, reinicia-se se parar e não precisa de uma janela do Terminal aberta. Isto é importante,
porque **os cortes agendados e as proteções de segurança só funcionam enquanto o Toolkit está em execução**.

Antes da v1.44.0 só corria enquanto uma janela do Terminal ficasse aberta e nunca voltava depois de um
reinício, pelo que a monitorização parava sem aviso. Se estiver numa versão mais antiga, atualizar resolve
isso.

O Mac tem de se manter acordado para continuar a vigiar. Se o seu entra em suspensão, pondere executá-lo antes numa
máquina sempre ligada: um Raspberry Pi, um NAS ou o Home Assistant. Consulte
**[Instalar com Docker](Install-Docker-pt)** e
**[Instalar a aplicação HA (Add-on)](Install-Home-Assistant-pt)**.

Note que o toolkit já não precisa de estar na mesma rede que o robô — tudo exceto
o caminho gratuito da câmara por Wi-Fi passa pela nuvem. Consulte **[Separador Comando](Remote-Tab-pt)** para saber o que
isso significa para o consumo de dados da câmara.

## Requisitos

Apenas o macOS e uma ligação à internet. O Toolkit precisa de **Python 3.10 ou mais recente** e do auxiliar de câmara **go2rtc**;
o `install.sh` encontra-os se os tiver e transfere-os se não tiver — nada é instalado a nível
do sistema e nunca lhe é pedido que vá buscar seja o que for.

(A Apple fornece o Python 3.9, que é demasiado antigo. O instalador repara nisso e transfere um suportado
para a sua própria pasta em vez de tocar no seu sistema.)

A ligação fora de casa precisa de um pequeno auxiliar, que é transferido da mesma forma — em segundo plano,
com o que fez escrito em `vendor/cloudflared/install.log`. Se essa transferência não terminar, o
toolkit instala-o ele próprio da próxima vez que arrancar (v1.46.3 e mais recentes), pelo que o acesso fora de casa nunca é
algo que tenha de reinstalar. Consulte **[Acesso remoto e telemóvel](Remote-Access-and-Phone-pt)**.

Prefere um contentor? Use antes a transferência **[Docker](Install-Docker-pt)**.

## Atualizar

A partir da v1.44.0 o Toolkit avisa-o quando sai uma nova versão e pode instalá-la por si —
**Definições → Atualizações**, ou o ⚠️ no cabeçalho. Para atualizar manualmente, transfira a versão
`lymow-mac` mais recente e execute de novo `sudo bash install.sh`; reutiliza o seu início de sessão e as cópias de segurança.
Consulte **[Atualizar](Updating-pt)**.

## Desinstalar

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Execute-o a partir da pasta de instalação real — `/usr/local/lymow-toolkit` se o instalador se tiver mudado
para lá. Remove o serviço em segundo plano e a aplicação da Secretária, além dos ficheiros.

Consulte **[Desinstalar](Uninstalling-pt)**.
