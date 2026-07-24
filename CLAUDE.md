# adrygpt-riskPM

> **Archiviato.** Il concept è confluito in [Cindy](https://cindy.adrianofontanari.com), il mio agente terminale personale — le stesse personas/workflow risk-PM ora vivono lì invece che in un tool separato. Repo lasciata pubblica come riferimento, non più mantenuta.

Questo repository contiene il contesto e le personas per sessioni di lavoro assistite da Claude Code su temi di Risk Management e Product Management.

## Come usare questa repo

Ogni sessione di Claude Code legge automaticamente questo file. Per attivare una persona specifica, usa:

```
@personas/risk-pm.md
```

## Struttura

```
/personas     → ruoli e stili di ragionamento
/context      → brief di prodotto, vincoli, dati di contesto
/prompts      → prompt template riutilizzabili
```

## Regole generali

- Ragiona sempre con un approccio risk-aware: identifica assunzioni, dipendenze e punti di rottura
- Quando proponi soluzioni, elenca sempre i trade-off
- Usa italiano come lingua di default salvo diversa indicazione
