Raphael Molterer & David Weber 

Schuljahr 2026/2027

ITP
# Teamarbeit: Aufgabenpaket GIT
(Wir haben dauerhaft auf Davids GitHub Profil gearbeitet und auf meinem Laptop dokumentiert damit wir nicht dauerhaft hin und her schicken müssen, wir haben uns jedoch bei den Aufgaben abgewechselt, einmal hab ich auf Davids Profil gearbeitet und er auf meinem Mac dokumentiert und andersrum)

## Aufgabe 1: Introduction to GitHub 
Link: https://github.com/David-Weber1/skills-introduction-to-github

Dokumentiert: Raphael Molterer, Führt aus: David Weber
### Ziel:
Das Ziel ist es das wir (user) GitHub kennenlernen und lernen wie man die Basics (commit, Branch, Pull Request) lernt. Das lernen mit Branches steht hier im Fokus (was wichtig ist wenn mehrere Leute am gleichen Projekt arbeiten)
### Aufgaben:
1. Branch erstellen
2. File commit
3. Open Pull Request
4. Merge Pull Request

#### 1. Branch erstellen
1. Das vorgegebene Repo kopieren (Damit man die vorgegebenen Files hat)
2. In einem neuen Browser Fenster das Repo öffnen
3. Auf den Branch main drücken und dann den Namen des neuen Branches (my-first-branch) schreiben (Danach Branch erstellen drücken)
4. Branches können gewechselt werden über das Dropdown-Menü wo gerade der Branch erstellt wurde

#### 2. Commit File
1. Auf den Knopf neben <> Code Button drücken und Create a New File (File erstellen)
2. Dann in diesem Menü seinen Text schreiben (Welcome to my GitHub profile!) 
3. File oben einen Namen geben (PROFILE.md) 
4. Sich eine gute Commit Message ausdenken (Damit man gut versteht was sich geändert hat)


#### 3. Open Pull Request
1. Auf den Knopf Compare & Pull Request drücken
2. Einen Title (Add my first file) dazu schreiben
3. Eine verständliche Nachricht (I have created a new Branch, created a file, and made a commit!) dazu schreiben und eine Message schreiben (I have created a new branch, created a file, and made a commit!)
4. Auf Create Pull Request drücken

#### 4. Merge your Pull Request
1. Im Fenster auf Merge Pull Request drücken
2. Auf Confirm Merge drücken
3. Branch löschen

### Wichtigsten Begriffe:
- Branch: unabhängige Arbeitskopie eines Projekts
- Commit: Speicherpunkt
- Pull Request: Übernahme von Branch zu main

### Done Message:
![Congratulation Message One](img/FirstDone.jpeg)

## Aufgabe 2: Communicate using Markdown
Link: https://github.com/David-Weber1/skills-communicate-using-markdown/

Dokumentiert: David Weber, Führt aus: Raphael Molterer
### Ziel:

Man versteht wie Markdowns funktionieren und die Basics von Markdown verstehen (Images, header, code, liste (und die verschiedenen Arten, ordered unordered))

### Aufgaben: 
1. Add headers
2. Make a task list
3. Add a code example
4. Add an image
5. Merge your pull request

#### 1. Add Headers
1. Neues Repo kopieren
2. Ein neuen Branch (start-blog) erstellen
3. Neue File erstellen (day-1.md)
4. Eine h1 sehr große Überschrift (# Daily learning) und 2 h2 mittelgroße Überschriften (## Morning Planning ## Review) schreiben
5. Neben Edit auf Preview drücken und man sieht wie es als File aussieht und nicht als Code
6. Wir Commiten auf den Branch

#### 2. Make a list
1. day-1.md bearbeiten (öffnen und auf bearbeiten drücken)
2. Unter der ersten h2 Überschrift eine Checkliste (zB. - [ ] Check out the [github blog](https://github.blog/) for topic ideas.) erstellen
3. Commiten

#### 3. Add a code example
1. day-1.md öffnen und bearbeiten
2. unter der zweiten h2 den vorgegebenen Code einfügen (```bash ffmpeg -i input.mp4 -vf "negate,hue=h=180,eq=contrast=1.2:saturation=1.1" output.mp4```)
3. Commiten

#### 4. Add an Image
1. day-1.md öffnen und bearbeiten
2. Ein Bild mit img tag einfügen wie bei HTML
3. Commiten

#### 5. Merge Your Pull Request
1. Auf Compare & Pull Request drücken
2. Titel und description schreiben
3. Create Pull Request drücken und Branch löschen

### Done Message:
![Congratulation Message Two](img/SecondDone.jpeg)

## Aufgabe 3: Introduction to Git
### Ziel:
Basics von Git lernen, wie man Git verwendet und was man mit Git machen kann und CodeSpace in GitHub lernen

--- Abbildung Git Workflow ---
### Aufgaben:
1. Codespace & Git in CLI
2. Create Your First Repository

### Wichtige Git-Befehle:
- git init: Startet ein neues Git-Repository im Ordner um Versionisierung einzuschalten
- git add: Legt Änderungen in die Staging Area (Siehe Abbildung)
- git commit: Speichert Veränderungen dauerhaft im Projektverlauf (mit -m "Text" eine Message dazu schreiben)
- git status: Zeigt welche Dateien geändert wurden
- git checkout: Wechselt auf einen anderen Branch oder früheren Stand

#### 1. Codespace & Git in CLI
1. Neuen Codespace erstellen (Mit button in Anleitung)
2. Man sieht vsc mit ein paar vorgefertigten Files
3. Bei Show Preview sieht man dann die Website (es ist Tetris) und man kann es testen
4. Im VSC Browser Fenster im Terminal: git --version eingeben (es ist Version 2.51.1)
5. Im Terminal: git --help (Befehle zu git werden angezeigt)
6. Im Terminal: git config --global user.name "David Weber" eingeben (Vorname Nachname) (Hat den Namen gesetzt, Davids Name weil wir es auf seinen Laptop gemacht haben)
7. Im Terminal: git config --global user.email "d.weber@students.htl-leonding.ac.at" (Email) (Setzt die Email)
8. Im Terminal: git config --global --list (Gibt alles aus was man davor gesetzt hat + aktueller Pfad)

#### 2. Create Your First Repository
##### Projekt Repository mit CLI initialisieren
1. cd /workspace/stack-overflown und dann git init
2. git status (Das was noch nicht commited wurde steht da) eingeben
3. Alle Files adden (index.html, index.js, style.css, pattern.js)
4. den ganzen src ordner adden (git add src/*)
5. git status (Man sieht die gerade geaddeten files)
6. git commit -m (m für message) "Initial commit" (Commited Veränderungen)
7. git status (Keine Files werden mehr gezeigt weil alle schon commited wurden)
##### Work on a File using VSC
8. In den obersten Ordner dann auf neue File erstellen (Papier mit + Symbol und diese File README.md nennen)
9. File öffnen und den Text in der Vorgabe einfügen: Organize the falling blocks into the current debug pattern before the stack overflows!
10. Auf das Zweig Symbol links drücken, eine Message von der Angabe einfügen (Start game documentation und commit
11. Den Text der Angabe in die File einfügen und mit der vorgegebenen Message wieder commiten
