🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · **🇵🇹 Português**

# Instalar no Windows

Windows 10 ou 11, 64 bits. Esta é a instalação mais fácil — um único ficheiro, e configura-se a si próprio como um
serviço em segundo plano sempre ativo.

## 1. Transferir

Na **[versão mais recente](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**,
descarregue:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — use este

O `.msi` é o instalador recomendado. O Windows Defender deixa-o em paz.

### `LymowToolkitSetup-vX.Y.Z.exe` — alternativa

O mesmo programa, num formato de instalador diferente. **Não está assinado**, por isso o Windows Defender pode mostrar um
aviso de vírus (frequentemente `Trojan:Script/Wacatac.H!ml`). **Isso é um falso positivo.** É uma
peculiaridade conhecida da aprendizagem automática que afeta instaladores não assinados deste tipo em toda a
indústria — não é específica deste programa e nada nele é malicioso. A única cura
real é um certificado pago de assinatura de código. O `.msi` evita o aviso por completo, e é
exatamente por isso que é a opção predefinida. Se não tiver um motivo para preferir o `.exe`, use o `.msi`.

## 2. Instalar

Faça duplo clique no `.msi` e siga as instruções. Precisa de direitos de administrador, porque
instala um serviço do Windows.

Eis o que realmente faz:

| O quê | Onde |
|---|---|
| Ficheiros do programa | `C:\Program Files\Lymow Toolkit` |
| Os seus dados (início de sessão, mapas, cópias de segurança, definições) | `C:\ProgramData\Lymow` |
| Registo do serviço | `C:\ProgramData\Lymow\logs\service.log` |
| Serviço do Windows | **`LymowToolkit`** — arranca automaticamente no arranque do sistema |
| Firewall | Regras de entrada para **TCP 8787** (o painel) e **UDP + TCP 8788** (a imagem da câmara por WiFi para navegadores noutros PCs da sua rede), para que telemóveis e outros PCs no seu Wi-Fi o consigam alcançar |
| Atalhos | Ambiente de trabalho + Menu Iniciar: **Lymow Toolkit** (abre o painel), **Lymow Tray** |

Inclui o seu próprio Python, o `go2rtc` (a câmara em direto) e o `cloudflared` — não instala mais nada.

## 3. Abrir

Faça duplo clique no atalho **Lymow Toolkit**, ou abra no navegador:

```
http://localhost:8787
```

Depois siga **[Primeira execução e início de sessão](First-Run-and-Sign-In-pt)**.

A partir do seu **telemóvel ou de outro PC** no mesmo Wi-Fi, use antes o endereço do computador na rede local —
execute `ipconfig` no PowerShell e use o **IPv4 Address**, p. ex. `http://192.168.1.50:8787`.
Consulte **[Acesso remoto e o seu telemóvel](Remote-Access-and-Phone-pt)**.

## O ícone da bandeja do sistema

O **Lymow Tray** é um pequeno gestor na bandeja do sistema — arranca com o Windows e permite iniciar,
parar e reiniciar o serviço, e abrir o painel, sem tocar na consola de Serviços.
É apenas um painel de controlo: **o toolkit continua a correr quer a bandeja esteja aberta quer não**,
porque o trabalho a sério é feito pelo serviço `LymowToolkit`.

## Mantenha-o em execução

Os cortes agendados, as proteções de segurança e a captura do histórico correm todos a partir deste computador. O
serviço trata disso automaticamente — arranca no arranque do sistema e continua a correr **sem nenhuma janela
aberta e sem nenhum separador do navegador aberto**. Só não desligue o computador numa altura em que tenha agendado
um corte, e não o ponha em suspensão. (Uma máquina em suspensão não dispara um agendamento.)

## Gerir o serviço manualmente

Se alguma vez precisar, num PowerShell **elevado**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Os registos ficam em `C:\ProgramData\Lymow\logs\service.log`.

## Atualizar

Transfira o `.msi` mais recente e execute-o — instale diretamente por cima, qualquer versão sobre qualquer
outra. O seu início de sessão, os mapas e as definições em `C:\ProgramData\Lymow` são mantidos. Consulte
**[Atualizar](Updating-pt)**.

> **Vem de uma versão antiga em `.exe`?** Desinstale primeiro a instalação `.exe` antiga em
> Adicionar/Remover programas e só depois instale o `.msi`.

## Desinstalar

Definições → Aplicações → **Lymow Toolkit** → Desinstalar. Consulte **[Desinstalar](Uninstalling-pt)** —
incluindo como eliminar os dados guardados, que o desinstalador deixa intencionalmente intactos.

## Problemas?

- **A página não carrega / «não é possível aceder a este site»** → o serviço pode não estar em execução. Verifique com
  `Get-Service LymowToolkit` e consulte **[Resolução de problemas](Troubleshooting-pt)**.
- **Funciona neste PC mas não a partir do telemóvel** → firewall ou endereço IP errado.
  **[Resolução de problemas](Troubleshooting-pt)** explica ambos passo a passo.
- **O Defender sinalizou o `.exe`** → veja a nota no passo 1; use o `.msi`.
