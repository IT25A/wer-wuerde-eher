# Wer würde eher?

Dieses Software Projekt setzt das altbekannte Partyspiel _"Wer würde eher"_ als Website um.
Es gibt 3 Spielmodi:

- Hotseat: Mehrere Leute spielen an einem Gerät
- Online: Spieler können einem Raum per Code beitreten und parallel für einander stimmen
- Nur Fragen: Es werden einem ausschließlich Fragen angezeit

Darüber hinaus gibt es ein einfaches _Content Management System_, welches einem erlaubt, die Datenbank einfach zu aktualisieren. Dieses erreicht man unter /cms

Eine bereits gehostete Instanz kann man sich [hier](https://wer-wuerde-eher.apps.it25a.de/) anschauen
<br>
<br>

# Technologien und Voraussetzungen
>*damit die Referenzen zu Dateien funktionieren muss die .md Datei im Projektordner liegen. Da die Abgabe keine Markdown Dateien unterstützt haben wir ihnen die Datei per Mail nochmal als .md geschickt. 
## Tech Stack

- Framework: SvelteKit
- Datenbank: SQLite
- Echtzeit-Kommunikation: Socket.io

## Benötigte Software:

- [NodeJS](https://nodejs.org/en/download) + node package manager (npm)
- [C++ Build Tools](https://learn.microsoft.com/de-de/cpp/build/vscpp-step-0-installation?view=msvc-170) (für betterSqlite 3)
<br>

<br>

# Quickstart

Nachdem die benötigte Software installiert wurde, kann das Projekt folgendermaßen gestartet werden:

```sh
# Zum installieren der Pakete:
npm install

#Zum starten des Entwicklungsservers:
npm run dev
```

<br>
<br>

# SvelteKit

SvelteKit ist ein Fullstack Framework, welches auf Svelte aufbaut. <br>
Svelte ist ein Frontend-Framework. Anders als bei React schreibt man Svelte-Code, welcher am Ende zu "normalem" Javascript, HTML und CSS kompiliert wird.\
Sveltekit ist ein Fullstack Framework, welches darauf ausgelegt ist, Svelte für's Frontend zu verwenden.

- [Svelte Dokumentation](https://svelte.dev/docs)
- [Sveltekit Dokumentation](https://svelte.dev/docs/kit/introduction)
<br>

# Projektstruktur

## Routing

In SvelteKit sind die einzelnen Seiten unter [src/routes](/src/routes/) zu finden. <br>
Eine Seite heißt in Svelte immer _+page.svelte_. Die Startseite liegt zum Beispiel unter [src/routes/+page.svelte](/src/routes/+page.svelte).<br>
Die Ordner Struktur in Routes gibt an, unter welchem Link die Unterseiten am Ende erreichbar sind.<br>
Beispiel: ~http://localhost:5173/cms liegt unter [src/routes/cms/+page.svelte](src/routes/cms/+page.svelte).<br>
<br>
_+layout.svelte_ werden auf alle Dateien, die im gleichen Ordner oder Unterordnern liegen angewandt.<br>
In diesem Projekt wurde dies nur genutzt, um das CSS zu laden und Icon+Title der Seite festzulegen. <br>
Der Name "Layout" ist etwas fehlleitend, weil damit deutlich mehr als nur das Layout von Unterseiten festgelegt werden kann.<br>
In der Layout Datei sollte alles liegen, was sich mehrere Seiten teilen. Das kann natürlich das Layout der Seite sein, aber auch gemeinsame Daten.<br>
Logik und Daten in Layout werden nämlich auch beim Wechsel der Seite beibehalten.<br>
<br>
Mehr zum Thema Routing in der [Svelte Dokumentation](https://svelte.dev/docs/kit/routing)

## Komponenten

In [/src/lib/components/](/src/lib/components/) liegen unsere Komponenten.<br>
Genau wie bei React sind Svelte-Komponenten wiederverwendbare, eigenständige Bausteine.<br>
Sie kapseln HTML, CSS und JavaScript in einer .svelte-Datei und können über Props Daten empfangen sowie über Events oder Callbacks mit anderen Komponenten kommunizieren.<br>
<br>
[Dokumentation](https://svelte.dev/docs/svelte/svelte#Component)

## Datenbank + APIs

Die SQLite Datenbank ist die .db Datei unter [/data/Fragen.db](/data/Fragen.db).<br>
Ein großer Vorteil daran ist, dass es sehr einfach ist Backups zu erstellen oder die Datenbank auszutauschen.<br>
Um mit dieser zu interagieren wird [better-sqlite3](https://www.npmjs.com/package/better-sqlite3) verwendet.<br>
Die APIs findet man unter [src/routes/api/](src/routes/api/). Das Routing funktioniert nicht nur für Svelte-Pages sondern auch für Server.<br>

### Content Management System

Zur einfacheren Pflege der Datenbank gibt es ein Content Management System. Hier können Fragen und Kategorien hinzugefügt, gelöscht und bearbeitet werden.<br>
In der aktuellen Version ist dieses nicht geschützt und ist absichtlich mit deployt. In einem realen Entwicklungskontext wäre dieses natürlich geschützt.

## Socket.io

Für den Online-Multiplayer wird [Socket.io](https://socket.io/docs/v4/) verwendet.<br>
Socket.io erlaubt Echtzeit Kommunikation von Geräten. Wir hatten uns sowohl Websockets, als auch Socket.io angeschaut.<br>
Letzlich haben wir uns für Socket.io entschieden, weil es viele Dinge Features, die man bei Websockets manuell implementieren muss, bereits mitliefert.<br>
Dazu gehören vor allem _Reconnection und User-Räume_.<br>
<br>
Das Herzstück bildet [socket-store.ts](src\lib\socket-store.ts)

## Styling

Ein großer Teil des Stylings ist in [shellshockTheme.css](src/lib/themes/shellshockTheme.css) festgelegt. <br>
Der Name kommt daher, dass zwischendrin überlegt wurde mehrere Themes bereitzustellen, wo wir uns aus Zeitgründen gegen entschieden haben.<br>
Der Rest des Stylings ist in den jeweiligen Pages und Komponenten in einem `<style>` Tag deklariert.<br>
Aus Lesbarkeitsgründen haben wir uns gegen Tailwind entschieden.

# Logik
## "nur Fragen" Modus
Dieser Modus ist recht simpel, [loadDeck()](src/routes/nurFragen/+page.svelte#17) ruft die API in [game/questions](src/routes/api/game/questions/+server.ts) auf und zeigt die Fragen als einfachen Text an.
## Hot Seat
Die [Hot Seat Seite](src\routes\hotseat\+page.svelte) ist in mehrere Komponenten aufgeteilt, welche die einzelnen Zustände darstellen.<br>
Die Logik des Hot Seats liegt in [game.svelte.ts](src\lib\game.svelte.ts).<br>
Sie nutzt die gleiche [API](src/routes/api/game/questions/+server.ts) wie der nur-Fragen Modus.

## Online Modus
Der Online Modus nutzt Socket.io und verwendet die gleiche [API](src/routes/api/categories/+server.ts) für die Fragen, wie die andern Modi.

### Client
Die [Online Seite](src/routes/online/+page.svelte) ist wie beim Hot Seat in Komponenten aufgeteilt, die die einzelnen Zustände anzeigen.

### Game-Server
Die Server Logik liegt unter [server/src](/server/src/).

- [socket.ts](server/src/socket.ts): Nimmt die Events der Clients entgegen, prüft sie und verteilt das Ergebnis an den Raum
- [room-store.ts](server/src/room-store.ts): Verwaltet die Räume mit Raum-Code, Spielern und Host
- [game-store.ts](server/src/game-store.ts): Enthält den Spielablauf mit Fragen, Stimmen und Runden
- [attach.ts](server/src/attach.ts): Hängt Socket.io an den HTTP-Server der Webseite
- [prod.ts](server/src/prod.ts): Startet die gebaute Webseite zusammen mit dem Game-Server

