# Changelog – redmine_expert_checklists

> [English version](CHANGELOG.md) · 🇩🇪 Deutsche Version
>
> Maßgeblich ist die englische Fassung — daraus werden die Release-Notes erzeugt.

## [Unreleased]

## [0.4.0] - 2026-11-30

### Hinzugefügt

- **Polnische Übersetzung** (`config/locales/pl.yml`), mit den Begriffen der polnischen Redmine-Übersetzung.
  Beigetragen von [@DefenduShootingSociety](https://github.com/DefenduShootingSociety).
  ([#9](https://github.com/expertZentrale/redmine_expert_checklists/pull/9))

## [0.3.1] - 2026-11-10

### Behoben

- Die Standardvorlage füllt das Ticketformular jetzt auch, wenn es ohne Standard geöffnet wurde und
  Tracker oder Projekt auf einen mit Standard gewechselt werden (etwa in einem Projekt, dessen erster
  Tracker keinen Standard hat). Eine vom Benutzer geleerte Standardvorlage bleibt bei weiteren
  Wechseln leer.

## [0.3.0] - 2026-11-09

### Hinzugefügt

- **Checklisten-Vorlagen.** Wiederverwendbare Punktlisten für ein Projekt (Projektkonfiguration,
  Reiter *Checklisten-Vorlagen*, Berechtigung *Checklisten-Vorlagen verwalten*) oder für alle
  Projekte (Plugin-Einstellungen, Administratoren), für einen Tracker oder alle, öffentlich oder
  privat, nach Kategorien gegliedert. Das Ticketformular hängt eine über *Aus Vorlage einfügen* an.
  Eine Standardvorlage füllt neue Tickets aus dem Formular und über die REST-API: Projekt vor
  global, Tracker vor allen Trackern. Ein unveränderter Standard folgt im Formular einem Wechsel von
  Tracker oder Projekt.
- Die Übernahme kopiert die Vorlagen und Kategorien von RedmineUP (Schritt *Vorlagen*, auch beim
  projektweisen Umstellen) und überträgt dessen Berechtigung *Vorlagen verwalten*.

### Behoben

- PostgreSQL: Die Übernahme aus RedmineUP konnte mit einem doppelten Schlüssel abbrechen, wenn
  Punkte beider Plugins dieselbe ID hatten (paralleler Betrieb): Die neu vergebenen IDs konnten
  gerade übernommene treffen.

## [0.2.0] - 2026-11-09

### Hinzugefügt

- **Projektweise umstellen.** Die Übernahmeseite und der Rake-Task (`PROJECTS=`) stellen gewählte
  Projekte von RedmineUP Checklists um, während es für die übrigen installiert bleibt: Ihre
  Checklisten werden neu kopiert, ihre gespeicherten Abfragen umgestellt, unser Modul ein- und das
  von RedmineUP ausgeschaltet - in einer Transaktion. Dafür müssen die Berechtigungen von RedmineUP
  in einem eigenen Projektmodul liegen; die README nennt die nötigen Änderungen an RedmineUP.
- Die Verlaufseinträge von RedmineUP erscheinen auch in umgestellten Projekten, und eine Kopie aus
  einem Projekt, das noch RedmineUP nutzt, übernimmt dessen Punkte.

### Geändert

- **Der Schritt Checklisten kopiert neu, was RedmineUP noch führt.** Solange RedmineUP installiert
  ist, werden Tickets von Projekten ohne unser Modul erneut kopiert und eine frühere Kopie ersetzt
  (oder entfernt, wenn die RedmineUP-Checkliste inzwischen leer ist), statt nach der ersten Kopie
  übersprungen zu werden. Ist es entfernt, werden Tickets mit einer
  Checkliste von uns weiter übersprungen.
- Der Schritt Projektmodul schaltet auch das eigene Modul von RedmineUP aus, wo es eines hat, und
  kopiert immer zuerst die Checklisten. Neben einem installierten RedmineUP ist er auf der
  Übernahmeseite nicht mehr vorausgewählt.
- Die Übernahmeschritte laufen immer in ihrer festen Reihenfolge, egal in welcher sie angegeben sind.

- **Die Tests laufen auch auf MySQL und PostgreSQL.** Die CI führt die Suite für jede unterstützte
  Redmine-Version auf MariaDB aus und für die älteste und die neueste (5.1 und 7.0) zusätzlich auf
  MySQL 8.4 und PostgreSQL 17.

## [0.1.0] - 2026-11-03

### Hinzugefügt

- Checklisten an Tickets: Punkte und Abschnitte, ein Block auf der Ticketseite mit Fortschritt und
  „Erledigte ausblenden“, Abhaken ohne Neuladen der Seite.
- Editor im Ticketformular: hinzufügen, umbenennen, abhaken, löschen, per Ziehen oder Alt+Pfeil
  umsortieren, mehrere eingefügte Zeilen als mehrere Punkte (`-- ` Abschnitt, `[x] ` erledigt).
  Zeilen überschreiben nur, was der Benutzer geändert hat; ein Häkchen, das jemand anderes gesetzt
  hat, während das Formular offen war, übersteht das Speichern.
- Verlauf: ein Eintragsdetail je geändertem Punkt, als eigene Zeile im Verlauf, in
  Benachrichtigungen, im PDF-Export und im Journal-Feed. Für Benutzer ohne Leserecht ausgeblendet.
- Gebündelte Mails: Häkchen und REST-Änderungen derselben Person innerhalb von 60 Sekunden teilen
  sich einen Verlaufseintrag und eine Benachrichtigung, die im Hintergrund rausgeht, sobald die
  Person aufhört (höchstens zehn Minuten je Bündel). Ausstehende Mails werden gespeichert, ein
  Aufräumer verschickt, was ein Neustart liegen gelassen hat, und
  `POST /expert_checklists/notifications/flush.json` (Admin-API-Schlüssel) verschickt alles
  Fällige. Einstellung: wie bei Ticket-Änderungen / immer / nie.
- Optional: % erledigt aus dem Anteil abgehakter Punkte; Sperre für den Wechsel auf einen
  geschlossenen Status, solange Punkte offen sind.
- Beim Kopieren eines Tickets (Formular, Massenkopie, Projektkopie, Unteraufgaben) wird die
  Checkliste mitkopiert.
- Ticketliste: Spalte „Checkliste“ (HTML, CSV, PDF) und Filter nach Zustand und Text der Punkte.
- REST-API unter `/issues/:id/expert_checklist_items` und `/expert_checklist_items/:id` (JSON und
  XML, Feldnamen wie RedmineUP), `issue[expert_checklist_items_attributes]` in der Ticket-API.
  Sobald RedmineUP Checklists entfernt ist, antworten auch dessen Pfade und
  `issue[checklists_attributes]`.
- Übernahme aus RedmineUP Checklists (Admin-Seite und Rake-Task, vorher Probelauf): Punkte mit ihren
  IDs, Berechtigungen, Einstellungen, gespeicherte Abfragen, Projektmodul. Die Verlaufseinträge von
  RedmineUP bleiben lesbar.
- Projektmodul „expert Checklisten“ mit den Berechtigungen ansehen, abhaken und bearbeiten.
- Oberfläche auf Englisch, Deutsch, Spanisch, Französisch, Italienisch und Portugiesisch
  (Portugal, Brasilien).
