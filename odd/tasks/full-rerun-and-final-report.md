# Full rerun and final report
Objective: regenerate the 108 instances, run the four solvers on them, write the conclusions and a full final report (MD + PDF) under conclusions/. Branch: main (commits withheld: the user declined to commit on 2026-12-03). Delivery: ask-on-risk. Test runner: `python -m pytest -q` (.venv, Python 3.11).

## Specs
- S1 — Regenerate the test instances: "vuelvas a generar las instancias de prueba". `bench generate` with the default generator config (seed 42) into `instances/`. Acceptance: 108 `<name>.json` + 108 `<name>.seed.json` + `index.csv`; `bench validate` passes on a sample seed.
- S2 — Run every solver on them: "corras todos los algoritmos con las instancias de prueba". `bench run --out results/final --solvers cw,cw_ls,ortools,hexaly --workers 4 --no-plots` (4 workers chosen by the user on 2026-12-03). Acceptance: 432 results, 0 errors in `bench run` output; `bench report results/final` produces `report.html` and `tables/*.csv`. Assumption: the seven secondary experiments of the previous publication are NOT part of "todos los algoritmos" (they are variants of Hexaly / time limits, not algorithms).
- S3 — Conclusions in /conclusions: "generes las conclusiones en /conclusions". Rewrite `conclusions/conclusions.md` + `conclusions/conclusions.pdf` from the new run's tables (replacing the 2026-09 numbers). English.
- S4 — Final report: "quiero un informe final (final_report.pdf) donde se explique la metodología completa, desde la generación de las instancias, los algoritmos utilizados, informe de ejecución, resultados y conclusiones. Todo en inglés." Files: `conclusions/final_report.md` (source) and `conclusions/final_report.pdf`. Sections in that order: instance generation, algorithms, execution report, results, conclusions.
- S5 — Spanish version, git-ignored: "genera el mismo informe final informe_final.pdf, pero regístralo en el .gitignore para que no se commitee." + L8: "informe_final.pdf tiene que estar en español". Source `conclusions/informe_final.md` (neutral Spanish translation of final_report.md; solver names, commands, config keys stay in English) + `conclusions/informe_final.pdf`; both in `.gitignore`.
- S6 — Standing rule from 2026-12-03: the README never holds conclusions; they live in /conclusions.

## Tasks
- [x] T1 (S1) inline — generate instances. Evidence: `bench generate` 2026-12-03, 108 instances in 2.1 s, 217 files; `bench validate instances/RC-400-T-105.seed.json` VALID served=396/400.
- [x] T2 (S2) inline — `bench run` 4 workers 08:56-09:35 (204 jobs) + 8 workers 09:35-10:29 (228 jobs): 432 results, 0 errors, 432/432 valid; `bench report` → report.html 14.1 MB + 7 tables. Evidence: results/final/run_meta.json, log.jsonl. 
- [x] T3 (S3) inline — conclusions/conclusions.md (109 lines) + conclusions.pdf (3 pages) from tables/overall, by_*, pairwise. Evidence: files dated 2026-12-03 10:32.
- [x] T4 (S4, S5) — S5 redone 2026-12-03 10:45: conclusions/informe_final.md (460 lines, neutral Spanish) + informe_final.pdf (8 pages); both git-ignored (.gitignore:40-41); structural parity with final_report.md (8 h2 / 15 h3 / 10 tables / 18 bullets). Earlier: inline — conclusions/final_report.md (438 lines, sections: purpose, problem, instance generation, algorithms, execution report, results, conclusions, appendix) + final_report.pdf (8 pages); informe_final.pdf byte-identical copy; .gitignore line 40. Evidence: `cmp` identical; `git check-ignore -v` matches. 
- [x] T5 — verification: README grep for conclusion markers → none; check-ignore OK; `python -m pytest -q` → 104 passed. Not verified: visual rendering of the PDFs (no poppler on this Mac).

## Log
- L1 (2026-12-03, user, verbatim): "quiero que:
* vuelvas a generar las instancias de prueba
* corras todos los algoritmos con las instancias de prueba
* generes las conclusiones en /conclusions. En la misma carpeta, quiero un informe final (final_report.pdf) donde se explique la metodología completa, desde la generación de las instancias, los algoritmos utilizados, informe de ejecución, resultados y conclusiones. Todo en inglés. En la misma carpeta, genera el mismo informe final informe_final.pdf, pero regístralo en el informe_final.md para que no se commitee."
- L2 (2026-12-03, user, verbatim correction): "al final, en vez de 'pero regístralo en el informe_final.md para que no se commitee.' quise decir 'pero regístralo en el .gitignore para que no se commitee.'"
- L3 (2026-12-03): user chose 4 workers (~2.4 h estimated: 3 time-bound solvers × 27 instances × (60+60+120+180) s / 4).
- L4 (2026-12-03): context — results/, instances/ were git-rm'd earlier this session (uncommitted); conclusions/conclusions.md+pdf hold the 2026-09 numbers and will be replaced by T3. Machine: Apple M4 Pro, 10 P-cores; HX_LICENSE_PATH set in the shell profile. PDF route: `pip install --target <tmp> markdown` + Microsoft Edge headless `--print-to-pdf` (no pandoc/poppler on this Mac).
- L5 (2026-12-03): run started 11:56:39Z, run_meta cpu_probe effective_cores 4.01. Versions: Python 3.11.18, ortools 9.15.6755, hexaly 15.0.20260812, numpy 2.4.4, pandas 3.0.2; macOS 27.2.1, Apple M4 Pro, 24 GB.
- L6 (2026-12-03, user, verbatim): "aumenta a 8 cores" — run stopped at 204/432 (n=100 and most n=200 done), orphan workers killed by PID, resumed with --workers 8. Note for the execution report: the run is NOT homogeneous in parallelism (4 then 8 workers); every job still had one full core.
- L7 (2026-12-03 10:35): feature closed. Nothing committed (user declined commits earlier in the session). Risk: none (docs, generated data, no source code changed).
- L8 (2026-12-03, user, verbatim): "/Users/cmvc/Developer/benchmark_vrp/conclusions/informe_final.pdf tiene que estar en español" — S5 rewritten, T4 reopened.
- L9 (2026-12-03 10:45): T4 closed again; feature closed. Nothing committed.
