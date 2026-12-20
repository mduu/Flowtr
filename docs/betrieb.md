# Betrieb in Azure

*Flowtr* läuft in Azure Container Apps mit Scale to Zero und Azure SQL Free Tier ([ADR-010](../specs/adrs/010-hosting-auf-container-apps.md)). Ohne Nutzung kostet es praktisch nichts. Nach einer Pause dauert der Start bis zu einer Minute.

## Übersicht

| Ressource | Name | Zweck |
|---|---|---|
| Container App | `flowtr` | Die Web-App. 0 bis 1 Instanz. |
| Container Apps Job | `flowtr-inbox` | Holt einmal pro Nacht die Mails ab (nur mit Mailbox). Jede Mail weckt die Datenbank, darum nicht öfter. |
| Azure SQL | `sql-flowtr-…/flowtr` | Journal, Benutzer, Audit-Log. Free Tier, pausiert nach 15 Minuten. |
| Storage Account | `stflowtr…` | Container `belege`, `eingang`, `dataprotection`. Versionierung und Soft-Delete (30 Tage). |
| Key Vault | `kv-flowtr-…` | Geheimnisse (`anthropic-api-key`, `mailbox-password`) und der Key für Data Protection. |
| Managed Identity | `id-flowtr` | Zugriff von App und Job auf SQL, Storage und Key Vault. Kein Passwort. |
| Log Analytics, Application Insights | `log-flowtr`, `appi-flowtr` | Logs, 30 Tage, Tageslimit 100 MB. |
| Alerts, Budget | `ag-flowtr`, `budget-flowtr` | E-Mail bei Fehlern, wenig Gratis-Kontingent der Datenbank und Kosten. |

Locks verhindern das Löschen von SQL-Server und Storage Account.

## Kosten

| Posten | Pro Monat |
|---|---|
| Container Apps (App und Job) | 0, im Gratis-Kontingent (180'000 vCPU-Sekunden pro Subscription, ca. 100 Stunden App) |
| Azure SQL Free Tier | 0 (100'000 vCore-Sekunden, 32 GB) |
| Storage, Key Vault | wenige Rappen |
| Log Analytics | 0 (5 GB pro Monat gratis, Tageslimit 100 MB) |
| Alerts | ca. CHF 0.50 (eine Log-Regel, eine Metrik-Regel) |
| GitHub Container Registry | 0 (öffentliches Image) |
| Claude (Anthropic) | nach Anzahl Belege, separat bei Anthropic |

Das Budget warnt bei 80 % und bei einer Prognose über 100 % (Standard: 5 pro Monat).

## Einrichten (einmal)

Voraussetzungen: `az` (Azure CLI), `gh` (GitHub CLI), `jq`. Eine eigene Subscription nur für *Flowtr*: Das Gratis-Kontingent von Container Apps gilt pro Subscription.

1. **Image:** Ein Push auf `main` baut das Image `ghcr.io/<owner>/flowtr`. Bei einem öffentlichen Repository ist es öffentlich. Prüfen: `docker manifest inspect ghcr.io/<owner>/flowtr:latest` ohne Anmeldung. Ist es privat, in GitHub unter «Packages → flowtr → Package settings» auf **Public** stellen. Sonst kann Azure es nicht laden.
2. **Einstellungen:** `deploy/flowtr.env.example` nach `deploy/flowtr.env` kopieren und ausfüllen (Subscription, Admin, Domain, Mailbox). Die Datei kommt nicht ins Repository.
3. **Anmelden:** `az login` und `gh auth login`.
4. **Deployen:** `deploy/deploy.sh`. Das Skript
   - registriert die Resource Provider und legt die Ressourcengruppe an,
   - legt die Entra-Gruppe `flowtr-sql-admins` an (du und die Identity von *Flowtr*, kein SQL-Passwort),
   - deployt `deploy/main.bicep`,
   - fragt nach dem Anthropic-API-Key und dem Passwort der Mailbox und legt sie in den Key Vault,
   - erlaubt GitHub Actions per OIDC, neue Images auf App und Job zu setzen, und setzt die Variablen im Repository,
   - legt für den Workflow «Infrastructure» eine eigene Identity (Owner auf der Ressourcengruppe), die Environments `azure-infra-what-if` und `azure-infra` und die Variablen an. Nur `main` darf diese Environments brauchen. In `azure-infra` bist du «Required reviewer».
5. **Domain** (optional): Das Skript zeigt am Ende einen CNAME- und einen TXT-Eintrag. Beide beim DNS-Provider eintragen (bei Hostpoint: «Domains → DNS-Einträge»), dann `deploy/bind-domain.sh`. Das Zertifikat ist gratis und erneuert sich selbst.
6. **Erster Admin:** *Flowtr* öffnen. Beim ersten Start schreibt *Flowtr* für jede Adresse in `ADMIN_EMAIL` einen Einladungslink ins Log (Application Insights, «Logs»: `traces | where message has "Invitation link"`). Link öffnen, Passwort setzen, Passkey einrichten. Passkeys gelten nur für die Domain, auf der sie eingerichtet sind.

`deploy/deploy.sh` darf jederzeit wieder laufen, zum Beispiel nach einer Änderung an `deploy/flowtr.env`. Es ändert nur, was anders ist. Geheimnisse, die es schon gibt, fragt es nicht neu ab.

## Infrastruktur ändern

Der Workflow «Infrastructure» (`.github/workflows/infra.yml`) deployt `deploy/main.bicep`. Er läuft bei jedem Push auf `main`, der `deploy/main.bicep` ändert. Von Hand: «Actions → Infrastructure → Run workflow». Er behält das Image, das gerade läuft. Pull Requests prüfen nur die Bicep-Datei und die Skripte.

1. Der Job «what-if» zeigt die Änderungen als Tabelle in der Zusammenfassung des Runs.
2. Der Job «Deploy infrastructure» wartet auf deine Freigabe. Tabelle prüfen, dann «Review deployments → Approve and deploy». Ohne Freigabe innert 30 Tagen bricht GitHub ab.

Mit der Option «what-if» beim Start von Hand läuft nur der erste Job.

Die Einstellungen (Domain, Mailbox-Server, Budget, Kultur) liegen als Variablen im Repository. Mail-Adressen (Admin, Alerts, Mailbox) liegen als Secrets im Repository: So maskiert GitHub sie in den öffentlichen Logs und in der Tabelle. Nach einer Änderung an `deploy/flowtr.env` daher `deploy/deploy.sh` ausführen. Das Skript setzt die Variablen neu.

Das Repository ist öffentlich: Logs und Zusammenfassungen der Runs kann jeder lesen. Mail-Adressen erscheinen dort als `***`. Geheimnisse wie API-Keys sind nie darin, sie liegen im Key Vault.

What-if meldet auch Eigenschaften, die sich nicht ändern: Ausdrücke wie `[reference(...)]`, die Azure erst beim Deploy auflöst, Eigenschaften ohne Wirkung und gleiche Werte in anderem Format. Die Tabelle zeigt sie in einem eingeklappten Abschnitt «Ohne Wirkung oder erst beim Deploy bekannt».

## Updates

Jeder Push auf `main`, der die App ändert, baut nach grünen Tests ein neues Image. Änderungen nur an `specs/`, `docs/`, `deploy/`, `assets/` oder an `*.md` starten die Pipeline nicht. Das Image hat die Tags Commit und `latest`. Die Pipeline hat zwei Jobs: «Build and test» baut, testet und veröffentlicht das Image. «Deploy to Azure» setzt es auf App und Job. Danach wartet dieser Job, bis *Flowtr* bereit ist (`/status`). Dabei wacht die Datenbank auf, und *Flowtr* wendet die Migrationen an. GitHub behält die letzten 10 Images.

**Abhängigkeiten:** Dependabot (`.github/dependabot.yml`) schlägt am ersten Freitag im Monat um 19 Uhr Updates vor. Pro Ökosystem gibt es einen Pull Request mit allen Updates: NuGet-Pakete, .NET SDK (`src/global.json`) und GitHub Actions. Die CI baut und testet jeden Pull Request. Nach dem Merge auf `main` deployt die Pipeline wie gewohnt.

**Zurück auf eine frühere Version:** im Portal unter «Container App → Revisions» die frühere Revision aktivieren, oder `az containerapp update --image ghcr.io/<owner>/flowtr:<commit>`.

## Kultur

*Flowtr* formatiert und liest Zahlen und Datum nach `Culture` (Standard `de-CH`), unabhängig von der Spracheinstellung des Browsers. Ein Fork setzt bei Bedarf `CULTURE` in `deploy/flowtr.env` (z.B. `de-DE`) und führt `deploy/deploy.sh` aus. Ein unbekannter Wert stoppt den Start mit einer Fehlermeldung.

## Geheimnisse ändern

Container Apps liest Geheimnisse aus dem Key Vault nur etwa alle 30 Minuten neu. Ein Neustart allein genügt nicht. Nach dem Ändern den Verweis neu setzen und die App neu starten:

```bash
VAULT=<kv-flowtr-…>; SECRET=anthropic-api-key   # oder mailbox-password
read -rs VALUE && az keyvault secret set --vault-name "$VAULT" --name "$SECRET" --value "$VALUE" -o none && unset VALUE
REF="$SECRET=keyvaultref:https://$VAULT.vault.azure.net/secrets/$SECRET,identityref:$(az identity show -n id-flowtr -g rg-flowtr --query id -o tsv)"
az containerapp secret set -n flowtr -g rg-flowtr --secrets "$REF"
az containerapp job secret set -n flowtr-inbox -g rg-flowtr --secrets "$REF"
az containerapp revision restart -n flowtr -g rg-flowtr --revision "$(az containerapp show -n flowtr -g rg-flowtr --query properties.latestRevisionName -o tsv)"
```

Ein neuer API-Key für Claude gehört in einen eigenen Key für den Betrieb (Anthropic-Konsole), getrennt vom Key für die Entwicklung.

## Logs und Fehler

- **Application Insights** (`appi-flowtr`): Logs, Requests und Fehler von App (`flowtr`) und Job (`flowtr-inbox`). Nur Warnungen und Fehler der Frameworks, keine statischen Dateien, keine Daten aus Belegen.
- **Konsole** (Log Analytics, Tabelle `ContainerAppConsoleLogs`): nur Warnungen und Fehler, z.B. wenn ein Container nicht startet.
- **Job:** im Portal unter «Container Apps Job → Execution history». Ein Lauf ohne Mail dauert wenige Sekunden und weckt die Datenbank nicht.
- **Alerts** per E-Mail: Fehler in App oder Job (stündlich geprüft), weniger als 10 % Gratis-Kontingent der Datenbank, Budget.

## Datenbank

- Pausiert nach 15 Minuten ohne Verbindung. Der erste Zugriff weckt sie (bis ca. eine Minute). *Flowtr* zeigt solange «*Flowtr* startet …» bzw. «Die Datenbank wacht auf …».
- Das Gratis-Kontingent zeigt das Portal unter «SQL-Datenbank → Übersicht → Free monthly vCore amount». Ist es aufgebraucht, pausiert die Datenbank bis Anfang des nächsten Monats. So bleiben die Kosten bei 0.
- **Zugriff von Hand:** Nur Mitglieder der Gruppe `flowtr-sql-admins` mit Entra-Anmeldung. Im Portal: «Query editor». Danach die Verbindung schliessen, sonst pausiert die Datenbank nicht.
- **Restore:** Point-in-Time-Restore bis 7 Tage zurück. Das Offsite-Backup folgt mit einer eigenen Story ([Backup](../specs/backup.md)).

> **Achtung:** Im Portal unter «Compute + storage» nie «Continue using database for additional charges» wählen. Diese Einstellung lässt sich nicht rückgängig machen, auch nicht im nächsten Monat. Die Datenbank verrechnet dann jede Nutzung über dem Kontingent (ca. CHF 0.26 pro Stunde online, bis ca. CHF 180 im Monat). `main.bicep` verlangt `AutoPause`: Danach schlägt jeder Deploy der Infrastruktur fehl (`Cannot update FreeLimitExhaustionBehavior from BillOverUsage to AutoPause`). Der einzige Weg zurück ist der Umzug in eine neue Free-Datenbank (unten).

### Umzug in eine neue Free-Datenbank

Azure erstellt eine Free-Datenbank nur leer, nicht als Kopie oder Restore. Darum zieht man die Daten mit einem BACPAC um. Voraussetzungen: `sqlpackage` (`dotnet tool install -g microsoft.sqlpackage`), `sqlcmd`, Mitglied in `flowtr-sql-admins`.

1. App stoppen, damit niemand schreibt: im Portal unter «Container App → Revisions» die aktive Revision deaktivieren.
2. Leere Free-Datenbank `flowtr-new` erstellen, mit denselben Eigenschaften wie `database` in `main.bicep` (`useFreeLimit: true`, `freeLimitExhaustionBehavior: 'AutoPause'`), z.B. mit `az rest --method put` auf `…/servers/<server>/databases/flowtr-new?api-version=2023-08-01`.
3. Temporäre Firewall-Regel für die eigene IP: `az sql server firewall-rule create -g rg-flowtr -s <server> -n temp-migration --start-ip-address <ip> --end-ip-address <ip>`.
4. Export und Import:
   ```bash
   TOKEN=$(az account get-access-token --resource https://database.windows.net/ --query accessToken -o tsv)
   sqlpackage /a:Export /ssn:<server>.database.windows.net /sdn:flowtr /at:"$TOKEN" /tf:flowtr.bacpac
   sqlpackage /a:Import /tsn:<server>.database.windows.net /tdn:flowtr-new /at:"$TOKEN" /sf:flowtr.bacpac
   ```
   Das BACPAC an einem sicheren Ort aufbewahren.
5. Beide Datenbanken vergleichen: pro Tabelle Anzahl Zeilen und `HASHBYTES('SHA2_256', (SELECT * … ORDER BY … FOR JSON PATH, INCLUDE_NULL_VALUES))`. Erst weiter, wenn alles gleich ist.
6. Umbenennen: `az sql db rename … -n flowtr --new-name flowtr-old`, dann `… -n flowtr-new --new-name flowtr`. Connection String und `main.bicep` bleiben gleich. Die App-Identität ist in `flowtr-sql-admins` und braucht keinen eigenen Datenbank-Benutzer.
7. Firewall-Regel löschen. Der Lock `keep-journal` verhindert das: Lock kurz löschen, Regel löschen, Lock sofort wieder erstellen (`az lock create -g rg-flowtr -n keep-journal --resource-type Microsoft.Sql/servers --resource <server> --lock-type CanNotDelete`).
8. Revision wieder aktivieren, Anmeldung und Daten prüfen.
9. `flowtr-old` einige Wochen behalten. Ohne Verbindung pausiert sie und kostet nichts. Zum Löschen den Lock wie in Schritt 7 kurz entfernen.

## Für Forks

Eigene Subscription, eigene `deploy/flowtr.env` (Name, Region, Domain, Mailbox, `IMAGE` und `GITHUB_REPO` des Forks), dann wie oben. Das Image eines Forks baut dessen eigene Pipeline.
