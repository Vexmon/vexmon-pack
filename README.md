# Vexmon Pack (`vexmon-pack`)

Manifest del modpack client Vexmon: mod, config e file che il launcher scarica.

Questo è il branch `nuova-season`: il Vexmon Client della nuova season. Il launcher vecchio legge solo `main` (vecchia season), quindi non vede questo branch. Quando la vecchia season chiude, `nuova-season` sostituisce `main`.

## Cosa fa

La repo contiene tre manifest JSON, uno per edizione. Il launcher nuovo (`vexmon-launcher`, branch `tauri-rewrite`) li legge e scarica mod, resource pack, shader e file di config. Ogni file ha URL e hash SHA512. Mod, resource pack e shader arrivano dal CDN di Modrinth. Menu, config e jar non su Modrinth sono serviti da `raw.githubusercontent.com` da questo branch.

## Stato

| | |
|---|---|
| Versione | `2.0.0` (`modpackVersion`) |
| Minecraft | 1.21.1, Fabric Loader 0.20.1 |
| Cobblemon nel pack | `1.8.4+1.21.1` (stessa versione del server) |
| Usato da | launcher nuovo, non ancora rilasciato |

## Origine

Interna.

## Contenuto

| File | Cosa contiene |
|---|---|
| `modpack-light.json` | LIGHT: PC deboli. Niente shader né effetti pesanti, distanza 8 |
| `modpack.json` | NORMAL: shader scaricati ma spenti (tasto K), distanza 12 |
| `modpack-pro.json` | PRO: shader accesi al primo avvio, distanza 16, animazioni e grafica in più |
| `files/config/fancymenu/` | Main menu "Vexmon Client", schermata di caricamento, sfondi |
| `files/yosbr/<edizione>/` | Impostazioni di primo avvio: `options.txt` e config delle mod. YOSBR non sovrascrive le scelte del giocatore |
| `files/mods/` | Jar non presenti su Modrinth: `vexlibs`, `pokeclash-ui`, `ranked_hub` |

Ogni manifest ha quattro chiavi:

- `modpackVersion`: versione del pack.
- `mods`: mod obbligatorie (`name`, `filename`, `url`, `sha512`).
- `optionalMods`: mod opzionali, con `enabledByDefault` e `description`.
- `extraFiles`: file copiati nella cartella del gioco (`path`, `url`, `sha512`, `updatable`).

## Generare i manifest

Non si modificano a mano. Lo script `progetti/modpack-client/strumenti/genera_manifest.py` della repo `Vexmon/vexmon-hq` genera manifest e `files/`. Lista mod, edizioni e motivi delle scelte sono nel `README.md` di `progetti/modpack-client/`.

```
python strumenti/genera_manifest.py lavoro/plan.json lavoro/server-jars pacchetto <clone di vexmon-pack> --versione 2.0.1
```

A ogni cambio aumenta `--versione` (`modpackVersion`): il launcher aggiorna solo se la versione cambia.

## Branch

| Branch | Uso |
|---|---|
| `main` | Vecchia season: manifest letti dal launcher vecchio. Non toccare finché la vecchia season è aperta |
| `nuova-season` | Nuova season (Vexmon Client), letto dal launcher nuovo |

## Maintainer

ytnoos
