# Pools Management

In `hroot` lassen sich Teilnehmer in verschiedene **Pools** einteilen. Dies erlaubt eine saubere Trennung und gezieltere Einladung von Probanden (z. B. nach Campus, Fachbereich oder speziellen Kriterien).

Für jeden Pool können in den Site-Einstellungen umfassende Parameter konfiguriert werden, um den Beitritt, die rechtlichen Rahmenbedingungen, die Verifizierung und die Profil- sowie Auszahlungsdaten individuell zu steuern.

---

## Einstellungsoptionen für Pools

Beim Erstellen oder Bearbeiten eines Pools stehen folgende Konfigurationsmöglichkeiten zur Verfügung:

### 1. Lokalisierung & Beschreibung
*   **Name (Mehrsprachig):** Der Name des Pools für jede in der Applikation aktive Sprache (z. B. Deutsch, Englisch).
*   **Beschreibung (Mehrsprachig):** Eine optionale Beschreibung, die den Teilnehmern den Zweck des Pools erläutert.
*   **Datenschutzerklärung (Mehrsprachig):** Eine pool-spezifische Datenschutzerklärung, die Teilnehmern beim Beitritt angezeigt wird.

### 2. Datenschutz & Rechtliches
*   **Globale Datenschutzerklärung verwenden:** Ist diese Option aktiv, wird die in den globalen Einstellungen hinterlegte Datenschutzerklärung verwendet und eine eventuell pool-spezifisch eingetragene Erklärung ignoriert.

### 3. Beitritt & Automatisierung
*   **Teilnehmern erlauben, diesem Pool selbstständig beizutreten/ihn zu verlassen:**
    *   *Aktiv:* Teilnehmer können in ihrem Profil eigenständig wählen, diesem Pool beizutreten oder auszutreten.
    *   *Inaktiv:* Der Pool ist für Teilnehmer nicht frei wählbar; die Zuweisung erfolgt ausschließlich administrativ oder über automatisierte Schnittstellen.
*   **Shibboleth-Nutzer automatisch diesem Pool hinzufügen:** Registrieren oder melden sich Nutzer über den universitären Single Sign-On (Shibboleth) an, werden sie automatisch diesem Pool als Mitglied hinzugefügt.

### 4. Nachweise & Pflichtdaten
*   **Matrikelbescheinigung/Studiennachweis erforderlich:** Legt fest, ob Mitglieder dieses Pools einen Nachweis über ihren Studierendenstatus erbringen müssen (z. B. für Pools, die ausschließlich Studierenden vorbehalten sind).
*   **Auszahlungsdaten (IBAN/BIC) erforderlich:** Bestimmt, ob Mitglieder dieses Pools Bankdaten im System hinterlegen müssen, um für Auszahlungen (z. B. bei kostenpflichtigen Studien) freigeschaltet zu werden.

### 5. Verifizierungs-Modus (Verification Mode)
Dieser Modus steuert, wie die Berechtigung zur Mitgliedschaft im Pool geprüft wird:
*   **Keine Prüfung (`none`):** Jeder Teilnehmer kann dem Pool ohne weitere Überprüfung beitreten.
*   **Shibboleth-Login (`shibboleth`):** Der Beitritt setzt voraus, dass sich der Nutzer erfolgreich über Shibboleth authentifiziert hat, wodurch die Zugehörigkeit zur Institution (z. B. Universität) verifiziert ist.
*   **Dokumentenupload (`document_upload`):** Der Teilnehmer muss ein Dokument (z. B. eine aktuelle Immatrikulationsbescheinigung) hochladen. Der Zugang zum Pool bleibt gesperrt, bis ein Administrator das Dokument geprüft und freigegeben hat.
*   **Shibboleth oder Dokumentenupload (`shibboleth_or_document`):** Bietet dem Teilnehmer beide Optionen zur Verifizierung an. Er kann sich entweder per Shibboleth einloggen oder alternativ ein Dokument hochladen, das manuell geprüft wird.

### 6. Verknüpfte Custom Fields (Benutzerdefinierte Felder)
Für jeden Pool kann festgelegt werden, welche global definierten Custom Fields (z. B. Studienfach, Händigkeit, Sehkraft) für die Mitglieder dieses Pools relevant sind.
*   Nur die dem Pool zugewiesenen benutzerdefinierten Felder werden den Pool-Mitgliedern in ihrem Profil zur Ausfüllung angezeigt.
*   Dies verhindert, dass Teilnehmer irrelevante Fragen beantworten müssen.

### 7. Erlaubte Bezahlmethoden (Payment Types)
Hier wird definiert, welche Auszahlungs- oder Vergütungsarten (z. B. Banküberweisung, Gutschein, Barzahlung) für Teilnehmer dieses Pools zur Verfügung stehen. Das System schränkt bei der Abrechnung von Sessions die Optionen entsprechend der Pool-Zugehörigkeit ein.

