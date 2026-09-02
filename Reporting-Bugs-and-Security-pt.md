🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · **🇵🇹 Português**

# Comunicar erros e problemas de segurança

## 🐞 Encontrou um erro, ou quer uma funcionalidade?

**[Abra um issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
há um formulário que o guia passo a passo.

### O que torna um relatório realmente corrigível

1. **A sua versão** — mostrada no cabeçalho do painel.
2. **A sua plataforma** — Windows `.msi`, macOS, Linux, Docker ou o add-on do Home Assistant.
3. **O que esperava** vs. **o que aconteceu**, e mais ou menos quando.
4. **O Registo de eventos.** Vá a **[Dados avançados](Advanced-Data-Tab-pt)** → Registo de eventos → **📋 Copiar**,
   abrangendo o momento em que correu mal. É de longe a coisa mais útil que pode anexar.
5. Para problemas de RTK, de ligação ou de «ficou offline»: uma **exportação do registo RTK** (CSV ou TXT) e o
   **registo de quedas** do ⚙️ do Calor da ligação — consulte
   **[Mapas de calor de RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**.

### ⚠️ Antes de colar seja o que for em público

> **Nunca inclua:**
> - o **e-mail ou a palavra-passe da sua conta Lymow**
> - **dados em bruto do mapa ou do GPS** — o seu mapa é o **limite da sua propriedade**, e as coordenadas
>   revelam exatamente onde mora
> - capturas de ecrã que mostrem a sua morada, a sua rua ou arredores identificáveis
>
> O formulário de issue tem uma caixa de verificação de privacidade como lembrete. Desfoque ou recorte as capturas do mapa e
> descreva os locais de forma relativa («o canto do fundo, a seguir ao barracão») em vez de por coordenadas.

Se um responsável precisar de dados ao nível das coordenadas para diagnosticar algo, pedi-los-á
em privado.

---

## 🔒 Encontrou uma vulnerabilidade de segurança?

**Comunique-a em privado. Nunca num issue público.**

👉 **[Comunicar uma vulnerabilidade](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Isso abre um **aviso de segurança privado**, visível apenas para o responsável. As condições completas estão
na
**[Política de segurança](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)** do repositório,
que abrange:

- **Versões suportadas** — a versão mais recente
- **Uma confirmação de receção em 7 dias** como objetivo
- **Divulgação coordenada** — tempo para corrigir antes de os detalhes se tornarem públicos
- **Porto seguro** para investigação de boa-fé
- **Âmbito** — o que conta e o que não conta
- **Orientações para o operador** — como executar o Toolkit em segurança

**Por favor, não publique exploits funcionais em público.** Este software conduz uma máquina com lâminas nos
quintais das pessoas; um exploit público põe utilizadores reais em risco antes de uma correção lhes chegar.

---

## 💬 Tem só uma pergunta?

O **[grupo do Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/)** é o sítio certo —
cerca de 5400 proprietários de Lymow, e normalmente alguém já passou pelo seu problema. Consulte primeiro
**[Resolução de problemas](Troubleshooting-pt)** e as **[Perguntas frequentes](FAQ-pt)**; cobrem a maior parte.

---

## 🙏 Comentários especialmente bem-vindos

**A recuperação de erros precisa de dados do mundo real.** Há muito mais códigos de erro por aí do que qualquer
relvado sozinho produz. Se o seu robô der um código e o Toolkit o tratar — bem ou mal —
diga-nos, por favor:

- **qual o código** (o Registo de eventos nomeia-o em linguagem simples)
- **o que o Toolkit fez** — recuperou, entrou em ciclo, desistiu?
- **o que esperava**

Esses comentários são o que torna **[as proteções de segurança](Safety-Guards-and-Auto-Recovery-pt)** melhores para
toda a gente.

---

## Com o que este projeto não pode ajudar

- **Avarias de hardware, garantia e reparações** → contacte a Lymow. Este é um projeto comunitário
  independente e não tem qualquer relação com eles.
- **Problemas de mapeamento** (desenhar, dividir, unir zonas) → isso faz-se na aplicação oficial Lymow
  por Bluetooth.
- **Erros de firmware** → o Toolkit comunica o que o robô diz; não pode alterar o comportamento
  do firmware.
