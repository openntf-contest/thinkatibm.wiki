## Mit Git(hub) starten
* *Wenn nicht vorhanden:* Erstellen Sie einen Account für github.com
* Downloaden und installieren Sie sich den Github-Client. [Offizielle Downloadseite](https://git-scm.com/downloads)
* Sie haben nun die Wahl zwischen GUI- und CLI-Client.
* Starten Sie im gewünschten Arbeitsverzeichnis die Git-Kommandozeile mittels Rechtsklick &rightarrow; `Git Bash Here`.
* Mittels `git clone https://github.com/openntf-contest/...` können Sie nun ihr Repository auf initial lokal kopieren.

## Exportieren Sie ihr Domino Template
* Folgen Sie der [Beschreibung](https://github.com/openntf-contest/thinkatibm/wiki/Mit-Domino-Designer-und-der-Quellcodeverwaltung-starten) in unserem Wiki.

## Änderungen am Projekt veröffentlichen
* Nachdem Sie Änderungen am Projekt vorgenommen und dieses im Domino Designer gespeichert haben, können Sie Änderungen in Ihrem Repository veröffentlichen.
* Dazu fügen Sie die geänderten Dateien mittels `git add *` hinzu.
* Beschreiben Sie die Änderungen am Projekt, den "Commit", mit einer aussagekräftigen Beschreibung mittels `git commit -m "Beschreibung des Commits"`.
* Sie können nun einen oder mehrere Commits mittels `git push`auf Ihrem Repository veröffentlichen
<br>*Tipp*: Mittels der Generierung eines SSH-Schlüssels können Sie die Authentifizierung vereinfachen und zusätzlich absichern. [Anleitung](https://git-scm.com/book/de/v1/Git-auf-dem-Server-Generiere-Deinen-%C3%B6ffentlichen-SSH-Schl%C3%BCssel)

## Weitere nützliche Ressourcen
* [Git – Getting Started](https://git-scm.com/book/en/v1/Getting-Started)
* [Git - Der einfache Einstieg](https://rogerdudler.github.io/git-guide/index.de.html)
* [Git-Merkzettel](https://de.atlassian.com/git/tutorials/atlassian-git-cheatsheet)