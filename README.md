# Pling – a minha casa da língua portuguesa

**Pling** (*Português língua*) ist eine persönliche Lern-App für europäisches Portugiesisch. Sie ist für die Vorbereitung auf die Prüfung im Mai 2027 gebaut und für das Weiterlernen danach.

Die ganze App steckt in einer einzigen `index.html` und braucht keinen Build-Schritt. Die Daten liegen auf dem Server in einer Upstash-Redis-Datenbank. So ist der Lernstand auf allen Geräten und in allen Browsern gleich.

*Stand: 13.12.2026*

---

## Die fünf Bereiche

Die Bereiche stehen überall in derselben Reihenfolge: in den Reitern, in der Übersicht „Hoje“ und beim Durchüben.

| Bereich | Wozu | Übungsform | Rhythmus |
|---|---|---|---|
| **Calinadas** | Eigene wiederkehrende Fehler und falsche Freunde (Spanisch, Englisch, Deutsch) | Die falsche Version wird gezeigt, du schreibst die richtige. Danach erscheint ein Hinweis, woher der Fehler kommt bzw. worin die Falle liegt. | Caixas mit kurzen Abständen (1, 2, 4, 7, 14, 30 Tage), **mindestens 15 Karten pro Tag** |
| **Redação** | Vom Lehrer markierte Fehler aus eigenen Texten | Lückensatz („do teu texto“ oder „frase nova“) mit Hinweis. Fehlertyp und Regel erscheinen erst nach der Antwort. | **10–20 Sätze pro Tag**. Abstände nach Anzahl „richtig in Folge“: 1, 3, 7, 14, 30, 60 Tage |
| **Vocabulário** | Wortschatz Deutsch → Portugiesisch | Die deutsche Bedeutung wird gezeigt, du schreibst das portugiesische Wort. | Caixas 1, 3, 7, 14, 30, 60 Tage |
| **Pronúncia** | Aussprache durch lautes Lesen | Text lesen, dann „Revelar“: Die Ausspracheregeln werden automatisch farbig markiert. | **2 Texte pro Tag**, reihum (die am längsten nicht gelesenen zuerst) |
| **Expressões** | Wendungen und ihre Umschreibungen | Abwechselnd in beide Richtungen (Umschreibung → Wendung und umgekehrt), mit Beispielsatz | Caixas 1, 3, 7, 14, 30, 60 Tage |

Dazu kommt die tägliche **Produção livre**: eine freie Frage zum Sprechen oder Schreiben (siehe unten).

### Tageslimit: höchstens 55 Karten pro Tag
Calinadas, Redação, Vocabulário und Expressões bekommen zusammen **höchstens 55 Karten bzw. Sätze pro Tag**. Pronúncia hat ein eigenes Tagesziel und zählt nicht mit. Das schafft Zeit für die freie Produktion.

So verteilt die App die 55 Plätze:
1. Jeder Bereich bekommt mindestens 5 fällige Einträge, sofern dort so viele fällig sind.
2. Danach geht es nach Dringlichkeit. Zuerst kommen Caixa 1–2 (in Redação: neue Sätze und solche, die höchstens einmal in Folge richtig waren), am stärksten überfällige zuerst. 20 % der freien Plätze bleiben für Caixa 3–6 reserviert, damit nichts ewig liegen bleibt.
3. Ist dann noch Platz, wird aufgefüllt: Calinadas bis 15 Karten, Redação bis 10 Sätze.

Weitere Regeln:
- Fällige Einträge, die heute keinen Platz bekommen, erscheinen in der Übersicht als „+N adiadas“.
- Hat ein Bereich sein Kontingent erfüllt, steht dort „Esta área já fez a sua parte de hoje“. Mit „Praticar mais“ kannst du trotzdem weiterüben.
- Wer mit Filtern übt (Suche, Kategorie, Caixa) oder „Só as devidas“ ausschaltet, übt ohne Limit.

### Gemeinsame Regeln beim Üben
- **Leitner-System (6 Caixas):** Bei richtiger Antwort geht die Karte eine Caixa höher und kommt später wieder. Bei falscher Antwort geht sie zurück in Caixa 1.
- **Nur der erste Versuch zählt.** Falsch beantwortete Karten kommen einmal am Ende der Runde wieder (in Vocabulário, Calinadas, Redação und Expressões). Ist die Antwort dann richtig, kommt die Karte am nächsten Tag wieder.
- **„Só as devidas“** ist der Standard: Geübt werden nur fällige Karten. Ist der Schalter aus, übst du, ohne dass sich die Caixa ändert.
- **Strenge Antwortprüfung:** Akzente, Bindestriche und Kommas zählen, ebenso die Groß- und Kleinschreibung (außer beim ersten Buchstaben). Zusätzliche Leerzeichen, Punkte, „…“ und Klammern zählen nicht. Bei Formen wie „moderado/a“ gilt auch die o-Form.
- **Akzentleiste** (ã õ á à â é ê í ó ô ú ç, mit ⇧) und Eingabe ohne Autokorrektur, damit es auf dem Handy bequem geht.

---

## Produção livre

Pro Tag eine kurze Frage aus den Themen des Unterrichts, die du ohne Vorbereitung beantwortest. Ziel ist, frei zu sprechen und zu schreiben und dabei Gelerntes spontan zu benutzen.

- **Die App gibt den Modus vor.** Jede Frage ist entweder zum Sprechen (🎙 Falar) oder zum Schreiben (✍️ Escrever).
- **3 Minuten Timer**, den du jederzeit stoppen kannst.
  - **Falar:** Der Timer startet sofort. Mit „Terminar“ oder wenn die Zeit abgelaufen ist, wird die Übung gespeichert.
  - **Escrever:** Der Timer startet mit dem ersten Buchstaben. Speichern geht ab 15 Wörtern, und auch nach Ablauf der Zeit darfst du den Satz zu Ende schreiben.
- **Jede Frage kommt nur einmal.** Erst wenn alle dran waren, kommen die am längsten nicht gestellten wieder. „Outra pergunta“ überspringt eine Frage, ohne sie zu verbrauchen.
- **Gehört zum Tag.** Die Karte „Produção livre“ steht unter den Kreisen der Übersicht. Sie zeigt, ob die Frage heute schon erledigt ist, an wie vielen Tagen der Woche du geübt hast und wie viele neue Fragen noch da sind. Ist sonst alles erledigt, führen der große Knopf und am Rundenende „Seguinte“ zur Frage. „Tudo feito por hoje“ erscheint erst, wenn auch die Frage erledigt ist. Mit „Mais uma“ kannst du weitere Fragen machen.
- **Die Fragen kommen aus dem Unterricht.** Die App bringt 86 Fragen zu 10 Themen mit. Weitere kannst du direkt im Fenster über „+ Adicionar perguntas“ importieren (Format siehe unten). Die Fragen mischen Erzählen, Meinung, Argumentieren, Abwägen und Hypothesen.
- Die Produção livre zählt nicht zum Tageslimit der Karten.

---

## Bedienung

### Startseite „Hoje“
Die Startseite zeigt den Schriftzug, die Übersicht „Hoje“ mit der Karte Produção livre und darunter dezent Export und Sicherungen.

- **Ein Kreis pro Bereich** zeigt, was heute noch offen ist. Ein Tipp auf den Kreis öffnet den Bereich.
- **„Começar a praticar“** startet beim ersten Bereich, in dem noch etwas offen ist. Am Rundenende führt **„Seguinte“** zum nächsten Bereich und ganz am Schluss zur Produção livre.

### Im Bereich
- Großer Knopf **Praticar** mit dem Tagesstand, z. B. „12 hoje · 30 devidas“ oder „1 ronda hoje · 20 frases“.
- **Filtros:** Suche, Kategorie, Caixa, „Só as devidas“.
- **+:** Adicionar / Importar.
- **„Ocultar tradução“** (Vocabulário) blendet die Übersetzung in der Liste aus.
- Einträge lassen sich mit ✎ bearbeiten und mit ✕ löschen.

### Fokus-Modus
Beim Üben verschwindet alles außer der Übungskarte und einer schmalen Leiste mit Bereich, Fortschritt und ✕. Am Rundenende zeigt „Ainda hoje“, was in den anderen Bereichen noch offen ist. Zurück kommst du über:
- ✕
- „Terminar“
- „‹ Hoje“
- einen Tipp auf den Schriftzug
- die Zurück-Taste des Handys

---

## Importformate

Jede Zeile ist ein Eintrag, die Felder werden durch `|` getrennt. Einträge, die es schon gibt, überspringt der Import automatisch.

**Vocabulário**
```
português | alemão | categoria
o capacete | der Helm | Dia a dia e viagens · Tema
```
Kategorien folgen dem Muster `Thema · Gruppe`. Die Gruppen heißen Tema, Texto und Função, z. B. `Formal · Texto` oder `Descrever dados · Função`.

**Calinadas**
```
versão correta | versão errada | origem / armadilha | categoria
nem sempre respeitam | não sempre respeitam | nicht immer = nem sempre; esp. no siempre | Interferências · Espanhol
```

**Redação:** Genau eine Lücke steht in `[ ]`. Bleibt das letzte Feld leer, gilt der Satz als „frase nova“.
```
frase com [resposta] | pista | tipo de erro | regra | o que escreveste
As trotinetes são mais [fáceis] de estacionar. | fácil | Concordância | O adjetivo concorda com o substantivo. | são mais fácil
```

**Pronúncia:** Die Aussprachemarkierung entsteht automatisch.
```
texto | tema (opcional)
```

**Expressões:** Entweder als Blöcke wie in Notizen (Wendung – Umschreibung, darunter der Beispielsatz, Leerzeile zwischen den Blöcken) …
```
tapar o sol com a peneira – negar uma evidência
Já não podemos tapar o sol com a peneira.
```
… oder als Zeilen:
```
expressão | sinónimo | exemplo | tema
```

**Produção livre:** Eine Zeile mit `#` leitet ein Thema ein. Darunter steht pro Frage `F |` (falar) oder `E |` (escrever).
```
# Teletrabalho e trabalho híbrido
F | Prefere trabalhar em casa ou no escritório? Porquê?
E | Se o teletrabalho acabar na sua empresa em janeiro, o que fará?
```

---

## Aussprachemarkierung (Pronúncia)

Vier Regeln lassen sich mechanisch zuverlässig erkennen und werden automatisch farbig markiert:

| Markierung | Regel |
|---|---|
| **[u]** | unbetontes -o am Wortende |
| **[i]** | „e“ als Bindewort und die Folge „ea“ |
| **[z]** | -s/-z am Wortende vor einem Vokal (Bindung) |
| **[ʒ]/[ʃ]** | -s/-z am Wortende vor einem Konsonanten oder vor einer Pause |

Bewusst nicht markiert werden Fälle, die vom einzelnen Wort abhängen und sich nicht zuverlässig mechanisch bestimmen lassen:
- offene und geschlossene Vokale
- Reduktion am Wortanfang
- Wegfall von -e
- Verschmelzung von O+O
- abgeschwächtes b/d/g (Lenition)

---

## Daten, Export und Sicherheit

- **Export:** „⬇ Exportar (Excel)“ erzeugt `pling-export-JJJJ-MM-TT.xlsx` mit einem Blatt pro Bereich (außer Pronúncia). Lädt die Excel-Bibliothek nicht, gibt es ersatzweise eine CSV-Datei.
- **Cópias de segurança:**
  - Beim Start legt die App automatisch eine Sicherung an, höchstens einmal pro Tag und zusätzlich bei jeder neuen Version der App.
  - Es gibt 7 Plätze, die reihum überschrieben werden.
  - „Restaurar“ sichert vorher den aktuellen Stand, ein Wiederherstellen lässt sich also rückgängig machen.
  - Nicht in den Sicherungen enthalten sind die Daten der Produção livre (`livre:log`, `livre:questions`) und der Tageszähler `plan:today`.
- **Schutz beim Laden:** Schlägt das Laden fehl (Netzwerk, Server, Passwort), wird nichts gespeichert, überschrieben oder neu angelegt. Nur wenn ein Schlüssel wirklich noch nicht existiert, wird der Startbestand angelegt.
- **Einmalige Datenumstellungen** (Kategorien, Zusammenführung von Bereichen) laufen genau einmal und erst nach der automatischen Sicherung.

---

## Technik

```
index.html      komplette App: HTML, CSS und JavaScript in einer Datei, ohne Build-Schritt
api/vocab.js    Vercel Serverless Function: liest und schreibt Schlüssel in Upstash Redis
README.md
```

- **Hosting:** Vercel. Jedes Hochladen der `index.html` auf GitHub löst automatisch ein neues Deployment aus.
- **Datenbank:** Upstash Redis über die REST-API.

  | Schlüssel | Inhalt |
  |---|---|
  | `vocab:entries`, `vocab:meta` | Vocabulário |
  | `erros:entries`, `erros:meta` | Calinadas |
  | `redacao:entries`, `redacao:meta` | Redação |
  | `aud:entries`, `aud:meta` | Pronúncia |
  | `expr2:entries`, `expr2:meta` | Expressões |
  | `livre:log` | Produção livre: Übungen (die letzten 300) |
  | `livre:questions` | Produção livre: importierte Fragen |
  | `plan:today` | Tageszähler (Pronúncia) |
  | `backup:*` | automatische Sicherungen |

  Die alten Schlüssel `ff:*` und `expr:*` bleiben unverändert erhalten.
- **Umgebungsvariablen in Vercel:**
  - `KV_REST_API_URL` und `KV_REST_API_TOKEN` (Upstash, als *Sensitive* speichern)
  - das App-Passwort (den Namen der Variable siehe `api/vocab.js`)

  Nach jeder Änderung an den Variablen ist ein **Redeploy** nötig. Ohne Redeploy meldet die App „Erro ao contactar a base de dados“, speichert dabei aber nichts.
- **Passwort:** Die App fragt einmal pro Gerät bzw. Adresse danach und merkt es sich im Browser. Es ist auf allen Geräten dasselbe.
- **Zeilenenden:** Die `index.html` hat Windows-Zeilenenden (CRLF). Beim Bearbeiten beibehalten, sonst zeigt GitHub jede Zeile als geändert.
- **Datumslogik:** Alle Termine richten sich nach dem lokalen Kalenderdatum (getestet mit den Zeitzonen Lissabon und Berlin).
- **Bekannter Altfehler:** Die Datei beginnt mit einem doppelten `<head>`. Deshalb greifen der Google-Fonts-Import und der CSS-Reset nicht. Das ist bewusst noch nicht korrigiert, weil eine Korrektur das freigegebene Aussehen verändern würde.

### Vor jeder neuen Version
Jede neue `index.html` wird vor dem Hochladen in einer Simulation geprüft (jsdom, mehrere Tage, mehrere Starts, wenn möglich mit echten Exportdaten). Geprüft wird:
- Gehen Daten verloren?
- Bleiben die anderen Bereiche unverändert?
- Wird bei Netzwerk- oder Lesefehlern wirklich nichts geschrieben?

Dazu kommt ein Test im Browser bei Handybreite (320 und 390 px).

---

## Lizenz und Nutzung

Privates Lernprojekt für den persönlichen Gebrauch. Die App ist für eine einzelne Nutzerin gebaut: ein gemeinsames Passwort, keine Benutzerkonten. Sie ist nicht als öffentlicher Dienst gedacht.
