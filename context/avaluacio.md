# Exàmens i bancs de TIG

Al bucket privat `tig`, `exams/` és per als enunciats i les resolucions dels exàmens pràctics. `itemarium/moodle/` és per als bancs XML i `itemarium/tests/` per als tests PDF exportats en local.

Cada edició s'identifica pel curs, la convocatòria, l'examen, la revisió i la llengua; per exemple, `2026-2027/ordinaria/cartografia/r1/ca`. Escriviu `statement.md` i `solution.md` per separat a `sandbox/assessments/sources/<edició>/`, amb les aplicacions emprades a `exam_tools`. A la plantilla de pràctiques la primera pàgina distingeix «Enunciat» de «Resolució docent». Obriu una nova edició per al curs següent i conserveu-ne també les fonts privades.

Feu servir [Unaltraweb `33fc09b2`](https://github.com/dosquartsdedocs/unaltraweb/tree/33fc09b2bdf05e3db1fe201168da04f169db86a5) en una còpia del productor preparada amb les dependències Python i la imatge PDF que indica aquell `Makefile`. Des de l'arrel de TIG, amb `CORE` apuntant a aquesta còpia:

```bash
export MCP_CONSUMER_WORKSPACE="$(pwd -P)"
PRACTICE_SOURCE=sandbox/assessments/sources/2026-2027/ordinaria/cartografia/r1/ca/statement.md \
  PRACTICE_VERSION=r1 make -s -C "$CORE" manual-practice-pdf-build
```

Per a la resolució, seleccioneu `solution.md`. Reviseu el PDF i passeu el rebut i el seu SHA-256 al [planificador d'arxiu](https://github.com/dosquartsdedocs/unaltraweb/blob/33fc09b2bdf05e3db1fe201168da04f169db86a5/docs/_documentation/en/50-practice-artifact-storage.md#archive-an-assessment-edition). Per a Itemarium, seleccioneu l'XML o PDF original i el seu SHA-256. El pla mostra la clau privada; la transferència és una operació explícita posterior.
