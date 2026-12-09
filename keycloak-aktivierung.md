---
description: 'Yuneo-Einrichtung: API-Benutzer und Benutzerrolle für Partnerintegrationen'
---

# Keycloak Aktivierung

## Yuneo-Einrichtung: API-Benutzer und Benutzerrolle für Partnerintegrationen

Um Ihre Yuneo-Umgebung mit einem externen Partner _(z. B. Casavi, iDwell oder Immomio)_ zu verbinden, muss ein API-Benutzer mit dem Rechtepaket **Aareon Connect** eingerichtet werden. Auf dieser Basis kann Aareon den API-Schlüssel generieren und die Integration abschließen.

Je nach Ihren internen Zugriffsrichtlinien und dem Status des Aareon-Support-Kontos stehen Ihnen die folgenden zwei Einrichtungsoptionen zur Verfügung.

***

### Option 1: Einrichtung durch den Aareon-Support (Standard)

Wählen Sie diese Option, wenn der Aareon-Support-Benutzer (`support-user-admin@aareon.com`) in Ihrer Umgebung aktiv ist und Sie dem Aareon-Support den Zugriff zur Einrichtung gestatten.

#### Was Aareon für Sie übernimmt

1. Anmeldung in Ihrer Yuneo-Kundenumgebung über `support-user-admin@aareon.com`.
2. Anlage des dedizierten Integrationsbenutzers für den Partner.
3. Import des Rechtepakets **Aareon Connect**.
4. Zuweisung der Rolle **Aareon Connect** zum neu angelegten Benutzer.
5. Generierung des API-Schlüssels zur Autorisierung der Partner-API-Endpunkte.

> **Hinweis:** Ihrerseits ist keine manuelle Konfiguration erforderlich, sofern `support-user-admin@aareon.com` nicht gesperrt ist und der externe Support-Zugriff in Ihrer Organisation erlaubt ist.

***

### Option 2: Selbstständige Einrichtung durch den Kunden

Wählen Sie diese Option, wenn `support-user-admin@aareon.com` in Ihrer Umgebung gesperrt ist oder Ihre Sicherheitsrichtlinien keinen externen Login-Zugriff zulassen.

#### Voraussetzungen

* Administratorrechte in Ihrer Yuneo-Benutzeroberfläche.
* Das Ihrem Support-Ticket beigefügte Rechtepaket: `Benutzerrolle_Aareon_Connect.zip`.

{% file src=".gitbook/assets/Benutzerrolle_Aareon_Connect.zip" %}

***

#### Schritt 1: In Yuneo anmelden

1. Öffnen Sie Ihre Yuneo-Benutzeroberfläche.
2. Melden Sie sich mit einem Benutzerkonto an, das über Administratorrechte zur Verwaltung von Benutzern und Rollen verfügt.

***

#### Schritt 2: Benutzerrolle Aareon Connect importieren

1. Klicken Sie oben auf dem Bildschirm in die **YuSearch**-Suchleiste und geben Sie `Benutzerrolle` ein.
2. Wählen Sie in den Suchergebnissen **Benutzerrollen** aus.
3. Klicken Sie in der oberen Symbolleiste auf **Mehr**.
4. Wählen Sie **BENUTZERROLLE IMPORTIEREN** aus.
5. Klicken Sie auf **Dateien durchsuchen** und wählen Sie `Benutzerrolle_Aareon_Connect.zip` aus.
6. Klicken Sie auf **Importieren**.

> **Überprüfung:** Filtern Sie die Liste **Benutzerrollen** nach `aareon` und stellen Sie sicher, dass **Aareon Connect** mit `70` Funktionsrechten (**Anzahl Funktionsrechte**) und dem Status **Aktiv** angezeigt wird.
>
>
>
> <p align="center"></p>

<figure><img src=".gitbook/assets/User rights after import.png" alt=""><figcaption></figcaption></figure>

***

#### Schritt 3: Integrationsbenutzer anlegen

1. Öffnen Sie erneut **YuSearch**, geben Sie `Benutzer` ein und wählen Sie **Benutzer** aus.
2. Klicken Sie auf **Neu anlegen**, um einen neuen Benutzerdatensatz zu öffnen.
3. Füllen Sie unter **Allgemein** die folgenden Pflichtfelder aus:

| Feld                           | Wert                     | Hinweise                                                                                                                                      |
| ------------------------------ | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Benutzername**               | `CONNECT_<PARTNER_NAME>` | Ersetzen Sie `<PARTNER_NAME>` durch den Namen des Partners in Großbuchstaben _(z. B. `CONNECT_CASAVI`, `CONNECT_IDWELL`, `CONNECT_IMMOMIO`)_. |
| **E-Mail-Adresse**             | `svc_locoia@aareon.com`  | Muss exakt dieser Adresse entsprechen.                                                                                                        |
| **Nachname**                   | `Connect`                | Pflichtfeld.                                                                                                                                  |
| **Interaktives Benutzerkonto** | Aktiviert                | Stellen Sie sicher, dass **Benutzerkonto-Sperre** nicht angehakt ist.                                                                         |

<figure><img src=".gitbook/assets/User creation screenshot.png" alt=""><figcaption></figcaption></figure>

4. Navigieren Sie zum Bereich **MANDANTENZUORDNUNG** und wählen Sie **Alle** aus.
5. Klicken Sie oben rechts auf **Speichern**, um den Benutzer zu speichern.

***

#### Schritt 4: Benutzerrolle Aareon Connect zuweisen

1. Scrollen Sie auf derselben Benutzerseite nach unten zum Abschnitt **ZUORDNUNG ROLLEN**.
2. Klicken Sie auf **Aus Liste hinzufügen**.
3. Suchen Sie nach `Aareon Connect`.
4. Wählen Sie **Aareon Connect** aus der Liste aus und klicken Sie anschließend auf **Abbrechen**, um das Auswahlfenster zu schließen.
5. Prüfen Sie, ob **Aareon Connect** nun unter **ZUORDNUNG ROLLEN** aufgeführt ist.
6. Klicken Sie oben rechts erneut auf **Speichern**, um alle Änderungen zu übernehmen.



<figure><img src=".gitbook/assets/User rights added.png" alt=""><figcaption></figcaption></figure>

***

#### Schritt 5: Einrichtung im Support-Ticket bestätigen

1. Antworten Sie auf Ihr offenes Aareon-Support-Ticket, sobald Benutzer und Rolle gespeichert wurden.
2. Unser Integrationsteam generiert anschließend den API-Schlüssel und schließt die Anbindung an Ihr Partnersystem ab.
