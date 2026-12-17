# Flusso CI del prodotto

Parte su ogni pull request verso `dev` e `main` e su ogni push su `dev` e `main`, dal `ci.yml` del
prodotto. Otto job più il gate. Dopo `discover`,
`pr-checks`, `lint`, `test` e `security-scan` partono in parallelo; `build` ed `verify` solo su push.
`standards` non dipende da `discover` e parte subito.

```mermaid
flowchart LR
    D[discover] --> P[pr-checks]
    N[standards] --> OK
    D --> L["lint<br>× componente"]
    D --> T["test<br>× componente"]
    D --> S["security-scan<br>× componente"]
    L --> B["build<br>× componente, solo push"]
    T --> B
    S --> B
    B --> E["verify<br>solo push"]
    P --> OK[gate]
    E --> OK
```

Chi fa partire cosa, in ordine di tempo, è nel [README](../README.md#ci).

## Stazioni

| Stazione | Quando | Fallisce se | Artifact |
|---|---|---|---|
| `discover` | sempre | `product.yaml` o un `component.yaml` non rispetta le convenzioni | - |
| `pr-checks` | solo PR | branch, `Closes` / `Part of`, definizione di fatto, codici dei test o `FROM` non conformi (CHK-001, 005, 008, 019) | - |
| `standards` | sempre | manca la copia delle norme o è diversa da `standards/STANDARDS.md` di questa versione; sulle PR, un commit non rispetta il formato | - |
| `lint` | × componente | un comando di lint fallisce (CHK-012); girano comunque tutti | `lint-<componente>` (30 giorni) |
| `test` | × componente | mancano sia `tests/unit` sia `tests/integration`, un test fallisce, la copertura è sotto `copertura_minima` (CHK-010, 011) | `test-<componente>`: `junit.xml`, `coverage.xml` |
| `security-scan` | × componente | vulnerabilità CRITICAL con fix, un segreto, misconfigurazione HIGH o CRITICAL (CHK-015, 016) | `security-scan-<componente>` |
| `build` | × componente, solo push | file di `experiments/` o `notebooks/` nell'immagine (CHK-009), vulnerabilità CRITICAL con fix nell'immagine (CHK-017) | `security-scan-<componente>-image`, `sbom-<componente>` (CHK-018), `artifacts-<componente>` |
| `verify` | solo push | un servizio non è pronto entro 300 secondi, un test di sistema fallisce o non ce ne sono (CHK-002) | `verify`: `junit.xml`; `artifacts`: `artifacts.txt` |
| `gate` | sempre | almeno un job è fallito o annullato; quelli saltati non contano | - |

Dove non è scritto altro gli artifact durano 90 giorni. Sono le prove che la [release](cd.md#release)
recupera dal run: il tag di una versione va quindi messo su un commit di `main` con un run `ci` più
recente di 90 giorni.

- `build` pubblica `ghcr.io/h-ealth/<repo>/<componente>:sha-<short>` solo dopo i suoi controlli;
  `artifacts.txt` ha una riga `ref@digest` per componente.
- Un rischio accettato va in `<componente>/.trivyignore`, con il riferimento all'anomalia (HE-SOP-006).
  Un segreto trovato va ruotato subito (HE-SOP-012 par. 2).
- `experiments/` e `notebooks/` si tengono fuori dall'immagine con `.dockerignore`.

## `ci.yml` del prodotto

Il prodotto chiama il flusso già composto, `product-ci.yml`: un solo job, che al suo interno esegue le
stazioni del diagramma. Il job concede l'unione dei permessi delle stazioni; dentro il flusso ogni
stazione tiene solo i suoi.

```yaml
name: ci
on:
  pull_request:
    branches: [dev, main]
    types: [opened, synchronize, reopened, edited]
  push:
    branches: [dev, main]

permissions: {}

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  ci:
    uses: H-EALTH/shared-workflows/.github/workflows/product-ci.yml@v0.2.0
    permissions: { contents: read, pull-requests: read, packages: write }
```

- Il file deve chiamarsi `ci.yml`: è da quel nome che `promote` ritrova il run al momento della release.
- `product-ci` accetta `python-version` (default `3.12`) e `node-version` (default `22`), passate a
  `lint`, `test` e `verify`.
- Nella protezione dei branch il controllo da richiedere è `ci / gate` (job del chiamante, poi `gate`).
- Un repository che non è un prodotto (nessun `product.yaml`, altre fasi) non usa `product-ci`: compone
  le stazioni che gli servono, ognuna con `uses: ...@<tag>` e i suoi permessi.

## Manifest

### `product.yaml`, nella radice

```yaml
codice: SO                                   # prefisso dei documenti QMS: SO-ARC-001, SO-REC-001, SO-REC-002
tag: so-ulss2                                # prefisso del tag: so-ulss2-vX.Y.Z (HE-SOP-004 par. 2.1)
copertura_minima: 80                         # soglia di test.yml, in percento (HE-TPL-003 par. 4)
```

Tre chiavi, tutte obbligatorie, nessun'altra.

### `component.yaml`, in ogni cartella componente

```yaml
kind: python     # python | node
arc: ARC-002     # codice del componente in docs/architecture/<codice>-ARC-001.md
```

- `kind` sceglie i passi di `lint` e `test` e i file obbligatori (tabella sotto).
- `arc` deve essere la prima cella di una riga della tabella dei componenti di
  `docs/architecture/<codice>-ARC-001.md`, copia nel repository della tabella di HE-TPL-018 par. 2
  (l'originale controllato resta su Drive). Lo stesso file serve a `pr-checks` e `qms-records` per i
  nomi `test_arc_nnn_...`.
- Il nome del componente è il nome della cartella: minuscolo, unico, è anche il nome dell'immagine.

| `kind` | lint | test | File obbligatori |
|---|---|---|---|
| `python` | `ruff check`, `ruff format --check`, `mypy .` | `pytest tests/unit tests/integration` con `--cov-fail-under` | `Dockerfile`, `pyproject.toml`, `requirements-dev.txt` (ruff, mypy, pytest, pytest-cov) |
| `node` | `npm run lint`, `npm run typecheck` | `npm test -- tests/unit tests/integration` (vitest run, `@vitest/coverage-v8`) | `Dockerfile`, `package.json`, `package-lock.json` |

In `pyproject.toml` conviene `[tool.coverage.run] omit = ["tests/*"]`, altrimenti i test contano nella
copertura.

## Test di sistema

`verify` avvia il prodotto intero con le immagini appena pubblicate da `build` e lo prova da fuori.
Tutto sta in `tests/system/`, nella radice del prodotto:

| File | Contenuto |
|---|---|
| `compose.yaml` | i servizi del prodotto. Ogni immagine è una variabile `IMAGE_<COMPONENTE>` e ogni servizio ha un `healthcheck`: `verify` aspetta che siano tutti pronti |
| `seed.sh` | facoltativo: carica i dati di prova. Solo dati sintetici, mai dati di paziente |
| `requirements.txt` | dipendenze dei test |
| `test_*.py` | test `pytest` con il codice del requisito nel nome: `test_req_012_...` |

`IMAGE_<COMPONENTE>` è il nome del componente in maiuscolo, con `-` e `.` sostituiti da `_`: il
componente `api-gateway` diventa `IMAGE_API_GATEWAY`. Il valore è il `ref@digest` dell'immagine.

```yaml
services:
  api:
    image: ${IMAGE_API}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
```
