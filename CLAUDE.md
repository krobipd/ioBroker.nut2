# CLAUDE.md — ioBroker.nut2

## Projekt

**ioBroker NUT Monitor** — Überwacht USV-Geräte über das Network UPS Tools (NUT) Protokoll. Persistente TCP-Verbindung, Multi-UPS per Instanz, dynamische State-Erstellung.

- **GitHub:** https://github.com/krobipd/ioBroker.nut2
- **npm:** https://www.npmjs.com/package/iobroker.nut2
- **Repository:** im Latest-Verzeichnis seit 2026-08-13 (PR #6373), im Stable seit 2026-09-22 (Erstaufnahme 0.16.0, PR #6713).
- **Sentry:** `common.plugins.sentry` mit der gemeinsamen power-dreams-Adresse (ab v0.8.0, wie die übrigen Adapter) — kein eigenes npm-Paket, das Werkzeug kommt über den js-controller. README-Abzeichen + `## Sentry`-Abschnitt sind gate-erzwungen.
- **Runtime-Deps:** nur `@iobroker/adapter-core` (TCP via Node.js built-in `net`)

## Architektur

```
src/main.ts                     → NutAdapter (Lifecycle, Polling, onStateChange für Commands/SetVar)
src/main.test.ts                → Adapter-Tests mit Fake-Client
src/lib/
├── nut-client.ts               → NUT TCP Client (persistent, command queue, reconnect, keepalive, TRACKING, auth, redactForLog für Credential-Echo)
├── nut-client.test.ts           → Mocked net.Socket tests
├── state-manager.ts            → ioBroker state CRUD (device/channel/state, createdIds-Cache, legacy cleanup, cleanupDeprecatedInfoStates, enrichStateMetadata, nutVarToStateId/nutVarToReadableName, sanitizeUpsName)
├── state-manager.test.ts
├── type-detector.ts            → NUT variable → ioBroker type/role/unit Mapping
├── type-detector.test.ts
├── status-parser.ts            → ups.status → 19 booleans + severity (0-4) + display string
├── status-parser.test.ts
├── coerce.ts                   → errText + Boundary-Validators (host, port, pollInterval, commandTimeout, parseNotifyTrigger)
├── coerce.test.ts
├── message-router.ts           → onMessage-Dispatcher (checkConnection + auth test, default-Branch-Contract)
├── message-router.test.ts
├── i18n.ts                     → tName(key) Wrapper über I18n.getTranslatedObject() (adapter-core I18n-Framework)
├── i18n.test.ts
├── inventory-guards.test.ts    → Wächter über test/objects.inventory.json (Frische, Erklärungsstil)
├── device-icons.ts             → device.type → admin/icons/*.svg als data:-URI (Flotten-Rezept CLAUDE_PATTERNS.md)
├── device-icons.test.ts
├── catalog-completeness.test.ts → Katalog gegen test/nut-names-2.8.5.json (nut-names.txt + cmdvartab)
└── types.ts                    → TypeScript Interfaces + NUT-Konstanten
admin/i18n/<lang>.json          → Single-Source-of-Truth für UI- + State-Translations (1041 Keys × 11 Sprachen)
admin/icons/*.svg               → Geräte-Piktogramme (ups, pdu, scd, psu, ats)
```

## Design-Entscheidungen

1. **Kein `node-nut` Dependency** — eigener NUT Client.
2. **Multi-UPS per Instanz** — via `LIST UPS` — alle UPS eines NUT-Servers automatisch entdeckt
3. **Persistente TCP-Verbindung** — behebt den Per-Poll-Reconnect-Overhead des alten Adapters
4. **Strikte Zahl-Heuristik** — statt GET TYPE — GET TYPE ist unzuverlässig (Eaton markiert alles als NUMBER).
5. **Status-Flags als einzelne Booleans** — 19 Flags (`status-parser.ts:STATUS_CATALOG`, single source); `severity` bleibt leer, wenn der Status keine Stromquelle nennt (#58).
6. **Commands hinter Safety-Gate** — `enableCommands` Checkbox verhindert versehentliches `load.off`.
7. **Network-Interface-Selector** — govee/hassemu-Pattern, wichtig für Multi-Homed-Server
8. **Dot-Depth-Sortierung** — Variables nach Punkttiefe sortiert, damit Parent-States vor Children existieren (battery.charge vor battery.charge.low)
9. **Dots→Dashes nach Channel** — `battery.charge.low` → stateId `ups0.battery.charge-low`.
10. **Abgelehnte Zugangsdaten trennen nichts** (#32) — einmal warn, das Lesen läuft weiter, `info.connection` bleibt true.
11. **Per-UPS info.reachable** — `indicator.reachable` Boolean mit `statusStates.onlineId` auf Device-Objekt (beszel-Pattern); `reachable` heißt „antwortet die USV / Daten frisch“ und ist bewusst nicht `online`, weil `status.online` das OL-Flag (am Netz) ist.
12. **Legacy-Cleanup** — `pruneObjectTree()` löscht Root-Level-Orphans (alter Adapter) und v0.1.0-Dot-Style-Objekte in einem Pass; **ein Punkt-Stil-Objekt ist ein UMZUG, kein Wegfall** (v0.12.0): `ups0.battery.charge.low` ist derselbe Datenpunkt wie `ups0.battery.charge-low`, die Aufzeichnung des Nutzers geht vor dem Löschen auf den Nachfolger über (`carryRecording`; existiert er noch nicht, wartet sie in `pendingRecording`, bis der erste Poll ihn anlegt), ebenso bei den Umbenennungen `info.online`→`info.reachable` und `status.highEfficiency`→`status.ecoMode` in `cleanupDeprecatedInfoStates`.
13. **STARTTLS** — opt-in `useTls` verschlüsselt die Verbindung (Credentials sonst Klartext).
14. **Unified Retry-Loop im Client** — `start()` besitzt EINE Schleife: retryt den initialen Connect, reconnectet bei Drops, stoppt gelb bei TLS-Config-Fatal (`onFatal`).
15. **charging/discharging auch aus `battery.charger.status`** — USVen ohne CHRG/DISCHRG-Flags (z.B. Eaton Ellipse ECO, Apollon77-Issues #168/#97) füllen die Booleans über `battery.charger.status` (charging/discharging)
16. **`driver.flag.*` → read-only Boolean** — NUT-core on/off flag (`enabled`/`disabled`/`0`/`1` via `parseFlagValue`); read-only erzwungen, weil das einzige schreibbare (`allow_killpower`, `ST_FLAG_NUMBER`) ein `1/0`-SET-Token bräuchte, das der Boolean-Schreibpfad (yes/no) nicht trägt.
17. **on/off + enabled/disabled bleiben Enums (`common.states`), NICHT Boolean** — sie tragen keine Einheit, eine alte wird beim ersten Kontakt entfernt (#71) — `onStateChange` mappt Boolean hart auf `yes`/`no`; ein Boolean-on-the-wire bräuchte per-Variable-Vokabular (`on` statt `yes`) → würde SET VAR für diese Variablen still brechen (die F1-Klasse).
18. **UPS-Namen-Sanitisierung** — `sanitizeUpsName` filtert Objekt-ID-verbotene Zeichen auf `[A-Za-z0-9_-]`; `discoveredUps` ist auf die sanitisierte ID gekeyt, der echte NUT-Name bleibt im Wert und wird für JEDEN Protokoll-Aufruf (LIST VAR/RW/ENUM/RANGE/CMD, INSTCMD, SET VAR) genutzt, und zwei Namen, die auf dieselbe ID kollabieren, werden disambiguiert (`…-2`) + gewarnt.
19. **Poll als setTimeout-Kette** — `scheduleNextPoll` plant den nächsten Poll erst nach Abschluss des vorigen (kein Overlap statt fixem `setInterval`); `pollTimer` bleibt zwischen Ticks definiert, damit der `armPollTimer`-Idempotenz-Guard + die post-connect-Recovery-Re-Entry halten, und `onUnload` räumt ihn per `clearTimeout` ab.
20. **Credential-Redaction im Log** — `redactForLog` maskiert `USERNAME`/`PASSWORD` im Debug-Command-Echo (beides `protectedNative`/`encryptedNative`); der Wire-Write bleibt unredacted

21. **Nichts steht auf grün, wenn niemand liest (v0.8.0/v0.9.0)** — `<usv>.info.reachable` trägt via `statusStates.onlineId` das Symbol am Geräteobjekt, und ioBroker hält den letzten Wert ewig.
22. **Zusammenfassung `info.upsTotal`/`upsReachable`/`allUpsReachable` (v0.9.0)** — Flotten-Einheitlichkeit mit beszel; „reachable" statt „online", weil `status.online` schon das Netzstrom-Flag ist; **statische `instanceObjects`** (existieren ab Installation, kein Erzeugen beim ersten Schreiben), Namen aus `admin/i18n` über `sync-iopackage-from-i18n.py`, geschrieben nach jedem Poll (`writeUpsSummary(total, reachable)`); `allUpsReachable` ist bei **0 von 0 falsch**, und beim Beenden fällt nur der Erreichbar-Teil auf 0, `upsTotal` bleibt stehen.

24. **`notify`-Trigger — die upsmon-Klingel (Issue #14, FernetMenta)** — NUT hat KEINEN Server-Push (net-protocol.txt 2.8.5 komplett geprüft: jede upsd-Zeile ist Antwort auf einen Befehl; auch TRACKING/FSD sind Poll).

25. **USV-Liste bei JEDEM Poll (v0.11.0)** — `LIST UPS` ist ein billiger Befehl gegen den upsd-RAM-Cache; der Poll holt ihn als erstes: eine neue USV löst sofort `discover(upsList)` aus, eine fehlende erst nach der Karenz aus #63 (`missingPolls`).
26. **`onStateChange` — adapter-eigene Kanäle und Wert-Grenze (v0.11.0)** — `<usv>.info.*` (reachable, notify) und `<usv>.status.*` (geparste Flags) sind KEINE NUT-Variablen; ein Write dorthin (Skript, REST-API) endet mit debug, nicht als `SET VAR`, das upsd mit `VAR-NOT-SUPPORTED` und einer Fehlerzeile quittiert, und vor dem `SET VAR` steht eine API-Grenze: nur boolean/number/string gehen auf die Leitung, `null`/Objekt werden mit warn verworfen.
27. **Protokoll-Token-Wächter im Client (v0.11.0)** — `tokenError()` prüft jeden unquoted Wire-Parameter (USV-Name, Variablen-Name, Befehlsname, INSTCMD-Parameter) auf leer / Whitespace / `"` / `\` / `#` / `=` und wirft `NutInputError`, bevor `LIST VAR/RW/CMD/ENUM/RANGE`, `GET VAR/DESC/CMDDESC/TRACKING`, `SET VAR`, `INSTCMD`, `LOGIN` ihn senden.
28. **`ready` ≠ `connected` im Client (v0.11.0)** — `connected` steht ab TCP-Aufbau, `ready` erst nach vollständigem `connect()` (inkl. STARTTLS); der `close`-Handler entscheidet an `ready`, ob eine Verbindung verloren ging (Reconnect) oder ein Verbindungsversuch scheiterte (das regelt `handleConnectFailure` — Backoff oder fatal).
29. **Bestätigungsbefehle verlangen `OK` (v0.12.0)** — `sendOk()` für `USERNAME`, `PASSWORD`, `LOGIN`, `LOGOUT`, `SET VAR`, `INSTCMD`, `STARTTLS`, `SET TRACKING`: gültig ist nur eine Zeile `OK` (auch `OK STARTTLS`, `OK TRACKING <id>`); jede andere Nicht-`ERR`-Zeile ist `UNEXPECTED-RESPONSE`, Datenbefehle (`GET VAR` → `VAR …`) parsen ihre Zeile selbst.
30. **Kein dauerhaftes `LOGIN` auf der Betriebsverbindung** (#32) — `LOGIN` braucht im `upsd.users` `upsmon secondary` (oder `upsmon primary`), `actions = SET`/`instcmds` allein erlauben es nicht; upsd antwortet bei falschem Passwort und bei fehlendem upsmon-Recht identisch `ACCESS-DENIED` (`user.c:306/311`), deshalb nennt `authFailureText()` beide Ursachen.
31. **Objekt ändern heißt zusammenführen, nie löschen — und der Adapter besitzt Name und Beschreibung (v0.12.0, Shelly-Vorbild, [[reference_iobroker_objekt_aendern_ohne_loeschen]])** — kein `preserve: common.name` (weder am Gerät noch am Datenpunkt, auch nicht beim Anreichern): Name und Beschreibung gehören dem Adapter wie Typ und Rolle, eine Umbenennung im Objektbaum wird beim nächsten Abgleich zurückgesetzt (krobi 2026-09-02: der Platz des Nutzers ist `0_userdata`), und die Aufzeichnung (`common.custom`) ist die ausdrückliche Ausnahme: sie gehört dem Nutzer und zieht bei einem Umzug mit (Design #12).
32. **Zugangsdaten werden GEPRÜFT, aber nicht dauerhaft angemeldet (v0.13.0, krobis Entscheidung 2026-09-02 nach der Praxis-Recherche)** — die Betriebsverbindung sendet nur `USERNAME`/`PASSWORD` (die braucht der Schreibpfad); die PRÜFUNG läuft bei jedem (Wieder-)Verbinden auf einer **kurzen zweiten Verbindung**, die nach `LOGIN` sofort zerstört wird (`verifyCredentials`, mit denselben `clientOptions()` wie die Betriebsverbindung); abgelehnte Zugangsdaten stoppen nichts — der Abfragezyklus läuft weiter, nur Schalten/Schreiben scheitert —, und die Befehlstasten hängen an `credentialsSent`, NICHT an `authenticated`.
33. **Der Transport steht im Ergebnis (v0.12.0)** — Verbindungstest: „Connected via TLS, logged in as …" / „Connected unencrypted — …"; Startzeile: `(logged in as <user>|no credentials, TLS|unencrypted)`.
34. **Jeder Datenpunkt erklärt sich — `common.desc` als Übersetzungsobjekt (v0.13.0, Flottenstandard 2026-09-02)** — `tDesc(key)` aus `admin/i18n`, 372 Erklärungen in 11 Sprachen: Kanäle, adapter-eigene Datenpunkte, die 19 Statusflags (Schlüssel abgeleitet: `flagOnline` → `descFlagOnline`), 70 Befehle (`cmdBeeperMute` → `descCmdBeeperMute`) und die NUT-Variablen aus `VAR_DESC_I18N`, bei denen der Name allein raten lässt; wo der Name alles sagt, bleibt `desc` leer, und das Flotten-Gate D08 verlangt für jeden Datenpunkt im Inventar eine Erklärung oder einen begründeten Eintrag in `test/self-explaining.json`.
35. **User-sichtbare WERTE folgen der Systemsprache (v0.13.0)** — `common.states` ist in ioBroker eine reine Zeichenketten-Abbildung, dort geht kein Übersetzungsobjekt: die Labels werden deshalb beim Schreiben über `tText()` (= `I18n.translate`, Systemsprache) aufgelöst.
36. **Aufräum-Runde des Vollaudits (v0.13.0)** — (a) `onUnload` verabschiedet sich IMMER mit `shutdown()`; (b) abgelehnte Zugangsdaten warnen **einmal**, dann debug, Erholung als info; (c) `ensureObject` schreibt mit `extendObject` statt `setObjectNotExists`; (d) `detectType` trimmt den Rohwert an der Grenze; (e) `*.timer.{shutdown,start,reboot}` zeigt `-1`/`NotActive` als leer und `CountdownExpired` als 0; (f) Servertext als Name läuft über `tRaw()`, ohne `desc` in der `ups.conf` heißt das Gerät wie die USV statt „Description unavailable“.

37. **Die Manifest-Objekte werden bei JEDEM Start neu angewandt (v0.14.0)** — `StateManager.refreshInstanceObjects()`, gerufen in `onReady` nach `I18n.init`, schreibt Name und Beschreibung der sechs `instanceObjects` einzeln ausgeschrieben per `extendObject`, weil js-controller beim Adapter-Start selbst `_createInstancesObjects` → `_extendObjects` mit `preserve: { common: ["name"], native: true }` ruft (`@iobroker/js-controller-adapter@7.2.2`) und eine Umbenennung sonst nur Neuinstallationen erreicht.
38. **Die CA-Datei wird nur gelesen, wenn sie gebraucht wird (v0.14.0)** — `loadTlsCa()` kehrt bei `tlsRejectUnauthorized = false` mit einer `debug`-Zeile zurück.
39. **`enrichStateMetadata` übersetzt die Wertelisten selbst (v0.14.0)** — die aus `LIST ENUM` gewonnenen Werte laufen dort durch `localizeStates`.
40. **Der Verbindungstest erzählt dieselbe Geschichte wie der Adapter (v0.14.0)** — abgelehnte Zugangsdaten sind nach Design #32 **kein** Fehlerfall: der Test antwortet mit `{ result: … }` („verbunden, aber Zugangsdaten abgelehnt — Lesen geht"), nicht mit `{ error: … }`; ein Nicht-Auth-Fehler an derselben Stelle bleibt ein Fehler, und dessen Text wird an der **Router-Grenze** übersetzt (`testFailed`), NICHT in `authFailureText()`, weil die Funktion auch Logzeilen speist und das Log Englisch bleibt.
41. **`dropCacheUnder` räumt ALLE Erinnerungen an eine USV (v0.14.0)** — nicht nur `createdIds`/`nutNames`, sondern auch `fallbackNames`, `pendingRecording` und die (jetzt je USV gekeyten) `warnedGarbageVars`.

42. **Der WERT weicht dem Typ des angelegten Datenpunkts (v0.15.0)** — `ensureState` schreibt das Objekt einmal pro Laufzeit (`createdIds`), und #16 verbietet ausdrücklich, den Typ zwischen zwei Polls umzuschreiben; ein Messwert ohne Zahl bleibt ein leerer Zahl-Datenpunkt (#67).
43. **Ein abwesender NUT-Server ist kein Fehler, sondern ein Zustand (v0.15.0)** — der Client wirft für „nicht verbunden"/„Verbindung geschlossen"/„Verbindungsaufbau überfällig" `NutConnectionError`, für ein Kommando-Zeitlimit `NutTimeoutError`; `classifyError` entscheidet an der **Klasse**, nicht am Meldungstext, und beim Herunterfahren schweigt der Poll (`unloaded` → debug).
44. **`min`/`max` und eine Werteliste können wieder VERSCHWINDEN — aber nur, wenn wirklich etwas weggefallen ist (v0.15.0, umgebaut 2026-09-12)** — sie stammen allein aus `LIST RANGE`/`LIST ENUM` und dem eigenen Katalog.

45. **Punktlose Variablen: die Annahme war falsch, der Zweig widersprüchlich (v0.15.0)** — eine punktlose Variable (nur von Fremdservern, NUT 2.8.5 hat keine) ist beschreibbar, weil `onStateChange` ihren Namen über `nutNameForState` findet, und sie darf nicht wie ein Kanal heißen: die drei adapter-eigenen Kanäle und jedes erste Segment der dotted Variablen desselben Laufs sind gesperrt, mit einer einmaligen Warnung.
46. **Zugangsdaten haben eine Grenze wie jedes andere Wire-Argument (v0.15.0)** — der Token-Wächter aus #27 deckte USV-, Variablen- und Befehlsnamen, aber ausgerechnet nicht `USERNAME`/`PASSWORD`.
47. **Eine Quelle für die Client-Optionen, ein Durchgang durch den Objektbaum (v0.15.0)** — `nutClientOptionsFrom(config)` in `coerce.ts` liefert die fünf konfigurationsabhängigen Felder für **alle drei** Clients (Betrieb, Zugangsdaten-Probe, Verbindungstest), ein Paritätstest hält den Router daran, und `pruneObjectTree` holt EINEN Namensraum-Abzug für alle Aufräum-Durchgänge (zuerst die Geräte, dann Waisen und Punkt-Stil).
48. **Das Objekt-Inventar ist die Datenpunkt-Prüfung ohne Server (v0.15.0)** — `npm run test:inventory` startet den Adapter im Wegwerf-js-controller gegen einen **Fake-`upsd` im Mocha-Prozess** (kein Werkzeug-Naht im Produktivcode, nichts verlässt die Maschine) und schreibt `test/objects.inventory.json`, mit beiden Sicherheitsschaltern offen (sonst fehlten Befehlstasten und beschreibbare Variablen); `test:inventory` baut nicht, von Hand gehört `npm run build` davor.

## NUT-Protokoll Referenz

- **Autoritative Quelle (Standard-Verifikation): NUT 2.8.5 Release-Quelle.** `docs/new-drivers.txt` = dokumentierte `status_set`-Werte; `docs/nut-names.txt` = Instant-Commands. Flag-/Command-Katalog treiber-agnostisch hiergegen verifiziert (NICHT gegen ein einzelnes Gerät). `grep -rhoE 'status_set\("[^"]+"' drivers/` für den realen Token-Satz
- Live-Sample zum Gegenprüfen: ein reales Eaton PRO 1600 (51 Variablen) — nur Test-Sample, NICHT als Standard-Referenz
- Port: 3493/TCP, ASCII-Zeilenprotokoll
- Auth: `USERNAME <user>` → `PASSWORD <pass>` → `LOGIN <ups>` (upsd prüft die Zugangsdaten ERST bei LOGIN/SET/INSTCMD/FSD — `server/netuser.c` speichert nur; `LOGIN` braucht `upsmon`-Recht im `upsd.users`; ein LOGIN je Verbindung)
- 23 Error-Codes in `types.ts:NUT_ERRORS`

## Design-Entscheidungen (Fortsetzung)

49. **Die Variante behält ihr Kennzeichen — sonst heißen drei Phasen gleich (v0.15.0)** — `varTranslation` stellt einer Variante den Marker voran, den `splitVariant()` zusammen mit dem Basisnamen aus EINEM Durchgang liefert (`withVariantMarker()`, in der Form des unübersetzten Rückfalls: `L1 …`, `1 2 …`), die Erklärung bleibt ohne Marker, und Befehle wie `outlet.n.load.off/on/cycle` laufen über denselben Weg (`commandCatalogEntry`).

50. **Zugangsdaten in der Test-Fixture müssen VERSCHLÜSSELT im Instanzobjekt liegen (v0.15.0)** — `username`/`password` stehen in `encryptedNative` (Wurzelebene von `io-package.json`, laut `@iobroker/types` genau dort richtig), also **entschlüsselt js-controller sie beim Start**.

51. **Eine Umbenennung nimmt die Raum-/Gewerkzuordnung mit (2026-09-12)** — die drei Stellen, die einen Datenpunkt umbenennen (`info.online`→`info.reachable`, `status.highEfficiency`→`status.ecoMode`, der v0.1.0-Punkt-Stil), tragen mit `carryRecording` (`common.custom`) und `moveEnumsAndDelete` (#71) neben der Aufzeichnung auch die Enum-Mitgliedschaft auf den Nachfolger über.
52. **`ensureUpsDevice` schreibt nur bei geänderter Beschreibung (2026-09-12)** — `discover()` ruft es bei jedem (Wieder-)Verbinden; es schreibt wert-geführt über `descriptionLabels` (nicht über `createdIds`, damit eine am Server ergänzte Beschreibung den Baum weiter erreicht) und leert dabei `fallbackNames`, damit `updateDeviceName` den Hersteller+Modell-Rückfall danach wieder anwenden darf.
53. **`poll()` weist nie ab — auch nicht aus dem eigenen `catch` (2026-09-12)** — auch die zwei Schreibvorgänge im `catch` (`info.connection`, `markAllUpsUnreachable`) sind geschützt, damit `void this.poll()` in der Timer-Kette und im Nachfass-Poll keine unbehandelte Ablehnung erzeugt; der Vertrag ist als Test gepinnt (`poll() resolves even when the states DB rejects every write while it is failing`), nicht per `.catch()` an den Aufrufstellen.
54. **Ein fataler TLS-Fehler stoppt auch den Poll (2026-09-12)** — `onConnectFatal` zerstört den Client für immer, setzt `pollHalted` und räumt den Timer ab, auch wenn der Fehler auf einem **Reconnect** landet (CA-Datei verschoben, Zertifikat abgelaufen — `loadTlsCa()` läuft bei jedem Verbinden); `scheduleNextPoll`/`armPollTimer` prüfen das Flag neben `unloaded`, der Verbindungstest-Knopf bleibt unberührt (eigener Client).
55. **Ein Schreibvorgang auf einen read-only Datenpunkt erreicht die Leitung nicht (2026-09-12)** — `writableVars` hält je USV, was `LIST RW` beim letzten Poll listete; `onStateChange` lehnt alles andere auf `debug` ab statt ein `SET VAR` zu schicken, das upsd mit `READONLY` und einer roten Zeile quittiert.
56. **Drei Härtungen ohne eigene Geschichte (2026-09-12)** — (a) `enrichWritableVars` trennt Protokollaufruf und Objekt-Schreibvorgang in zwei `try`s, ein gescheiterter Schreibvorgang meldet sich mit `warn` und Datenpunkt (`applyMetadata`); (b) jede Schleife über `discoveredUps` mit einem `await` im Rumpf läuft über eine Kopie; (c) `listUps` nimmt eine `UPS <name>`-Zeile auch ohne gequotete Beschreibung (für die Fremdserver aus #45), und Kanal-Kollision und Wertmüll haben getrennte Warn-Gedächtnisse (`warnedChannelCollisions`).

_#58–#78: Belege im Eintrag „2026-09-25 — Audit 2026-09-25 umgesetzt“ der `.claude/dev-history.md`._

58. **Severity nur für die Stromquelle (2026-09-25, E1)** — ohne `OL`/`OB`/`BYPASS`/`FSD` im Status (`OFF` allein, `WAIT`, PDU ohne Status) ist `status.severity` leer (`null`), nie „OK“.
59. **Befehle mit Wert über `commands.execute` (E2)** — Text wie bei `upscmd` (`<befehl> [<wert>]`), gleiche Sperren wie die Tasten, der Befehl muss in `LIST CMD` stehen, der Wert geht durch den Token-Wächter (#27).
60. **upsmon-Anbindung nur per Hilfsskript dokumentiert (E3)** — rest-api `:8093`, `curl -fsS`, sechs `NOTIFYFLAG`; ein Skript überlebt `upsmon` ohne Shell nach NUT 2.8.5.
61. **Kein Credits-Abschnitt (E4)** — die Herkunft (Apollon77s `iobroker.nut`) steht als ein Satz im README-Intro.
62. **Leistung nach D08-Katalog (E5)** — Scheinleistung `value` + `VA`, Wirkleistung `value.power.active` + `W`, `*.percent` `value` + `%`; beschreibbar → `level`.
63. **Verschwundene USV mit Karenz (E6)** — sofort `info.reachable=false`, gelöscht nach 3 Polls ohne sie in `LIST UPS`, beim ersten discover der Laufzeit sofort.
64. **Werte außerhalb `common.states` bleiben unangetastet (E7)** — js-controller 7.2.2 prüft nur `min`/`max`; der Rohwert wird angezeigt.
65. **Keepalive `VER` nach 30 s ohne Befehl (E8)** — upsd trennt einen stummen Client nach 60 s; Antwort und jedes `ERR` darauf werden still verworfen.
66. **Treiber-Rückmeldung per TRACKING (E9)** — `SET TRACKING ON` nach `USERNAME`/`PASSWORD` bei jedem Aufbau, `GET TRACKING` alle 500 ms bis `SUCCESS`/Fehler, höchstens `commandTimeout`; ohne Tracking wie bisher.
67. **Kein Messwert ist ein Zustand, Müll eine Warnung (E10)** — Zustandswörter (`LoadTooLow`, `NA` …) und Leerwerte in einem Zahlfeld → leerer Zahl-Datenpunkt auf debug; jeder andere Nicht-Zahl-Wert → leer + einmal warn je Variable.
68. **Zugangsdaten mit `=` oder Steuer-/Nicht-ASCII-Zeichen werden abgewiesen, `#` nur gewarnt (E11)** — upsd und upsmon kürzen an `#` identisch.
69. **Geräte-Piktogramm je dokumentiertem `device.type` (E12)** — gesetzt in `updateDeviceName` gegen das gespeicherte `common.icon` (Schnappschuss aus `pruneObjectTree`); ein unbekannter Typ lässt das Feld unangetastet.
70. **Netzwerk-Zustände loggen auf debug (Audit 4/23, Flottenregel 2026-09-22)** — Verbindungsverlust, Wiederverbindung, DATA-STALE, DRIVER-NOT-CONNECTED; andere Codes: je USV einmal warn, ein Gesamt-Poll- oder Setup-Fehler einmal error (INVALID-INPUT warn), Wiederholungen debug.
71. **Umbenennen trägt Raum-/Funktionszuordnung über den Master-Helfer (Audit 5)** — `moveWithEnums` liest die Enums, löscht, schreibt dann; eine wegfallende `unit`/`desc` wird per `removeCommonFields` entfernt (D5).
72. **Ein gescheitertes `LIST RW` löscht kein Schreib-Wissen (N19)** — das letzte bekannte bleibt; ändert sich die Schreibbarkeit, werden `write`/Rolle nachgezogen.
73. **Befehlstasten folgen `LIST CMD` in beide Richtungen** — verschwundene Befehle werden gelöscht, eine USV ohne Befehle bekommt keinen Kanal `commands`.
74. **⚠ nach einer Regel** — markiert genau die Befehle, die Strom nehmen, die Last ungeschützt lassen oder den Treiber beenden; ein Katalogtest leitet die Menge ab.
75. **Katalog gegen beide NUT-Register geprüft** — `test/nut-names-2.8.5.json` (nut-names.txt + cmdvartab); jede Variable hat Namen, Erklärung oder begründeten Selbsterklär-Eintrag, jede Einheit wie im Register; `server.*` ausgenommen (nur `GET VAR`).
76. **Fixtures aus Registern und Device Dump Library, nie vom Maintainer-Gerät** — Beschreibungen `ups.conf`-artig, Herkunft in `source`; der Harness wartet auf Werte und Inhaltsruhe, nicht auf eine Zeitspanne.
77. **`GET DESC`/`GET CMDDESC` sind keine Datenpunkt-Erklärung** — Flottenregel „`desc` nie aus einem Laufzeitwert“; die Methoden bleiben Protokoll-Primitive.
78. **SET VAR mit `#` im Wert wird vor der Leitung abgewiesen** — NUT-Treiber melden den Wert unescaped an upsd zurück (`drivers/dstate.c`, SETINFO), upsd verwirft die Zeile samt Tracking; warn + Serverwert zurück.

## Tests (unit inkl. Repo-Standards aus `iobroker-adapter-checks` + package) + `npm run test:inventory` (Objekt-Inventar aus Fixtures; Aufstiegs-Suite mit Raum-Zuordnung und Umzugs-Saat)
