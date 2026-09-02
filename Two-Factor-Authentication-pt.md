🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · **🇵🇹 Português**

# Autenticação de dois fatores

A autenticação de dois fatores (2FA) é uma segunda fechadura no **próprio ecrã de início de sessão do Toolkit**: desbloquear o painel
exige a sua palavra-passe da aplicação **mais um código de 6 dígitos** de uma aplicação de autenticação no seu telemóvel. Alguém
que descubra a sua palavra-passe continua sem conseguir entrar sem o seu telemóvel.

É **opcional e está desligada por defeito**, e protege apenas o Toolkit — **o início de sessão da sua conta
Lymow não muda.**

**Qualquer aplicação de autenticação normal serve:** Google Authenticator, Authy, 1Password, Bitwarden,
Microsoft Authenticator, ou a integrada no iPhone (Definições → Palavras-passe).

---

## Cenário 1 — já usa o Toolkit

1. Abra **Definições → Segurança**.
2. Prima **Ativar autenticação de dois fatores**.
3. **Leia o código QR** com a sua aplicação de autenticação — ou escreva a *chave de configuração* à mão na aplicação.
4. **Introduza o código de 6 dígitos** que a aplicação mostra agora. A autenticação de dois fatores só é ativada depois desta prova, por isso
   nunca a pode ativar e ficar trancado de fora.
5. **Guarde os seus 8 códigos de recuperação.** São mostrados exatamente uma vez — coloque-os num gestor de palavras-passe ou
   num sítio igualmente seguro.

A partir daí, iniciar sessão pede: palavra-passe → código de 6 dígitos.

## Cenário 2 — uma instalação nova

No ecrã **Criar uma palavra-passe da aplicação** verá um interruptor **Ativar autenticação de dois fatores**.
Ligue-o, defina a sua palavra-passe, e a mesma configuração por QR (passos 3–5 acima) corre ali mesmo —
antes de alguma vez ver o painel. Se deixar o interruptor desligado, pode sempre ativá-la mais tarde
pelo Cenário 1.

---

## No dia a dia

- **Memorizar este dispositivo durante 30 dias** — marque isto ao iniciar sessão no seu próprio computador ou telemóvel e esse
  navegador dispensa o código durante um mês. Nunca o marque numa máquina partilhada ou pública.
- **Perdeu o telemóvel?** Escreva um dos seus **códigos de recuperação** em vez do código de 6 dígitos. Cada um funciona
  exatamente uma vez. Pode gerar um novo conjunto de 8 em Definições → Segurança (o que invalida o conjunto antigo).
- **Um dispositivo memorizado foi perdido ou vendido?** Definições → Segurança → **Esquecer dispositivos memorizados**
  termina a sessão de todos os navegadores memorizados de uma vez — a cada um será pedido um código no próximo início de sessão.
- **Desligá-la** exige um código atual (ou um código de recuperação), por isso não pode ser desligada por
  alguém que se aproxime de um painel desbloqueado.

## Bom saber

- **Aos utilizadores do Home Assistant nunca é pedido um código dentro do HA** — o Home Assistant já o tinha
  autenticado antes de o painel abrir. O endereço direto (`:8787`) mantém a sua palavra-passe + código.
- **Completamente trancado de fora?** A reposição **Esqueceu-se da palavra-passe?** existente continua a funcionar, e limpa
  a autenticação de dois fatores juntamente com a palavra-passe. Como sempre, uma reposição também termina a sessão do Toolkit na sua conta
  Lymow — por isso uma reposição, por si só, nunca deixa ninguém chegar ao robô.
- Os códigos são do tipo normal de 6 dígitos / 30 segundos (TOTP). Os códigos errados contam para o mesmo
  bloqueio anti-força-bruta que as palavras-passe erradas.
