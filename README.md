# Project OS einrichten

**Experimentelle Beta v1.4** · Profil `GITHUB-NATIVE-PROFILE@v1.4-single-writer-preview`. Bestehende Project-OS-Installationen behalten ihre gebundene Fassung.

Die Startdatei enthält den POS-Core für Projektentwicklung, Aufgaben und Wissenssammlung. Optionale Funktionen lädt der Assistent gesondert. Du arbeitest in einem ChatGPT-Projekt. Deine Projektdateien liegen in einem privaten Repository auf GitHub, einem Online-Ordner, der die gespeicherten Änderungen festhält.

## 1. GitHub-Konto erstellen

1. Öffne die [GitHub-Registrierung](https://github.com/signup) und erstelle ein kostenloses Konto.
2. Bestätige deine E-Mail-Adresse über die Nachricht von GitHub. Falls die Nachricht fehlt, prüfe den Spam-Ordner oder lass sie dir erneut zusenden.
3. Verwende ein eigenes, starkes Passwort und aktiviere die Zwei-Faktor-Authentifizierung in GitHub. Gib Passwörter, Zugriffstokens und Wiederherstellungscodes niemals an ChatGPT weiter. [GitHub-Hilfe zum Kontostart](https://docs.github.com/en/get-started/onboarding/getting-started-with-your-github-account)

## 2. Ein privates Repository erstellen

1. Melde dich bei GitHub an und öffne [Neues Repository](https://github.com/new).
2. Gib unter **Repository name** einen Namen ein, etwa `mein-projekt`, und wähle **Private**.
3. Aktiviere **Add README** und klicke auf **Create repository**. Die README, eine kurze Einführungsdatei, erzeugt den ersten gespeicherten Repositoryzustand, den Project OS für die Einrichtung braucht.
4. Prüfe, dass auf der neuen Repositoryseite **Private** und `README.md` angezeigt werden. Kopiere die Adresse aus der Adressleiste. Sie enthält deinen GitHub-Namen und den Repository-Namen. [GitHub-Hilfe zur Repository-Erstellung](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)

## 3. GitHub mit ChatGPT verbinden

1. Öffne in ChatGPT **Einstellungen** und dann **Apps** oder **Plugins**. Wähle die GitHub-Anbindung deiner Beta-Umgebung und starte die Verbindung.
2. Melde dich auf der angezeigten GitHub-Seite an und erlaube den Zugriff auf dein Projekt-Repository. Fehlt es in der Auswahl, prüfe in den Repository-Einstellungen der GitHub-Anbindung, ob du mit dem richtigen GitHub-Konto angemeldet bist und das Repository ausgewählt und freigegeben ist.
3. Fürs Speichern verwendet die Beta eine GitHub-Anbindung mit Schreibzugriff. Die gewöhnliche GitHub-App in ChatGPT bietet Lesezugriff. Meldet der Assistent fehlenden Schreibzugriff, prüfe die Freigabe für dein Repository und wende dich bei Bedarf an die Person, die dir den Beta-Zugang bereitgestellt hat. [ChatGPT-Hilfe zur GitHub-Verbindung](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt)

## 4. Ein ChatGPT-Projekt erstellen

1. Klicke in der Seitenleiste von ChatGPT auf **Neues Projekt** und gib deinem Projekt einen Namen.
2. Öffne das Projekt und starte darin einen Chat. Du erkennst das geöffnete Projekt an seinem Namen. [ChatGPT-Hilfe zu Projekten](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

## 5. Project OS starten

1. Öffne die öffentliche [Startdatei START-PROJECT-OS.md](START-PROJECT-OS.md) und klicke in der GitHub-Dateiansicht auf **Download raw file**, um sie herunterzuladen. Du benötigst dafür keinen Zugriff auf das private Entwicklungsrepository.
2. Lade die Datei einmal im Projektchat hoch und schreibe „Richte Project OS für mein Projekt ein.“ Füge den Link zu deinem Repository hinzu.
3. Beantworte die Fragen zu Projektname, Zweck und gewünschten Funktionen. Falls mehrere Branches zur Auswahl stehen, wähle den Branch für dein Projekt. Ein Branch ist eine Entwicklungslinie im Repository. Bei einem neuen Repository heißt die Hauptlinie meist `main`.
4. Wähle **Kontrollmodus** oder **Vertrauensmodus**. Im Kontrollmodus prüfst und genehmigst du den konkreten Patch für Änderungen aus der freien Projektentwicklung. Im Vertrauensmodus genügt dafür deine eindeutige Beauftragung oder Annahme. Project OS prüft, speichert und verifiziert die Änderung. Ohne Wahl gilt der Kontrollmodus. Eindeutige Direktaufträge etwa zum Anlegen einer Aufgabe funktionieren in beiden Modi.
5. Wähle bei Bedarf **Document Converter und Document Reviewer** gemeinsam aus. Bei ausdrücklicher Auswahl ruft der Assistent beide Anleitungen zusätzlich vom öffentlichen GitHub-Starter ab. Die Startdatei legt fest, aus welchem Commit die Dateien kommen. Der Assistent prüft Größe und SHA-256-Prüfsumme und speichert die Dateien in deinem privaten Projekt-Repository. Du kannst den verwendeten Commit und die Prüfsummen im Einrichtungsbeleg nachlesen. Wenn der Abruf oder die Prüfung scheitert, kannst du ausdrücklich mit der Core-Einrichtung fortfahren.

## 6. Den Einrichtungsvorschlag freigeben

1. Prüfe die Zusammenfassung. Sie zeigt dein Repository, den Branch, den geprüften Ausgangsstand, die gewählte Betriebsart, die Funktionen und die Orte, an denen Project OS speichern darf. Der Ausgangsstand ist durch einen Commit gekennzeichnet, also eine gespeicherte Version auf GitHub.
2. Prüfe den vollständigen Änderungsvorschlag, auch Patch genannt. `PROJECT-OS.md` enthält deine Projektkonfiguration und die Regeln. `PROJECT-OS-CHANGES.md` hält fest, welche Änderungen du freigegeben hast. Die beiden Root-Dateien und neu anzulegenden ausgewählten Anleitungen werden gemeinsam in einem Commit gespeichert. Vorhandene identische Anleitungen bleiben erhalten. Bei einer abweichenden Datei hält die gewählte Einrichtung an.
3. Gib genau diesen Vorschlag für das angegebene Repository, den Branch und den geprüften Ausgangscommit ausdrücklich frei. Bestätige, dass nur dieser Chat die Einrichtung speichern darf. Solange er speichert, pausieren alle anderen Schreiber für dieses Repository, einschließlich anderer Chats, Personen und Automationen. Diese Single-Writer-Regel gilt auch für spätere Speicheraufträge. Sie beruht auf Abstimmung und bietet keine technische Sperre.
4. Warte auf die Bestätigung mit der Commit-Kennung und den aktivierten Funktionen. Der Assistent meldet Erfolg, sobald er die Speicherung durch erneutes Lesen auf GitHub geprüft hat. Hat sich der Ausgangsstand geändert, prüfe und bestätige einen neuen Vorschlag. Ist das Speicherergebnis unklar, warte auf die Prüfung des Assistenten, bevor du erneut speicherst.

## 7. Die Projektanweisung einfügen

1. Kopiere nach der bestätigten Einrichtung den ausgefüllten Anweisungstext aus der Antwort. Er enthält dein Repository und deinen Branch.
2. Öffne im ChatGPT-Projekt das Menü **⋯** und wähle **Projekteinstellungen**. Füge den Text in die **Projektanweisungen** ein und speichere ihn.
3. Öffne bei Bedarf die Projekteinstellungen erneut und prüfe, ob der Text gespeichert ist. [ChatGPT-Hilfe zu Projektanweisungen](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

## 8. Eine Funktion ausprobieren

1. **Projektentwicklung** – Bitte in beiden Modi um eine kurze Projektbeschreibung für deine README. Wenn die README zum vereinbarten Schreibbereich gehört und der konkrete Vorschlag passt, geh je nach Modus so vor.
   - **Kontrollmodus (`CONTROL`).** Sage „Die Beschreibung passt. Zeige mir den Diff.“ Prüfe den konkreten Diff und gib ihn ausdrücklich frei. „Speichere genau diesen Diff.“ Project OS speichert die Änderung und bestätigt den geprüften Commit.
   - **Vertrauensmodus (`TRUST`).** Sage „Ich nehme diese Projektbeschreibung an.“ Project OS prüft den Patch, speichert die Änderung und bestätigt den geprüften Commit. Deine eindeutige Annahme genügt.
2. **Aufgabenpilot** – „Lege die Aufgabe ‚Ideen für das erste Projekttreffen sammeln‘ an.“ Die Aufgabe wird im Repository erfasst.
3. **Wissenssammlung (Commonplace Book)** – „Speichere die folgende eigene Notiz unter ‚Projekttreffen‘. Beim nächsten Treffen sammeln wir zuerst offene Fragen.“ Die Notiz wird in der vereinbarten Wissensablage gespeichert.

Wähle ein Beispiel für eine aktivierte Funktion. Du kannst beim Einrichtungschat bleiben oder in einem neuen Chat desselben Projekts ausprobieren, ob Project OS die gespeicherten Daten wiederfindet.

## 9. Betriebsart wechseln

Schreibe als Projektinhaber „Aktiviere den Vertrauensmodus“ oder „Wechsle in den Kontrollmodus“. Project OS prüft den aktuellen Stand, speichert den Wechsel zusammen mit einem Beleg und bestätigt ihn nach erneuter Prüfung auf GitHub. Neue Chats prüfen den gespeicherten Wert anhand seines Belegs. Wenn du einen offenen Vorschlag im Vertrauensmodus speichern möchtest, beauftrage ihn nach dem Wechsel erneut ausdrücklich. Die Projektanweisungen brauchst du dafür nicht erneut einzufügen.

## 10. Optional mit Dokumenten arbeiten

Wenn du beide Anleitungen bei der Einrichtung ausgewählt hast, kannst du jede Funktion einzeln beauftragen. Auf deinen ausdrücklichen Auftrag ruft der Projektchat die jeweilige Anleitung aus deinem privaten Repository ab und führt sie aus.

- **Document Converter** wandelt ein Quelldokument in Markdown um und erstellt einen Konvertierungsbericht. Lade das Quelldokument im Projektchat hoch und bitte den Chat, den installierten Document Converter zu verwenden.
- **Document Reviewer** vergleicht eine vorhandene Markdown-Konvertierung mit dem Original, korrigiert sie bei Bedarf und erstellt einen Reviewbericht. Lade das Originaldokument, die vorhandene Markdown-Konvertierung und den Konvertierungsbericht hoch und bitte den Chat, den installierten Document Reviewer zu verwenden.

Die Installation und der Wechsel in einen neuen Chat starten keine Dokumentarbeit. Der Auftrag zum Konvertieren oder Prüfen ändert keine Dateien im Repository.
