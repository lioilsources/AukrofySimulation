# ROADMAP — AukrofySimulation

Go simulace aukcí (Vickrey, Dutch, Penny) s LLM bidder agenty, SQLite, HTML reporty, web htmx+SSE.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: spí (SPARK „cold")
- Poslední commit 2026-11-17

## Zbývá

- [ ] První ostrý E2E běh s reálným LLM: aspoň 2 ze 3 aukcí s prodejem, rozumné latence a insights (`docs/plans/01-PLAN-opus-e2e-deploy.md` fáze 1; neověřeno)
- [ ] Nasazení na NAS a ověření persistence po restartu (`01-PLAN` fáze 2; `docs/DEPLOYMENT.md`)
- [ ] Fáze 3 nasazení na SPARK je zastaralá: GPU jen přes spark-broker, `deploy-spark` obsolete (`CLAUDE.md`)
- [ ] Testy mimo `internal/auction/`: parse fixtures, reporter, store, emoce (`01-PLAN` fáze 4)
- [ ] Backlog: export CSV/Parquet, fine-tuning dataset z `bids`, multi-round, English auction, replay viewer (`01-PLAN` fáze 5)
- [ ] Plán v1 `00-PLAN-auction-sim-claude.md` má ~100 nezaškrtnutých úkolů, ale kód z něj existuje; checklist je zastaralý

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
