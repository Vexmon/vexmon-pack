# Regole Vexmon per agenti AI e sviluppatori

Questa repo fa parte dell'org `Vexmon`. Le regole complete sono in `Vexmon/.github-private` → `STANDARD.md`. Qui sotto le regole che valgono sempre.

## Prima di mettere un jar sul server

1. Aumenta `mod_version` in `gradle.properties`. Non caricare mai due jar diversi con la stessa versione.
2. Fai commit e push su `main`. Il jar sul server deve venire da un commit pushato.
3. Crea il tag `v<mod_version>` sul commit del jar e pushalo: `git tag v1.2.3 && git push origin v1.2.3`.
4. Se la repo è una libreria (vexcore, vexlibs, vexphone, vexleaderboard): `./gradlew publish` su `repo.coralmc.it`.
5. Solo dopo carica il jar sul server.

Un jar senza commit e tag corrispondenti è un errore: chi ricompila dal repo rimette sul server codice vecchio.

## Dipendenze

- Le librerie nostre arrivano da `https://repo.coralmc.it/releases` (group `it.vexmon`). Credenziali `mavenUser` e `mavenPassword` nel `gradle.properties` della home, mai in quello del progetto.
- Non usare jar locali (`libs/`, `dependencies/`, `../altra-repo/build/libs`) per le librerie nostre.
- Mod di terzi: Maven pubblico (Cobblemon e Impactor su `maven.impactdev.net`, Modrinth Maven `maven.modrinth:<slug>:<versione>`).

## Cosa non va nel repo

- Jar compilati, cartelle `build/`, `logs/`, `out/`, `.gradle/`, `.idea/`, `.claude/settings.local.json`, `graphify-out/`.
- Password, token, webhook, stringhe di connessione: usa variabili d'ambiente o config sul server.
- Nomi dei nodi o id dei server. Scrivi solo "nuova season" e "vecchia season".

## Branch e documentazione

- `main` contiene il codice della nuova season. Lavoro nuovo in `feat/<descrizione>`, correzioni in `fix/<descrizione>`. Merge in `main`, poi cancella il branch. Niente nomi di persone nei branch.
- Il mod id non cambia mai: sposterebbe config e dati dei giocatori.
- Aggiorna `README.md` (italiano) quando cambi comandi, permessi, config o build.
