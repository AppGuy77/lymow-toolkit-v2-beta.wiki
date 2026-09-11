🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Schnitteinstellungen erklärt

Öffne die **Mäheinstellungen** über die Karte auf dem **[Übersicht-Tab](Overview-Tab-de)**. Alles sind
Schieberegler (praktisch am Handy), mit einer **Live-Vorschau des Schnittwinkels**, die beim Ziehen die
Mähstreifen auf deine Zonen zeichnet.

Eine einzige Schaltfläche **Alle Einstellungen speichern** speichert das ganze Panel, und deine Auswahl wird
**gemerkt** — sie springt nicht auf alte Werte zurück und übersteht auch einen frischen Browser.

> **Nichts hier ändert einen Mähvorgang, der bereits läuft.** *(v1.47.1)* Der Mäher speichert diese
> Einstellungen und verwendet sie ab dem **nächsten** Mähvorgang — so funktioniert die Maschine, das ist keine
> Einschränkung des Toolkits. Um eine andere Einstellung auf dem Gras auszuprobieren, das du gerade mähst: Mähvorgang stoppen, speichern und
> neu starten. Frühere Versionen hatten eine Schaltfläche **Auf Mäher anwenden**, die etwas anderes suggerierte; sie wurde
> entfernt, zusammen mit der Aufteilung in „Live“- und „Karten“-Einstellungen.

---

## 🔑 Die eine Regel, die entscheidet, wohin eine Einstellung geht

> **Nichts ausgewählt → die Einstellungen sind GLOBAL, für alle Zonen.**
> **Zonen auf der Karte ausgewählt → nur die Werte, die vom globalen Wert ABWEICHEN, werden zu den individuellen
> Einstellungen dieser Zonen.** Alles andere folgt weiter den globalen Einstellungen.

Das ist dieselbe Regel, die auch die offizielle App verwendet. Sie gilt für Höhe, Geschwindigkeit, Winkel, Muster, Kreuzschnitt,
Bahnabstand, Rand- und Hinderniseinstellungen.

**Speicherst du globale Einstellungen, während einige Zonen individuell eingestellt sind, wirst du gefragt, was passieren soll** *(v1.51.7)*:
**Individuelle behalten** — jede Zone behält nur die Werte, die sie individuell gesetzt hat; jede andere Einstellung jeder
Zone folgt den neuen globalen Werten. **Zonen überschreiben** — die individuellen Einstellungen der Zonen werden auf dem
Mäher gelöscht, sodass alle Zonen die globalen Werte verwenden, und ein Ergebnisfenster zeigt, was der Mäher tatsächlich behalten hat.

**Das Toolkit und die offizielle App teilen sich einen Satz Einstellungen.** Beide lesen und schreiben dieselbe
globale Konfiguration und dieselben Zonen-Konfigurationen auf dem Mäher, und pro Zone gewinnt das letzte Speichern. Ein im
Toolkit gespeicherter globaler Wert erscheint in der App; ein in der App geänderter globaler Wert wird vom Toolkit übernommen, sobald
der Mäher das nächste Mal seine Karte sendet.

Zonen mit unterschiedlichen Einstellungen **mähen zusammen in einem Durchlauf** — jede Zone trägt ihre eigenen Einstellungen
auf dem Mäher, der Durchlauf muss also nicht aufgeteilt werden.

Individuelle Zoneneinstellungen werden ✅ **auf dem Mäher gespeichert**: Bahnabstand, Muster, Kreuzschnittwinkel,
Mähreihenfolge, Randrunden und -richtung, Sperrzonen-Runden, Hinderniserkennung, Randverfolgung, Entladung
draußen, Schnitthöhe, Mähgeschwindigkeit und Messerdrehzahl werden alle in der Zone gespeichert, die du ausgewählt hast. Zonen, die du
nicht individuell eingestellt hast, folgen deinen globalen Einstellungen und ändern sich mit ihnen. **Karten-Konfigurationsscan**
(Einstellungen → Erweitert) listet für jede Zone auf, was sie selbst speichert und womit sie mähen wird.

---

## Die Schnitteinstellungen ✅

Das sind echte Mähereinstellungen, die offizielle Lymow-App sieht sie also auch. Alle gelten ab
deinem nächsten Mähvorgang.

| Einstellung | Hinweise |
|---|---|
| **Schnitthöhe** | Die Höhe des Mähwerks. |
| **Mähgeschwindigkeit** | Wie schnell er beim Mähen fährt. |
| **Bahnabstand** | **25 / 30 / 35 cm** — die Werte, die der Mäher akzeptiert. |
| **Messerdrehzahl** | **Eco · Standard · Power · Turbo**, als vier Schaltflächen mit deiner Einstellung hervorgehoben *(v1.47.1)* — siehe unten. |

**Verbindungswege** stehen unten im Panel unter einer eigenen Überschrift: **Mähwerkshöhe auf Verbindungswegen**,
**Hinderniserkennung auf Verbindungswegen** (Standard **Smart**) und **Omniräder anheben**. Diese konfigurieren
die Verbindungswege selbst, gelten also für die ganze Maschine — egal, ob du Zonen ausgewählt hast
oder nicht. Sie werden vom Toolkit gespeichert und **bei jedem Mähstart erneut angewendet**, damit sie nicht
unbemerkt auf die Standardwerte des Mähers zurückfallen.

### Die Messerdrehzahl ist eine Stufe, keine Drehzahl in rpm

Der Mäher akzeptiert **vier Messerstufen** — **Eco**, **Standard**, **Power** und **Turbo**. Seit
v1.47.1 sind das vier Schaltflächen quer über das Panel, mit der eingestellten Stufe hervorgehoben, sodass du
deine Messerdrehzahl siehst, ohne etwas öffnen zu müssen.

Das Toolkit zeigt absichtlich nur die Namen. Frühere Versionen boten eine rpm-Zahl (3000–6000) an,
die der Mäher auf sein Maximum begrenzte — das Messer lief also **immer auf Turbo**,
egal was du eingestellt hattest. Das ist behoben; hattest du in einer alten Version eine rpm-Zahl gesetzt, wird sie auf
die passende Stufe übernommen.

(Die **gemessene** Drehzahl, mit der das Messer tatsächlich dreht, ist ein separater, echter Messwert — du findest sie in
der Diagnose unter **[Erweiterte Daten](Advanced-Data-Tab-de)**.)

### Messerdrehzahl pro Zone ✅

Du kannst eine Messerstufe **pro Zone** setzen; sie wird zusammen mit den anderen Einstellungen dieser Zone auf dem Mäher
gespeichert, bereit für den nächsten Mähvorgang dieser Zone.

---

## Die Karteneinstellungen ✅ *(werden in die Karte gespeichert, wenn keine Zonen ausgewählt sind)*

Diese werden in die Karte selbst geschrieben, genauso sorgfältig, wie es die offizielle App macht:

> **Der Mäher muss im Ruhezustand sein**, und **nur was du geändert hast, wird geschrieben** (Lesen–Zusammenführen–Schreiben) — damit
> das Speichern einer Einstellung nicht versehentlich die anderen zurücksetzt.

| Einstellung | Optionen |
|---|---|
| **Schnittwinkel** | **Optimiert** oder ein fester Winkel 0–180° |
| **Kreuzschnittwinkel** | Der Kreuzungswinkel, den das Schachbrett verwendet |
| **Kreuzschnitt-Farbe** | Die Farbe, in der die Karte den kreuzenden Durchgang malt (v1.47) |
| **Kreuzschnitt-Transparenz** | Wie durchsichtig diese Farbe ist, damit du die beiden Durchgänge vergleichen kannst (v1.47) |
| **Bahnabstand** | **25 / 30 / 35 cm** (die Werte, die der Mäher akzeptiert) |
| **Mähreihenfolge** | **Innenfläche zuerst**, **Rand zuerst** oder **Nur Innenfläche** |
| **Randrunden** | Wie viele Randrunden |
| **Randrichtung** | **Im Uhrzeigersinn**, **Gegen den Uhrzeigersinn** oder **Zufällig** |
| **Sperrzonen-Randrunden** | Runden um Sperrzonen |
| **Hindernisvermeidung** | Ein/Aus |
| **Hinderniserkennung am Rand** | Ein/Aus |
| **Randverfolgung** | **Präzise** oder **Versatz** |
| **Entladung draußen** | Ein/Aus |

**Jede einzelne davon wird nach dem Schreiben auf dem Mäher bestätigt** — auch Einstellungen, die auf
„Aus“ oder null stehen. Das ist wichtig: Genau die gingen früher auf dem Weg zum Mäher stillschweigend
verloren, sodass „Rand zuerst“ (oder das Ausschalten von etwas) scheinbar gespeichert wurde, aber nie
wirklich ankam. Bestätigt sich ein Schreibvorgang nicht, sagt dir das Toolkit das, statt Erfolg zu behaupten.

---

## 🎨 Mähmuster ✅

| Muster | Was es macht |
|---|---|
| **Zickzack** | Das normale Hin und Her. |
| **Schachbrett** | Kreuzschnitt / kariert — zwei sich kreuzende Durchgänge im Kreuzungswinkel deiner Wahl. |
| **Adaptives Zickzack** | Zickzack, das sich an die Zonenform anpasst. |

Das Schachbrettmuster wird mit genau der Kombination von Einstellungen gesendet, die der Mäher braucht, um
beide kreuzenden Durchgänge korrekt zu fahren — an einer echten Maschine überprüft. Falls das Schachbrett bei dir früher nie
zu funktionieren schien: Das ist der Grund.

### Sehen, was der kreuzende Durchgang abgedeckt hat *(v1.47)*

Ein Kreuzschnitt mäht dieselbe Zone **zweimal, in zwei Richtungen**. Früher wurden beide im selben
Grün gemalt, sodass man nicht erkennen konnte, ob der zweite Durchgang einen Streifen ausgelassen hatte.

Der kreuzende Durchgang wird jetzt in **einer eigenen Farbe** gemalt — standardmäßig Orange — über dem ersten.
Wo er noch nicht war, ist darunter weiterhin gemäht zu sehen, sodass eine Lücke auffällt, solange es sich
noch lohnt, etwas dagegen zu tun.

Sowohl die Farbe als auch **ihre Durchsichtigkeit** stehen direkt neben dem Kontrollkästchen **Kreuzschnitt**, hier und
im Mehrfach-Durchgang-Panel. Es ist eine einzige Einstellung: Änderst du sie an einer Stelle, folgt die andere. Dreh
die Transparenz herunter, um den ersten Durchgang durch den zweiten hindurch zu sehen und beide zu vergleichen.

Beide Farben bleiben nach dem Mähen auf der Karte — nach einem abgeschlossenen Mähvorgang, einem abgebrochenen und einer Rückkehr
zur Ladestation. Ein neuer Mähvorgang löscht die Farbe **nur für die Zonen, die dieser Mähvorgang tatsächlich mäht**;
alles andere bleibt, wie du es hinterlassen hast. Die Schaltfläche 🗑️ löscht weiterhin alles für diesen Mäher.

> **Behoben in v1.47.1:** In v1.47.0 konnte diese Farbe bei einem Mähvorgang erscheinen, der **kein** Kreuzschnitt war —
> die Karte malte grün, während der Mäher mähte, und färbte dann hinter der Maschine einen Teil orange um. Sie
> behandelte eine gewöhnliche Durchgangsgrenze (von der Innenfläche zu den Randrunden oder der Wechsel zur nächsten
> Zone) als Beginn eines kreuzenden Durchgangs. Die Kreuzschnitt-Farbe wird jetzt nur noch dort verwendet, wo die Zone
> tatsächlich auf Kreuzschnitt eingestellt ist. Hast du davon noch Orange auf der Karte, verschwindet es beim Update von selbst — deine
> Abdeckung ist nicht betroffen.

---

## ⧉ Mehrfach-Durchgang (Aufholen) 🧰

Für hohes oder verwildertes Gras — dieselben Zonen mehrmals in einem Durchlauf mähen und das Gras
schrittweise kürzen, statt es zu skalpieren. Alle Details auf der Seite **[Übersicht-Tab](Overview-Tab-de)**.

**Jeder Durchgang hat seine eigenen drei Einstellungen:**

| Pro Durchgang | |
|---|---|
| **Schnitthöhe** | wie tief dieser Durchgang geht |
| **Mähgeschwindigkeit** | langsamer schneidet in dichtem Gras besser und schont den Messermotor |
| **Messerdrehzahl** | Eco / Standard / Power / Turbo für diesen Durchgang |
| **Bahnabstand** | wie weit auseinander dieser Durchgang seine Bahnen legt (25/30/35 cm) — anfangs breiter, um das Gröbste wegzuräumen, zum Schluss enger |

Ein Durchlauf mit zwei Durchgängen kann also den ersten Durchgang auf Turbo und 4 Zoll (ca. 10 cm) kriechen und dann schneller und leiser
auf 2 Zoll (ca. 5 cm) abschließen. Deine normalen Einstellungen werden am Ende des Durchlaufs automatisch wiederhergestellt.

**Zonen, die größer sind als eine Akkuladung, funktionieren.** Ist der Akku mitten im Durchgang leer, fährt der Mäher zur Ladestation,
lädt und beendet diesen Durchgang von selbst (sein Verhalten „Automatisch laden & fortsetzen“) — der Durchlauf bleibt bestehen,
und der nächste Durchgang wird erst gesendet, wenn der aktuelle wirklich zu Ende ist. Die Übersicht zeigt
„Durchgang 1 von 2 pausiert — lädt“, solange er wartet. Ist „Automatisch laden & fortsetzen“ am Mäher ausgeschaltet,
wartet der Durchlauf an der Ladestation, bis du den unfertigen Durchgang selbst fortsetzt.

### Einen Durchgang als Kreuzschnitt

Stell das **direkt im Mehrfach-Durchgang-Panel** ein, unter Rand (Kante) — setze den Haken bei **Kreuzschnitt-Durchgang
(kariert) hinzufügen** und wähle:

- **Nur letzter Durchgang** — die übliche Wahl. Die regulären Durchgänge kürzen das Gras; der letzte Durchgang ist ein
  Kreuzschnitt auf deiner endgültigen Höhe.
- **Nur erster Durchgang**
- **Jeder Durchgang**

Der Kreuzungswinkel wird ebenfalls genau dort eingestellt. Ein Kreuzschnitt-Durchgang wird automatisch auf den Schnittwinkel **Optimiert**
umgeschaltet, weil das Schachbrettmuster ihn auf diesem Mäher braucht — mit einem festen Winkel mäht er
einen Durchgang und fährt zur Ladestation. Dein normales Muster wird wiederhergestellt, wenn der Durchlauf endet.

**Schnittwinkel der regulären Durchgänge** lässt die Nicht-Kreuz-Durchgänge einen festen Winkel verwenden, auch während du
kreuzschneidest, und **Jeden Durchgang in einem anderen Winkel mähen** fächert die Durchgänge *ausgehend von* deinem Winkel auf (nicht
von 0°). Dieses Kästchen ist nur dann nicht verfügbar, wenn es nichts gibt, wovon aus gedreht werden könnte — ein optimierter Winkel ohne
Kreuzschnitt-Durchgang.

## 🔄 Schnittwinkel-Versatz anpassen — nie zweimal dieselben Streifen legen 🧰

Neben **Mehrfach-Durchgang** im Tab „Karte“ findest du **Schnittwinkel-Versatz anpassen**. Schalte es ein,
und der Mäher **verschiebt seinen Schnittwinkel nach jedem abgeschlossenen Mähvorgang ein wenig**, sodass er nie
zweimal hintereinander in dieselbe Richtung mäht — das Ergebnis gleicht sich aus, und Spurrillen sind unwahrscheinlicher.

Es funktioniert **pro Zone, genau wie jede andere Schnitteinstellung**: **Wähle Zonen** auf der Karte, um es
nur für diese Zonen zu setzen, oder **wähle nichts aus**, um den **Standard für jede andere Zone** zu setzen. Eine Zone,
die du individuell eingestellt hast, gewinnt immer über den Standard.

- **Jeden Mähvorgang drehen um** — um wie viele Grad jeder Mähvorgang verschoben wird (**1–179°**). Der Winkel springt bei 180° um.
- Eine auf **Optimiert** gesetzte Zone dreht ausgehend von der Richtung, die der Mäher wählen würde, sodass sich sogar Zonen mit
  automatischem Winkel verändern.
- **Schachbrett**- und **Adaptives Zickzack**-Zonen bleiben unberührt — diese Muster wählen ihre eigene
  Richtung.
- **Drehung zurücksetzen** setzt jede betroffene Zone auf ihren ursprünglichen Winkel zurück; die Drehung läuft dann von dort weiter.

Es läuft **anstelle** eines Mehrfach-Durchgang-Aufholens, nicht zusätzlich dazu. Der **[Zeitplaner](Calendar-and-Scheduling-de)**
hat für wiederkehrende Mähvorgänge dieselbe Idee: **Den Schnittwinkel bei jedem Durchlauf drehen** lässt dich jetzt die Drehung
pro Durchlauf wählen (1–179°) statt fester 30°.

## Praktische Rezepte

**„Mein Gras ist mir über den Kopf gewachsen.“**
Mehrfach-Durchgang, 3 Durchgänge, Höhen stufenweise nach unten (z. B. hoch → mittel → deine normale Höhe), Haken bei
*Jeden Durchgang in einem anderen Winkel mähen*, Rand = *Nur letzter Durchgang*.

**„Ich will Streifen, die kein Muster in den Rasen fahren.“**
Schalte im Tab „Karte“ **Schnittwinkel-Versatz anpassen** ein und wähle, um wie viele Grad jeder Mähvorgang verschoben werden soll;
oder verwende für geplante Mähvorgänge im **[Zeitplaner](Calendar-and-Scheduling-de)** **Den Schnittwinkel bei jedem Durchlauf drehen**
mit der gewünschten Drehung.

**„Eine Zone ist grob, die andere ein Vorzeigestück.“**
Grobe Zone auswählen → höhere Schnitthöhe, Messer auf Power, breiterer Bahnabstand → Speichern. Nichts
auswählen → deine normalen Einstellungen als globalen Standard setzen → Speichern (auf Nachfrage **Individuelle behalten**
wählen). Beide Zonen mähen in einem Durchlauf, jede mit ihren eigenen Einstellungen.

**„Er skalpiert in Randnähe.“**
Probiere **Randverfolgung: Versatz** und weniger Randrunden, und prüfe die Schnitthöhe gezielt in dieser
Zone.

**„Das Schachbrettmuster ist nicht zu sehen.“**
Muster = **Schachbrett**, und setze einen **Kreuzschnittwinkel**, der sich deutlich vom Haupt-Schnittwinkel
unterscheidet (45–90° Abstand sieht am besten aus).


## In den Vorschauen erscheint ein Muster, das du nie ausgewählt hast?

Der Mäher behält seine Einstellungen, bis etwas sie überschreibt — ein Kreuzschnitt, den du vor langer Zeit
(im Toolkit oder in der offiziellen App) eingerichtet hast, kann also noch immer auf dem Mäher GESPEICHERT sein, obwohl nichts
im Toolkit ihn auswählt. Seit v1.51.1 zeigen die Vorschauen und das Musterfeld diesen gespeicherten
Zustand ehrlich an. Zum Zurücksetzen: alle Zonen abwählen, die Schnittparameter öffnen, **Zickzack** wählen,
**Speichern** — der Mäher wird neu beschrieben und jede Vorschau ist dauerhaft sauber.
