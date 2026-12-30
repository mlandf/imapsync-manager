# imapsync Manager

> [!WARNING]
> **Diese App hat keine Authentifizierung.** Wer die Weboberfläche erreicht, kann alle Server-Profile und Jobs sehen, Jobs mit den gespeicherten Postfach-Zugangsdaten starten und über die Zusatzoptionen beliebige imapsync-Parameter übergeben – inklusive Löschoptionen wie `--delete1`/`--delete2`.
>
> - Betreibe das Tool **nur lokal auf deinem eigenen Rechner**. `docker-compose.yml` bindet den Port deshalb bewusst nur an `127.0.0.1:8192`.
> - **Nicht ins Internet oder ins Firmen-/Heimnetz exponieren**: kein Port-Forwarding, kein `0.0.0.0`-Binding, kein öffentlicher Reverse-Proxy, kein Tunnel (ngrok, Cloudflare Tunnel o. ä.).
> - Wenn du es doch auf einem anderen Host betreibst, nur hinter einem Reverse-Proxy mit eigener Authentifizierung (z. B. Basic Auth, OAuth2-Proxy) und mit TLS.
> - Nach Abschluss der Migration Container stoppen (`docker compose down`) und gespeicherte Jobs mit Zugangsdaten löschen.
>
> Nutzung auf eigene Gefahr, ohne Gewähr.

## 1. Was macht diese App?

Eine Web-Oberfläche für [imapsync](https://imapsync.lamiral.info/), mit der sich IMAP-Postfächer zwischen verschiedenen Servern synchronisieren lassen. IMAP-Server werden einmalig als **Profil** angelegt (Hostname/IP, Port, Verschlüsselung). **Sync-Jobs** greifen auf diese Profile zurück und laufen parallel (Standard: max. 5, weitere warten in der Warteschlange). Für jeden Job gibt es eine Live-Fortschrittsanzeige und ein Live-Log. Die Oberfläche ist auf Deutsch, Englisch ist umschaltbar.

### Screenshots

| Sync-Jobs | Job-Details mit Live-Log |
|---|---|
| ![Sync-Jobs-Liste](docs/screenshots/sync-jobs.png) | ![Job-Details](docs/screenshots/job-details.png) |

| Neuer Job | Server-Profile |
|---|---|
| ![Neuer Job](docs/screenshots/neuer-job.png) | ![Server-Profile](docs/screenshots/server-profile.png) |

Die Screenshots zeigen Demo-Daten mit fiktiven Servern; die Jobs schlagen dabei absichtlich fehl, weil keine echten Server erreichbar sind.

## 2. Quickstart

Voraussetzung: Docker mit Docker Compose.

```bash
cp .env.example .env
# Schlüssel erzeugen und in .env bei ENCRYPTION_KEY eintragen:
docker compose build backend
docker compose run --rm --no-deps backend python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
docker compose up -d --build
```

**Alternative ohne lokalen Build** – fertige Images aus der GitHub Container Registry (amd64 und arm64):

```bash
cp .env.example .env
docker compose pull
docker compose run --rm --no-deps backend python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
# Ausgabe in .env bei ENCRYPTION_KEY eintragen
docker compose up -d --no-build
```

Danach **http://localhost:8192** öffnen (nur vom eigenen Rechner aus erreichbar):

1. Unter **Server-Profile** Quell- und Zielserver anlegen. Ein leerer Port bedeutet Standard-Port: 993 bei SSL, 143 bei STARTTLS oder ohne Verschlüsselung.
2. Unter **Sync-Jobs → Neuer Job** Profile wählen, Benutzer und Passwort eintragen und Optionen setzen.
3. Mit **Speichern & starten** den Job starten. Der Fortschritt aktualisiert sich jede Sekunde.

> ⚠️ Den `ENCRYPTION_KEY` sichern. Geht er verloren, lassen sich gespeicherte Passwörter nicht mehr entschlüsseln. Die Jobs müssen dann mit neuen Passwörtern gespeichert werden.

## 3. Umgebungsvariablen

Backend (`.env`):

| Name | Pflicht | Default | Beschreibung |
|---|---|---|---|
| `ENCRYPTION_KEY` | ja | – | Fernet-Key zur Verschlüsselung der Postfach-Passwörter |
| `MAX_CONCURRENT_JOBS` | nein | `5` | Maximal gleichzeitig laufende Jobs (1–50) |
| `DATA_DIR` | nein | `/data` | SQLite-DB, Logs, temporäre Passwortdateien |
| `LOG_LEVEL` | nein | `INFO` | Log-Level des Backends |
| `CANCEL_GRACE_SECONDS` | nein | `10` | Wartezeit nach SIGTERM bis SIGKILL beim Abbrechen |
| `IMAPSYNC_BIN` | nein | `imapsync` | Pfad zum imapsync-Binary |

Docker Compose (`.env`):

| Name | Pflicht | Default | Beschreibung |
|---|---|---|---|
| `IMAGE_TAG` | nein | `latest` | Tag der GHCR-Images, z. B. `1.0.0` |

Frontend:

| Name | Pflicht | Default | Beschreibung |
|---|---|---|---|
| `BACKEND_URL` | nein | `http://localhost:8000` | Interne Adresse des Backends (in Compose gesetzt) |

## 4. API-Endpunkte

Das Backend ist nur intern erreichbar. Das Frontend leitet `/api/*` über `app/api/[...path]/route.ts` weiter.

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/health` | Health-Check |
| GET | `/api/info` | Konfiguration (z. B. `max_concurrent_jobs`) |
| GET / POST | `/api/profiles` | Profile auflisten / anlegen |
| GET / PUT / DELETE | `/api/profiles/{id}` | Profil lesen / ändern / löschen. Löschen ergibt 409, wenn ein Job das Profil nutzt |
| GET / POST | `/api/jobs` | Jobs auflisten (inkl. Fortschritt) / anlegen |
| GET / PUT / DELETE | `/api/jobs/{id}` | Job lesen / ändern / löschen. Ergibt 409, solange der Job aktiv ist. Ein leeres Passwort bleibt unverändert |
| POST | `/api/jobs/{id}/start` | Job starten oder neu starten (geht in die Warteschlange) |
| POST | `/api/jobs/{id}/cancel` | Laufenden oder wartenden Job abbrechen |
| POST | `/api/jobs/{id}/duplicate` | Job inkl. Zugangsdaten kopieren |
| GET | `/api/jobs/{id}/log?lines=500` | Letzte Log-Zeilen |

Passwörter werden von der API nie zurückgegeben.

## 5. Architektur

```
backend/src/
  api/        profiles.py, jobs.py (CRUD), job_actions.py (start/cancel/duplicate/log), deps.py
  core/       command_builder.py – baut die imapsync-Kommandozeile
              progress_parser.py  – leitet den Fortschritt aus der imapsync-Ausgabe ab
  services/   job_manager.py     – Warteschlange, Semaphore für Parallelität, Status
              process_runner.py  – Subprozess, zeilenweises Lesen, Abbruch der Prozessgruppe
              job_files.py       – Log-Datei, temporäre Passwortdateien (0600)
              crypto.py          – Fernet-Verschlüsselung
  models/     SQLModel-Tabellen (Profile, Job) und Pydantic-Schemas
frontend/
  app/        Seiten: / (Jobs), /jobs/new, /jobs/[id], /jobs/[id]/edit, /profiles, API-Proxy
  components/ jobs/ (Liste, Karte, Fortschritt, Log, Formular), profiles/, layout/, common/
  hooks/      TanStack-Query-Hooks (Polling jede Sekunde), i18n
  lib/        api.ts (einziger API-Client), schemas.ts (zod), i18n/ (de, en), format.ts
```

- **Passwörter** werden mit Fernet verschlüsselt in SQLite gespeichert. imapsync bekommt sie über `--passfile1/2` (temporäre Dateien mit Rechten 0600, nach dem Lauf gelöscht). Dadurch tauchen sie nicht in der Prozessliste oder im Log auf.
- **Fortschritt:** Ausgewertet werden die Zeilen `Host1 Nb messages`, `Folder x/y` und `… msgs left`. Der Stand wird höchstens einmal pro Sekunde in die DB geschrieben, das Frontend fragt jede Sekunde ab. Die Anzeige läuft deshalb auch nach dem Schließen des Browsers weiter.
- **Neustart des Backends:** Laufende Jobs werden als „Fehlgeschlagen“ markiert, wartende Jobs neu eingereiht.

## Job-Optionen

| Formular | imapsync |
|---|---|
| Probelauf | `--dry` |
| Nur Ordnerstruktur | `--justfolders` |
| Spezialordner automatisch zuordnen | `--automap` |
| Alle Ordner abonnieren | `--subscribeall` |
| Ordnerübergreifende Duplikate überspringen | `--skipcrossduplicates` |
| Nur diese Ordner / einschließen / ausschließen | `--folder` / `--include` / `--exclude` (je Zeile ein Eintrag, Regex bei include/exclude) |
| Ordner umbenennen | `--regextrans2 's#^Quelle$#Ziel#'` |
| Leerzeichen in Ordnernamen entfernen | zwei `--regextrans2`-Regeln: entfernt Leerzeichen am Anfang/Ende jedes Namensteils (`Folders/Ballett ` → `Folders/Ballett`) |
| Max./Min. Alter, Max. Größe, Bandbreitenlimit | `--maxage` / `--minage` / `--maxsize` / `--maxbytespersecond` |
| Löschoptionen | `--delete2`, `--delete2folders`, `--delete1`, `--expunge1` |
| Weitere Kommandozeilen-Optionen | werden unverändert angehängt (Shell-Quoting mit `'…'` möglich) |

**Jobs neu starten:** Ein abgebrochener oder fehlgeschlagener Job kann jederzeit neu gestartet werden. imapsync erkennt bereits übertragene Mails (über Message-ID und Header) und überspringt sie. Bei großen Postfächern dauert dieser Abgleich zu Beginn einige Minuten. Beim Update (`docker compose up -d --build`) werden laufende Jobs als „Durch Neustart des Dienstes unterbrochen“ markiert und müssen danach von Hand neu gestartet werden.

## Exit-Codes von imapsync

Ein Job gilt als „Fehlgeschlagen“, sobald imapsync mit einem Exit-Code ungleich 0 endet – auch wenn der Großteil übertragen wurde. Die Ursachen stehen am Ende des Live-Logs (`Err x/y: …`). Häufig: `114 EXIT_ERR_APPEND` (Ziel lehnt einzelne Mails oder Ordner ab, siehe Tipps unten), `16`/`161` (Login fehlgeschlagen).

### CI / Images

`.github/workflows/docker-publish.yml` testet und baut beide Images nativ für amd64 und arm64. Das Frontend nutzt Node 24 LTS (`frontend/Dockerfile`).

| Auslöser | Ergebnis |
|---|---|
| Pull Request | nur Build und Tests, kein Push |
| Push auf `main` | Tags `latest` und `sha-<commit>` |
| Git-Tag `vX.Y.Z` | Tags `X.Y.Z`, `X.Y`, `latest` und `sha-<commit>` (Build ohne Cache) |

Images: `ghcr.io/mlandf/imapsync-manager-backend` und `ghcr.io/mlandf/imapsync-manager-frontend`.

## 6. Abhängigkeiten & Begründung

| Library | Warum |
|---|---|
| FastAPI, Pydantic v2, pydantic-settings, SQLModel | Vorgaben aus dem Projekt-Stack |
| uvicorn | ASGI-Server für FastAPI |
| cryptography (Fernet) | Bewährte symmetrische Verschlüsselung für gespeicherte Passwörter |
| structlog | Vorgabe; strukturiertes JSON-Logging |
| imapsync (GitHub, Perl) | Das eigentliche Sync-Werkzeug; Perl-Module kommen aus Debian-Paketen |
| Next.js 15, shadcn/ui, Tailwind v4, TanStack Query, react-hook-form, zod, next-themes, lucide-react | Vorgaben aus dem Projekt-Stack |
| sonner | Toast-Komponente von shadcn/ui |
| vitest, Testing Library, jsdom | Vorgabe für Frontend-Tests |

## Entwicklung & Tests

```bash
docker build --target test backend          # ruff + pytest
cd frontend && npm install && npm test      # vitest (bzw. via Docker-Build: typecheck, lint, test)
```

Die Backend-Tests verwenden ein gefälschtes imapsync (`backend/tests/fake_imapsync.sh`). Ende-zu-Ende wurde gegen zwei GreenMail-Server mit echtem imapsync getestet.

## 7. Bekannte Limitierungen / TODOs

- **Keine Authentifizierung** – siehe Warnung oben. Nur lokal betreiben.
- Nur Benutzer und Passwort, kein OAuth2 (Microsoft 365, Google).
- Keine zeitgesteuerten Jobs; Jobs starten nur manuell.
- Kein CSV-Massenimport.
- imapsync wird beim Build vom GitHub-`master` geladen. Für reproduzierbare Builds die Build-Arg `IMAPSYNC_URL` auf eine feste Version setzen.
- Der Fortschritt basiert auf den Nachrichtenzahlen von Host1 und ist bei `--folder`/`--include`-Filtern nur ungefähr.
- Bei `--dry`, `--justfolders` oder sehr schnellen Läufen gibt es kaum Zwischenstände.
- Freitext-Zusatzoptionen werden ungeprüft an imapsync übergeben.

## Lizenz

[MIT](LICENSE) – gilt für den Code dieses Repos. imapsync selbst wird beim Docker-Build von [github.com/imapsync/imapsync](https://github.com/imapsync/imapsync) geladen und steht unter seiner eigenen Lizenz (NOLIMIT Public License). Es ist nicht Teil dieses Repos, aber im veröffentlichten Backend-Image enthalten.

## Tipps für bestimmte Server

- **Proton Mail Bridge als Quelle:** `All Mail`, `Starred` und `Labels/…` sind nur Ansichten auf vorhandene Mails. Über *Ordner ausschließen* `^All Mail$`, `^Starred$`, `^Labels/` eintragen, sonst entstehen Duplikate.
- **iCloud als Ziel:** Ordnernamen mit Leerzeichen am Ende werden abgelehnt („excess whitespace“). Die Option *Leerzeichen in Ordnernamen entfernen* aktivieren. Nachrichten über ca. 30 MB lehnt iCloud ab (`TOOBIG`); mit *Max. Nachrichtengröße* = `30000000` werden sie ohne Fehler übersprungen und müssen manuell gesichert werden.
