# ToDo und Antworten auf die Fragen aus der Angabe

ToDo App für Übung 4 in Software Engineering

# Szenario 1: Ein neues Projekt erstellen
### Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?
Das Working Directory ist der lokale Projektordner auf dem Computer, in dem Dateien aktiv erstellt, bearbeitet oder gelöscht werden. Die Staging Area dient als Zwischenspeicher, in dem Änderungen gesammelt werden, die für den nächsten Commit vorgesehen sind. Das Repository (.git) ist die "Datenbank" von Git, in der alle bisherigen Commits dauerhaft abgelegt werden.

### Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?
Durch git add kann man steuern, welche Änderungen in den nächsten commit einfließen sollen. Wenn man gleichzeitig an mehreren verschiedenen Aufgaben gearbeitet hat, verhindert dieser Zwischenschritt, dass unfertige oder thematisch unpassende Änderungen mitgespeichert werden. Stattdessen können zusammengehörige Anpassungen ausgewählt und als saubere Einheiten committet werden.


### Welche Informationen werden in einem Commit gespeichert?
Einen vollständigen Schnappschuss des aktuellen Projektzustands aus der Staging Area + Metadaten. Die Metadaten bestehen unter Anderem aus einer Prüfsumme, Name und E-Mail des Autors, Zeitstempel, Commit Nachricht und ein Verweis auf den vorherigen Commit.

# Szenario 2: Änderungen nachvollziehen
### Was zeigt git diff an?
git diff vergleicht das aktuelle Working Directory mit der Staging Area bzw. dem letzen Commit, falls es nichts in der staging Area gibt. Es zeigt auch zeilenweise Änderungen an, die seitdem an bereits versionierten Dateien vorgenommen, aber noch nicht für den nächsten Commit vorgemerkt wurden.

### Worin unterscheiden sich git diff und git diff --staged?
git diff zeigt ausschließlich die noch nicht vorgemerkten Änderungen im Working Directory.
git diff --staged vergleicht den Inhalt der staging Area mit dem letzten Commit.

### Warum sind aussagekräftige Commit-Nachrichten wichtig?
Commit Nachrichten fassen Codeänderungen zusammen, ohne dass man jede einzelne Code-Änderung mühsam manuell durchlesen muss. Sie erklären wieso und wie eine Anpassung gemacht wurde, was Debugging und Code-Reviews erleichtert.

# Szenario 3: Einen Fehler rückgängig machen
### Was ist der Unterschied zwischen git restore und git restore --staged?
git restore bringt geänderten Dateien im Working Directory auf den Stand des letzten Commits.
git restore --staged entfernt Dateien aus der staging Area, ohne die Änderungen an der Datei selbst rückgängig zu machen.

### Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?
Alle lokalen, noch nicht committeten Änderungen seit dem letzen git add oder git commit

# Szenario 4: Ein neues Feature entwickeln (Branching)
### Warum verwendet man Branches?
Branches werden verwendet, um die Entwicklungsarbeit an neuen Funktionen, Fehlerbehebungen oder Experimenten vom stabilen Hauptprojekt zu isolieren. Dadurch entsteht eine parallele Arbeitslinie, in der frei Änderungen vorgenommen und committet werden können, ohne die bestehende und funktionierende Codebasis zu gefährden.

### Was passiert mit den Dateien beim Wechsel zwischen Branches?
Beim Wechsel auf einen anderen Branch passt git den Inhalt der Dateien im Working Directory automatisch so an, dass sie dem Stand des letzten Commits auf dem Ziel-Branch enstprechen. Dateien, die nur auf dme neuen Branch existieren, erscheinen im Ordner, während Änderungen, die ausschließlich auf dem vorherigen Branch committet wurden, vorübergehend aus dem Arbeitsverzeichnis verschwinden.

### Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?

Die Entwicklung in eigenen Branches sorgt dafür, dass der Hauptbranch jederzeit sauber, fehlerfrei und lauffähig bleibt, während unfertiger oder experimenteller Code sicher im Feature-Branch getestet werden kann. Zudem ermöglicht dieses Vorgehen im Team, dass mehrere Personen gleichzeitig und unabhängig voneinander an unterschiedlichen Features arbeiten können, ohne sich gegenseitig zu behindern.

# Szenario 5: Das neue Feature integrieren (Merge)

### Was passiert bei einem Merge? 
Bei einem Merge werden die Änderungen eines anderen Entwicklungszweigs (z. B. feature-priorities) in den aktuell ausgecheckten Ziel-Branch (z. B. main) integriert. Git vergleicht dazu die beiden Entwicklungslinien ab ihrem letzten gemeinsamen Vorfahren (Base-Commit) und führt die vorgenommenen Anpassungen zusammen, sodass der Ziel-Branch anschließend sowohl seine eigenen als auch alle neuen Commits des Feature-Branches enthält.

### Was versteht man unter einem Fast-Forward-Merge?
Ein Fast-Forward-Merge tritt auf, wenn auf dem Ziel-Branch (main) seit dem Abzweigen des Feature-Branches keine neuen Commits erstellt wurden und somit eine direkte, lineare Verbindung zwischen beiden Branches besteht. In diesem Fall muss Git keinen eigenen Merge-Commit erzeugen, sondern verschiebt den Zeiger des Ziel-Branches einfach direkt nach vorne auf den neuesten Commit des Feature-Branches.

### Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?
Nach einem erfolgreichen Merge sind sämtliche Commits und Änderungen des Feature-Branches vollständig und dauerhaft in der Historie des Ziel-Branches (main) enthalten. Da ein Branch in Git lediglich ein beweglicher Zeiger auf einen bestimmten Commit ist, gehen beim Löschen des Feature-Branches keine Daten verloren, während gleichzeitig die Branch-Übersicht sauber und aufgeräumt bleibt.

# Szenario 6: Einen Merge-Konflikt lösen
### Wann entsteht ein Merge-Konflikt?
Ein Merge-Konflikt entsteht immer dann, wenn zwei unterschiedliche Branches dieselbe Stelle (z. B. dieselbe Zeile) in derselben Datei unterschiedlich verändert haben oder eine Datei in einem Branch gelöscht und im anderen bearbeitet wurde. Beim Versuch, diese beiden Entwicklungszweige zusammenzuführen (git merge), kann Git nicht automatisch entscheiden, welche der beiden Versionen Vorrang hat, und unterbricht den Vorgang.
### Wie kennzeichnet Git widersprüchliche Änderungen?
Git markiert die betroffenen Stellen direkt innerhalb der jeweiligen Datei mit speziellen Konfliktmarkierungen (<<<<<<<, ======= und >>>>>>>). Der Bereich zwischen <<<<<<< HEAD und ======= zeigt dabei den aktuellen Stand des Ziel-Branches an, während der Abschnitt zwischen ======= und >>>>>>> <branch-name> die konkurrierenden Änderungen aus dem einzubindenden Branch darstellt.
### Wie kann ein Merge-Konflikt aufgelöst werden?
Wie kann ein Merge-Konflikt aufgelöst werden?
Um einen Merge-Konflikt aufzulösen, öffnet man die betroffene Datei in einem Editor, entscheidet sich manuell für eine der beiden Versionen (oder kombiniert beide sinnvoll) und entfernt anschließend sämtliche Konfliktmarkierungen (<<<<<<<, =======, >>>>>>>) vollständig. Danach wird die bereinigte Datei mit git add als gelöst vorgemerkt und der Merge-Vorgang mit git commit regulär abgeschlossen.

# Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren
### Wie funktioniert git revert?
Der Befehl git revert <commit-hash> analysiert die Änderungen, die in einem bestimmten früheren Commit durchgeführt wurden, und wendet genau das Gegenteil davon (also die inversen Änderungen) auf den aktuellen Projektstand an. Dabei wird der betroffene frühere Commit nicht aus dem Verlauf gelöscht, sondern durch einen neuen Gegen-Commit neutralisiert.
### Warum wird beim Revert ein neuer Commit erzeugt?
Ein neuer Commit wird erzeugt, damit die bestehende Versionshistorie vollständig unverändert und nachvollziehbar bleibt. Gerade wenn ein fehlerhafter Commit bereits auf einen Server gepusht und mit anderen Teammitgliedern geteilt wurde, verhindert das Erzeugen eines neuen Commits, dass die Historie umgeschrieben wird und es bei anderen Entwicklern zu Konflikten beim Synchronisieren kommt.
### Was ist der Unterschied zwischen git revert und git reset?
Während git revert die Historie bewahrt, indem es einen neuen Commit zur Aufhebung der unerwünschten Änderungen hinzufügt, schreibt git reset die Versionsgeschichte um, indem es den Branch-Zeiger direkt auf einen früheren Commit zurücksetzt und nachfolgende Commits aus dem Verlauf entfernt. Deshalb eignet sich git revert sicher für bereits geteilte Remote-Branches, wohingegen git reset nur für lokale, noch nicht veröffentlichte Commits verwendet werden sollte.

# Szenario 8: Änderungen vorübergehend sichern (Stashing)
### Wozu dient git stash?
Der Befehl git stash dient dazu, aktuelle, noch nicht committete Änderungen im Working Directory und in der Staging Area vorübergehend auf einem separaten Zwischenspeicher-Stapel (Stack) abzulegen und das Arbeitsverzeichnis gleichzeitig wieder auf den sauberen Stand des letzten Commits zurückzusetzen. Dadurch bleibt der aktuelle Arbeitsfortschritt sicher gespeichert, ohne dass ein halbfertiger Commit erstellt werden muss.
### Wann ist Stashing sinnvoll?
Stashing ist immer dann sinnvoll, wenn man mitten in der Arbeit an einer Funktion unterbrochen wird und kurzfristig auf einen anderen Branch wechseln muss – beispielsweise um einen dringenden Fehler (Hotfix) zu beheben oder etwas auf main zu überprüfen –, die bisherigen Änderungen aber noch nicht reif für einen regulären Commit sind. Auch wenn man merkt, dass man versehentlich auf dem falschen Branch zu arbeiten begonnen hat, lassen sich die Änderungen per Stash sauber auf den richtigen Branch mitnehmen.
### Was ist der Unterschied zwischen git stash apply und git stash pop?
Beide Befehle stellen die zuletzt zwischengespeicherten Änderungen aus dem Stash wieder im Working Directory her, unterscheiden sich jedoch darin, was anschließend mit dem Eintrag auf dem Stash-Stapel geschieht. Während git stash pop die Änderungen anwendet und den entsprechenden Eintrag direkt danach aus der Stash-Liste löscht, wendet git stash apply die Änderungen lediglich an und behält die Sicherung weiterhin im Stash-Speicher (was praktisch ist, wenn man dieselben Änderungen auf mehreren Branches anwenden möchte).

# Szenario 9: Mit einem Remote Repository arbeiten
### Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?
Ein lokales Repository liegt direkt auf der Festplatte des eigenen Rechners und ermöglicht es, völlig offline neue Commits, Branches und Änderungen an der Versionsgeschichte vorzunehmen. Ein Remote-Repository befindet sich hingegen auf einem zentralen Server (wie GitHub oder GitLab) und dient als gemeinsame Austauschplattform, über die Entwickler ihre lokalen Stände sichern, synchronisieren und im Team miteinander teilen können.
### Woring unterscheiden sich git fetch und git pull?
Der Befehl git fetch lädt lediglich alle neuen Commits, Branches und Metadaten vom Remote-Repository herunter und aktualisiert die lokalen Remote-Tracking-Branches (z. B. origin/main), ohne jedoch die eigenen Dateien im Working Directory oder den aktuellen lokalen Branch zu verändern. Im Gegensatz dazu führt git pull zuerst ein git fetch aus und integriert die heruntergeladenen Änderungen anschließend sofort per Merge (oder Rebase) in den aktuell ausgecheckten lokalen Branch.

### Was passiert bei git push?
Bei git push werden alle lokal erstellten Commits des aktuellen Branches, die auf dem Server noch nicht vorhanden sind, in das verknüpfte Remote-Repository hochgeladen. Gleichzeitig wird der Zeiger des entsprechenden Remote-Branches auf den neuesten Commit aktualisiert, sodass der aktuelle Entwicklungsstand für andere Teammitglieder sichtbar und abrufbar wird.

# Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

Rollen: Entwickler A = Milos Kukilo (stellt das Remote-Repository bereit und entwickelt auf einem eigenen Branch), Entwickler B = Gernot Lepschy (klont das Repository und entwickelt parallel auf einem anderen Branch).

### Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?
Jede Person arbeitet auf einem eigenen Branch mit eigenen Commits, statt direkt auf dem Hauptbranch zu schreiben. Die Branches werden auf das gemeinsame Remote-Repository gepusht und über Pull Requests überprüft und integriert. Mit git fetch bzw. git pull holt sich jeder die Änderungen der anderen in sein lokales Repository; der Remote-Zeiger origin/master dient dabei als gemeinsamer Austauschpunkt.

### Welche Aufgabe haben Pull Requests bzw. Merge Requests?
Ein Pull Request meldet die fertigen Änderungen eines Branches zur Integration an. Er macht die Diffs sichtbar, ermöglicht Kommentare und Verbesserungen durch die andere Person vor dem Merge und dokumentiert, wer welche Änderung warum in den Hauptbranch übernommen hat. Erst nach dieser Prüfung wird gemergt.

### Warum sollte der Hauptbranch möglichst stabil bleiben?
Der Hauptbranch ist der gemeinsame Integrationspunkt: Alle entwickeln von dort aus und können jederzeit pullen. Wenn dort nur getestete und abgestimmte Änderungen landen, bleibt der Stand lauffähig, es entstehen weniger Konflikte und niemand muss unfertigen Code eines anderen Branches übernehmen.

### Vorgehen von Entwickler B (Gernot Lepschy)
- `git clone https://github.com/mkukilo/ToDoApp.git`
- `git switch -c feature-categories`
- Zwei Commits: Kategorien für Aufgabe 1–3 bzw. 4–6 in `todo.txt` (zusätzlich eine Legende)
- `git push -u origin feature-categories`
- Pull Request gegen `master` erstellt; nach dem Review wird der Branch in den Hauptbranch gemergt
- Danach `git switch master && git pull` bei beiden Entwicklern

Hinweis: Der Hauptbranch dieses Repositories heißt `master` und entspricht dem in der Angabe beschriebenen `main`.
