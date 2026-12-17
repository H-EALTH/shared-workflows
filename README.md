# shared-workflows

Workflow GitHub Actions e action riutilizzabili per la CI/CD dei prodotti H-EALTH. I prodotti li chiamano
con il tag completo: `H-EALTH/shared-workflows/.github/workflows/<stazione>.yml@v0.2.1`.

Un prodotto non compone le stazioni a mano: chiama i due flussi già composti, `product-ci.yml` dal suo
`ci.yml` e `product-release.yml` dal suo `release.yml`. Così una scelta che vale per tutti i prodotti si
cambia qui, una volta, e i prodotti la ricevono alzando il tag. Le stazioni singole restano chiamabili
per i repository che non sono prodotti.

## Indice

- [Contesto](#contesto)
- [Flussi](#flussi)
  - [CI](#ci)
  - [Release](#release)
  - [Deploy](#deploy)
- [Workflow](#workflow)
- [Action](#action)
- [Diagrammi](#diagrammi)

Altri documenti:

- [docs/ci.md](docs/ci.md): il flusso CI, le stazioni, `product.yaml` e `component.yaml`
- [docs/cd.md](docs/cd.md): release e deploy, prerequisiti, allegati della Release
- [docs/standards.md](docs/standards.md): le norme di sviluppo, dove stanno e come arrivano in ogni repository

## Contesto

<img src="docs/files/contesto.svg" alt="Contesto di shared-workflows" width="100%">

I numeri sono i tre momenti in cui lo sviluppatore fa partire qualcosa. Il repository del prodotto ha
tre workflow di poche righe, che non contengono passi: chiamano quelli di `shared-workflows`.

1. **PR e push** fanno partire `ci.yml`, che chiama `product-ci`: controlli su ogni pull request; sui
   push anche le immagini, pubblicate su GHCR con il tag `sha-<short>`.
2. **Un tag** `<prefix>-vX.Y.Z` fa partire `release.yml`, che chiama `product-release`: aggiunge il tag
   di versione alle stesse immagini, pubblica il pacchetto `manifests` e crea la Release «candidate»
   con le registrazioni QMS.
3. **A mano**, sul tag, `deploy.yml` chiama `resolve` e `install`: leggono `artifacts.txt` dalla Release
   e installano quelle immagini, per digest, sul cluster di sviluppo.

Le frecce tratteggiate sono letture: `resolve` legge la Release, il cluster scarica le immagini da
GHCR.

I confini di questo repository sono due. Il pacchetto `manifests` su GHCR è ciò che i server
installano: quale versione va su quale server è scritto in `fleet`, e l'installazione è documentata lì
e in `platform`. La Release «candidate» non è una messa in esercizio: quella è il documento HE-TPL-006
firmato, con gli allegati della Release.

## Flussi

### CI

<img src="docs/files/flusso-ci.svg" alt="Flusso: CI" width="100%">

Su una pull request girano solo i controlli: `pr-checks`, `standards`, `lint`, `test`, `security-scan`. Il risultato
è un controllo solo, `ci / gate`, quello richiesto dalla protezione dei branch. Dopo il merge gli stessi
controlli girano di nuovo sul push, poi `build` pubblica le immagini e `verify` avvia il prodotto intero
con quelle immagini ed esegue i test di sistema. Dettagli in [docs/ci.md](docs/ci.md).

### Release

<img src="docs/files/flusso-release.svg" alt="Flusso: release" width="100%">

Un tag su `main` non costruisce nulla: `promote` ritrova il run `ci` verde di quel commit e mette il tag
di versione sulle stesse immagini. `qms-records` ricava le registrazioni dalle prove di quel run ed è
anche l'ultimo controllo: se fallisce, la Release non viene creata. Dettagli in
[docs/cd.md](docs/cd.md#release).

### Deploy

<img src="docs/files/flusso-deploy.svg" alt="Flusso: deploy" width="100%">

Si lancia a mano su un tag che ha già la sua Release. `install` gira su un runner self-hosted dentro il
cluster: è lui a collegarsi a GitHub, il cluster non espone nulla. Dettagli in
[docs/cd.md](docs/cd.md#deploy).

## Workflow

Tutti `on: workflow_call`, tranne `check.yml`.

| Workflow | Flusso | Cosa fa |
|---|---|---|
| `product-ci.yml` | CI | **flusso CI composto**: tutte le stazioni di CI nell'ordine giusto, più il `gate` |
| `product-release.yml` | release | **flusso di release composto**: `discover` → `promote` → `qms-records` → `manifests` → `publish` |
| `discover.yml` | CI, release | legge `product.yaml` e i `component.yaml`, verifica le convenzioni, produce la matrix |
| `pr-checks.yml` | CI (PR) | branch, Closes/Part of, definizione di fatto, codici dei test, FROM pinnati |
| `standards.yml` | CI | copia delle norme di sviluppo identica a `standards/STANDARDS.md`; sulle PR, formato dei commit |
| `lint.yml` | CI | ruff + mypy (python), eslint + tsc (node) |
| `test.yml` | CI | tests/unit + tests/integration, JUnit, copertura con soglia |
| `security-scan.yml` | CI | Trivy sul filesystem: vulnerabilità con fix, segreti, misconfig |
| `build.yml` | CI (push) | immagine locale → contenuto, Trivy, SBOM → push su GHCR `sha-<short>` |
| `verify.yml` | CI (push) | compose con le immagini per digest, dati sintetici, tests/system |
| `promote.yml` | release | tag conforme e su `main`, run ci verde, tag di versione sugli stessi digest |
| `qms-records.yml` | release | registrazioni di HE-TPL-006 dal run ci: `test-report`, `soup`, `traceability` |
| `manifests.yml` | release | pacchetto di installazione per Flux: manifest kustomize fissati ai digest, pubblicati come artefatto OCI |
| `publish.yml` | release | `pull-requests.csv`, Release «candidate» con tutti gli allegati, singoli e in `bundle-<tag>.zip` |
| `resolve.yml` | deploy | Release del tag e il suo `artifacts.txt`, restituisce le immagini per digest |
| `install.yml` | deploy | su un runner self-hosted: digest nell'overlay kustomize, `kubectl apply`, attesa del rollout |
| `check.yml` | - | CI di questo repository: actionlint, ruff, un solo tag nei riferimenti interni, action di terze parti allo SHA |

## Action

In `actions/`, composite, Python 3.12 di sola libreria standard (libreria comune in `actions/_lib/helib.py`).

| Action | Usata da | Output |
|---|---|---|
| `parse-manifests` | `discover.yml` | `product`, `components` (JSON) |
| `validate-pr` | `pr-checks.yml` | esito del job |
| `check-standards` | `standards.yml` | esito del job |
| `collect-test-evidence` | `qms-records.yml` (`test-report`) | `test-report.csv`, `coverage.csv` |
| `build-soup-list` | `qms-records.yml` (`soup`) | `scan-report.csv`, `<PROD>-REC-001_Lista-SOUP.csv`, `soup-diff.csv` |
| `build-traceability-matrix` | `qms-records.yml` (`traceability`) | `<PROD>-REC-002_Matrice-tracciabilita.csv`, `UserNeed_*.md`, `Requisiti_*.md` |
| `collect-release-notes` | `publish.yml` | `pull-requests.csv`, corpo della Release |

## Diagrammi

I sorgenti sono i file `.mmd` in `docs/files/`; gli `.svg` accanto sono generati con
[docs-kit](https://github.com/H-EALTH/docs-kit) e vanno rigenerati quando il sorgente cambia:

```bash
bash ../docs-kit/scripts/genera-docs.sh --diagrams docs/files
```
