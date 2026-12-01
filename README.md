# Pling – a minha casa da língua portuguesa

**Pling** (*Português língua*) ist eine persönliche Lern-App für europäisches Portugiesisch, gebaut zur Vorbereitung auf die DEPLE-Prüfung (Mai 2027) und für das langfristige Weiterlernen danach.

Die App besteht aus einer einzigen `index.html` ohne Build-Schritt. Die Daten liegen serverseitig in einer Upstash-Redis-Datenbank, damit der Lernstand auf allen Geräten und in allen Browsern gleich ist.

---

## Die fünf Bereiche

Die Bereiche stehen überall in derselben Reihenfolge: in den Reitern, in der Übersicht „Hoje“ und beim Durchüben.

| Bereich | Wozu | Übungsform | Rhythmus |
|---|---|---|---|
| **Calinadas** | Eigene wiederkehrende Fehler und falsche Freunde (Spanisch, Englisch, Deutsch) | Falsche Version wird gezeigt, die richtige wird geschrieben. Danach erscheint der Hinweis zur Herkunft bzw. zur Falle. | Caixas mit kurzen Abständen (1, 2, 4, 7, 14, 30 Tage), **mindestens 15 Karten pro Tag** |
| **Redação** | Vom Lehrer markierte Fehler aus eigenen Texten | Lückensatz („do teu texto“ oder „frase nova“) mit Hinweis. Fehlertyp und Regel erscheinen erst nach der Antwort. | **10–20 Sätze pro Tag**, Abstände 1, 3, 7, 14, 30, 60 Tage nach „richtig in Folge“ |
| **Vocabulário** | Wortschatz Deutsch → Portugiesisch | Deutsche Bedeutung wird gezeigt, das portugiesische Wort wird geschrieben | Caixas 1, 3, 7, 14, 30, 60 Tage |
| **Pronúncia** | Aussprache laut lesen | Text lesen, dann „Revelar“: automatische farbige Markierung der Ausspracheregeln | **2 Texte pro Tag**, reihum (am längsten nicht gelesene zuerst) |
| **Expressões** | Wendungen und ihre Umschreibungen | Beide Richtungen abwechselnd (Umschreibung → Wendung und umgekehrt), mit Beispielsatz | Caixas 1, 3, 7, 14, 30, 60 Tage |

### Gemeinsame Regeln beim Üben
- **Leitner-System (6 Caixas):** Richtig → eine Caixa höher, längerer Abstand. Falsch → zurück in Caixa 1.
- **Nur der erste Versuch zählt.** Falsch beantwortete Karten kommen einmal am Ende der Runde wieder (Vocabulário, Calinadas, Redação, Expressões). Ist die Antwort dann richtig, kommt die Karte morgen wieder.
- **„Só as devidas“** (Standard): Geübt werden nur fällige Karten. Ist der Schalter aus, wird trainiert, ohne die Caixa zu ändern.
- **Strenge Antwortprüfung:** Akzente, Bindestriche, Kommas und die Groß-/Kleinschreibung (außer beim ersten Buchstaben) zählen. Zusätzliche Leerzeichen, Punkte, „…“ und Klammern zählen nicht. Bei „moderado/a“ gilt auch die o-Form.
- **Akzentleiste** (ã õ á à â é ê í ó ô ú ç, mit ⇧) und Eingabe ohne Autokorrektur, damit es auf dem Handy bequem geht.

---

## Bedienung

### Startseite „Hoje“
Die Startseite zeigt nur den Schriftzug, die Übersicht „Hoje“ und darunter dezent Export und Sicherungen.

- **Ein Kreis pro Bereich** mit dem, was heute noch offen ist. Ein Tipp auf den Kreis öffnet den Bereich.
- **„Começar a praticar“** startet beim ersten Bereich mit offenen Aufgaben. Am Rundenende führt **„Seguinte“** zum nächsten Bereich.

### Im Bereich
- Großer Knopf **Praticar** mit dem Tagesstand, z. B. „15 devidas hoje“, „5 devidas + 10 extra hoje“ oder „1 ronda hoje · 20 frases“.
- **Filtros:** Suche, Kategorie, Caixa, „Só as devidas“.
- **+:** Adicionar / Importar.
- **„Ocultar tradução“** (Vocabulário) blendet die Übersetzung in der Liste aus.
- Einträge lassen sich mit ✎ bearbeiten und mit ✕ löschen.

### Fokus-Modus
Beim Üben verschwindet alles außer der Übungskarte und einer schmalen Leiste mit Bereich, Fortschritt und ✕. Zurück geht es mit ✕, „Terminar“, „‹ Hoje“, einem Tipp auf den Schriftzug oder der Zurück-Taste des Handys.

---

## Importformate

Jede Zeile ist ein Eintrag, die Felder werden durch `|` getrennt. Einträge, die es schon gibt, überspringt der Import automatisch.

**Vocabulário**
```
português | alemão | categoria
o capacete | der Helm | Dia a dia e viagens · Tema
```
Kategorien folgen dem Muster `Thema · Gruppe` mit den Gruppen Tema, Texto und Função, z. B. `Formal · Texto` oder `Descrever dados · Função`.

**Calinadas**
```
versão correta | versão errada | origem / armadilha | categoria
nem sempre respeitam | não sempre respeitam | nicht immer = nem sempre; esp. no siempre | Interferências · Espanhol
```

**Redação**: genau eine Lücke in `[ ]`. Bleibt das letzte Feld leer, gilt der Satz als „frase nova“.
```
frase com [resposta] | pista | tipo de erro | regra | o que escreveste
As trotinetes são mais [fáceis] de estacionar. | fácil | Concordância | O adjetivo concorda com o substantivo. | são mais fácil
```

**Pronúncia**: Die Aussprachemarkierung entsteht automatisch.
```
texto | tema (opcional)
```

**Expressões**: entweder Blöcke wie in Notizen (Wendung – Umschreibung, darunter der Beispielsatz, Leerzeile dazwischen) …
```
tapar o sol com a peneira – negar uma evidência
Já não podemos tapar o sol com a peneira.
```
… oder Zeilen:
```
expressão | sinónimo | exemplo | tema
```

---

## Aussprachemarkierung (Pronúncia)

Vier mechanisch zuverlässige Regeln werden automatisch farbig markiert:

| Markierung | Regel |
|---|---|
| **[u]** | unbetontes -o am Wortende |
| **[i]** | „e“ als Bindewort und die Folge „ea“ |
| **[z]** | -s/-z am Wortende vor einem Vokal (Bindung) |
| **[ʒ]/[ʃ]** | -s/-z am Wortende vor einem Konsonanten oder vor einer Pause |

Bewusst nicht markiert werden lexikalische Fälle, die sich nicht zuverlässig mechanisch bestimmen lassen: offene/geschlossene Vokale, Reduktion am Wortanfang, Elision von -e, O+O-Verschmelzung und b/d/g-Lenition.

---

## Daten, Export und Sicherheit

- **Export:** „⬇ Exportar (Excel)“ erzeugt `pling-export-JJJJ-MM-TT.xlsx` mit je einem Blatt pro Bereich (außer Pronúncia). Lädt die Excel-Bibliothek nicht, gibt es ersatzweise eine CSV-Datei.
- **Cópias de segurança:** Beim Start wird automatisch eine Sicherung angelegt, höchstens einmal pro Tag und zusätzlich bei jeder neuen Version der App. Es gibt 7 rotierende Plätze. „Restaurar“ sichert vorher den aktuellen Stand, ein Wiederherstellen lässt sich also rückgängig machen.
- **Datenschutz beim Laden:** Schlägt das Laden fehl (Netzwerk, Server, Passwort), wird nichts gespeichert, überschrieben oder neu angelegt. Nur wenn ein Schlüssel wirklich noch nicht existiert, wird der Startbestand angelegt.
- **Einmalige Datenumstellungen** (Kategorien, Zusammenführung von Bereichen) laufen genau einmal und erst nach der automatischen Sicherung.

---

## Technik

```
index.html      komplette App: HTML, CSS und JavaScript in einer Datei, ohne Build-Schritt
api/vocab.js    Vercel Serverless Function: liest und schreibt Schlüssel in Upstash Redis
README.md
```

- **Hosting:** Vercel. Jeder Push bzw. jedes Hochladen der `index.html` auf GitHub löst ein automatisches Deployment aus.
- **Datenbank:** Upstash Redis über die REST-API. Pro Bereich gibt es zwei Schlüssel: `vocab:*`, `erros:*` (Calinadas), `redacao:*`, `aud:*` (Pronúncia), `expr2:*` (Expressões). Dazu kommen `plan:today` (Tageszähler) und `backup:*`.
- **Umgebungsvariablen in Vercel:**
  - `KV_REST_API_URL` und `KV_REST_API_TOKEN` (Upstash, als *Sensitive* speichern)
  - das App-Passwort (Name siehe `api/vocab.js`)

  Nach einer Änderung an den Variablen ist ein **Redeploy** nötig. Ohne Redeploy meldet die App „Erro ao contactar a base de dados“, speichert dabei aber nichts.
- **Passwort:** Die App fragt einmal pro Gerät bzw. Adresse danach und merkt es sich im Browser. Es ist auf allen Geräten dasselbe.
- **Zeilenenden:** Die `index.html` hat Windows-Zeilenenden (CRLF). Beim Bearbeiten beibehalten, sonst zeigt GitHub jede Zeile als geändert.
- **Datumslogik:** Alle Termine richten sich nach dem lokalen Kalenderdatum (getestet für die Zeitzonen Lissabon und Berlin).
- **Bekannter Altfehler:** Die Datei beginnt mit einem doppelten `<head>`. Deshalb greifen der Google-Fonts-Import und der CSS-Reset nicht. Das ist bewusst noch nicht korrigiert, weil eine Korrektur das freigegebene Aussehen verändert.

### Vor jeder neuen Version
Jede neue `index.html` wird vor dem Hochladen in einer Simulation (jsdom, mehrere Tage, mehrere Starts) mit echten Exportdaten geprüft:
- Gehen Daten verloren?
- Bleiben die anderen Bereiche unverändert?
- Wird bei Netzwerkfehlern wirklich nichts geschrieben?

Dazu kommt ein Durchklicken im Browser bei Handybreite (320/390 px).

---

## Lizenz und Nutzung

Privates Lernprojekt für den persönlichen Gebrauch. Die App ist für eine einzelne Nutzerin gebaut: ein gemeinsames Passwort, keine Benutzerkonten. Sie ist nicht als öffentlicher Dienst gedacht.
