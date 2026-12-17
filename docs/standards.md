# Norme di sviluppo

Le norme di sviluppo dell'organizzazione stanno in un file solo,
[`standards/STANDARDS.md`](../standards/STANDARDS.md): lingua, flusso di lavoro, commit, versioni, test,
codice. Sono scritte per i coding agent (Claude Code le legge a ogni sessione) e valgono allo stesso
modo per le persone. Stanno in questo repository perché è l'unico da cui dipendono tutti gli altri:
la norma e il controllo che la verifica hanno la stessa versione.

## Come arrivano in un repository

Ogni repository tiene una **copia** del file in `.claude/rules/standards.md`. Claude Code carica da
solo i file di `.claude/rules/`, quindi non serve citarla nel `CLAUDE.md`. La copia non si modifica:
si aggiorna dalla sorgente.

```bash
# dalla radice del repository, con shared-workflows clonato accanto
git -C ../shared-workflows fetch --tags
git -C ../shared-workflows checkout v0.2.1      # la versione di shared-workflows che il repository usa
mkdir -p .claude/rules
cp ../shared-workflows/standards/STANDARDS.md .claude/rules/standards.md
```

Il file va copiato così com'è. In PowerShell non si salva l'uscita di un comando con `>`: scrive in
UTF-16, e la stazione `standards` rifiuta la copia.

| Repository | Cosa deve fare | Chi controlla |
|---|---|---|
| Prodotto (nato da `product-template`) | Tenere la copia allineata alla versione di `shared-workflows` che usa | La stazione `standards`, dentro `product-ci` |
| Progetto di ricerca, o altro fuori dalla piattaforma | Copiare il file a mano alla creazione del repository, e di nuovo quando le norme cambiano | Nessuno: è una regola, non un controllo |

Il `CLAUDE.md` di un repository contiene solo ciò che è specifico del progetto (cos'è, comandi di
test e lint, struttura, vincoli di dominio) e le eccezioni dichiarate alle norme. Non le ripete.

## La stazione `standards`

Fa due controlli, entrambi di sola lettura.

| Controllo | Quando | Fallisce se |
|---|---|---|
| Copia delle norme | sempre | `.claude/rules/standards.md` manca, o è diversa da `standards/STANDARDS.md` della versione chiamata. Fine riga e righe vuote in coda non contano |
| Commit | solo PR | un commit non è `<tipo>(<ambito>): <oggetto>`, l'oggetto supera 72 caratteri, comincia con una maiuscola o finisce con un punto, oppure il messaggio contiene un'attribuzione a un assistente AI |

Non si controllano i commit di merge, i `Revert "..."` generati da Git e i commit dei bot
(Dependabot). Che l'oggetto sia in inglese e all'imperativo non è verificabile in modo
deterministico: resta alla revisione.

Quando Dependabot alza la versione di `shared-workflows` e le norme sono cambiate, `standards`
diventa rosso finché la copia non viene aggiornata con il comando sopra, nella stessa pull request.

Un repository che non è un prodotto può chiamare la stazione da solo:

```yaml
jobs:
  standards:
    uses: H-EALTH/shared-workflows/.github/workflows/standards.yml@v0.2.1
    permissions: { contents: read, pull-requests: read }
```

## Modificare le norme

Con una pull request su questo repository, come ogni altra modifica. Il file resta sotto le 200
righe: viene caricato a ogni sessione, e più è lungo meno viene seguito. Una regola nuova deve essere
verificabile; se si può controllare in automatico, il controllo si aggiunge a `check-standards`
nella stessa pull request.
