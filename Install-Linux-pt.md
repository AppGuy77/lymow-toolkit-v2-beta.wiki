🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · **🇵🇹 Português**

# Instalar em Linux / Ubuntu / Raspberry Pi

Instala-se como um **serviço em segundo plano 24/7** em Ubuntu, Debian, Raspberry Pi OS e semelhantes.
Funciona em máquinas Intel/AMD e ARM. É a melhor configuração para agendamentos, porque a
máquina costuma estar sempre ligada.

Prefere um contentor? Use antes o **[Docker](Install-Docker-pt)** — é a mesma aplicação.

## 1. Transferir e descompactar

A partir da **[versão mais recente](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Instalar

```bash
sudo bash install.sh
```

É essa toda a instalação. Cria um ambiente Python local, instala o pequeno auxiliar de câmara **go2rtc** (necessário para
a câmara em direto por Wi-Fi), instala o serviço em segundo plano, abre a firewall, obtém opcionalmente
o auxiliar de acesso remoto e, por fim, mostra a sua **ligação local e um código QR**.

Cada passo comunica o que realmente aconteceu — se algo não pôde ser instalado, diz-o e
mostra o erro real em vez de uma mensagem genérica. A ligação que mostra é verificada antes de
ser apresentada.

O auxiliar de acesso remoto é transferido em segundo plano, para nunca atrasar a instalação, e o que
fez fica registado em `vendor/cloudflared/install.log`. Se essa transferência não terminar, o toolkit
instala o auxiliar por si próprio na próxima vez que arrancar (v1.46.3 e mais recentes) — não precisa de reinstalar.

É seguro voltar a executá-lo — é idempotente, e voltar a executá-lo é exatamente a forma de atualizar.

## 3. Abrir

- Nesta máquina: **http://127.0.0.1:8787**
- A partir de um telemóvel ou de outro dispositivo na mesma rede Wi-Fi: a ligação `http://<this-ip>:8787` que
  o `install.sh` mostrou.

No telemóvel, use **Adicionar ao ecrã principal** para o manter como um botão de aplicação. Depois siga
**[Primeira execução e início de sessão](First-Run-and-Sign-In-pt)**.

## Iniciar sessão com o Google — computador de secretária *e* servidor sem interface gráfica

O início de sessão com e-mail/palavra-passe funciona da mesma forma em todo o lado, sem passos extra. **«Iniciar sessão com
o Google»** precisa de um navegador real para receber a resposta do Google, e o `install.sh` configura o caso
em que se encontra:

- **Ubuntu com ambiente de trabalho** (esta máquina tem um ambiente gráfico): regista um manipulador de início de sessão,
  pelo que o início de sessão com o Google termina sozinho — clica, escolhe a sua conta, pronto. Verá
  `[2b] Desktop detected — Google sign-in handler registered`.
  Abrir o painel a partir do **telemóvel ou de outro PC** também funciona: o toolkit percebe que o
  visitante não está nesta máquina e mostra o navegador de início de sessão diretamente dentro do painel.
- **Servidor sem interface gráfica** (Ubuntu Server, um Pi sem ambiente de trabalho): não há um navegador local para
  receber a resposta, por isso o `install.sh` instala um pequeno navegador na própria máquina (Chromium) e o «Iniciar sessão
  com o Google» abre **diretamente dentro do painel** — inicia sessão aí e termina por
  si só, sem nada para copiar ou colar. Verá
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Se não for possível instalar o Chromium, recorre a colar o endereço devolvido — e
  **o início de sessão com e-mail/palavra-passe evita tudo isto** num servidor.

## O serviço

O instalador cria um serviço systemd que arranca no início do sistema e reinicia em caso de falha:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Deixe-o a funcionar.** Os cortes agendados, as proteções de segurança e a captura do histórico são todos disparados a partir
desta máquina — o separador do navegador não precisa de estar aberto, mas o serviço precisa de estar ativo.

## Opções

| Variável | Efeito |
|---|---|
| `LYMOW_PORT=8791` | Muda a porta em que escuta — a regra da firewall, a ligação mostrada e o serviço acompanham-na |
| `LYMOW_NO_REMOTE=1` | Salta a transferência do auxiliar de acesso remoto durante a instalação |

Por exemplo: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Atualizar

A partir da **v1.44.0**, o Toolkit avisa quando sai uma nova versão e pode instalá-la por si —
**Definições → Atualizações**, ou o ⚠️ no cabeçalho. Para atualizar manualmente, transfira a versão
mais recente, descompacte-a por cima/ao lado da pasta antiga e execute novamente `sudo bash install.sh`. Reutiliza
o seu início de sessão e as cópias de segurança. Consulte **[Atualizar](Updating-pt)**.

## Parar

Use o botão **Encerrar** no Toolkit, ao lado de Terminar sessão. Pede confirmação primeiro, porque enquanto o
Toolkit está desligado nada está a vigiar o robô.

Num servidor sem interface gráfica, lembre-se de que vai precisar de acesso por terminal ou SSH para o voltar a iniciar:

```bash
sudo systemctl start lymow
```

Reiniciar a máquina também o volta a iniciar — encerrar não desativa o serviço.

## Desinstalar

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Consulte **[Desinstalar](Uninstalling-pt)**.

## Problemas?

- **Acessível em `localhost` mas recusado a partir de outros dispositivos** → firewall. Verifique
  `sudo ufw status verbose`; se a porta 8787 não estiver permitida:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (A porta 8788, UDP + TCP, transporta a imagem da câmara por WiFi para navegadores noutros PCs da sua rede.)
- **Totalmente inacessível** → verifique `sudo systemctl status lymow` e
  `sudo journalctl -u lymow -n 50`.

Mais em **[Resolução de problemas](Troubleshooting-pt)**.
