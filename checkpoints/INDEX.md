# Checkpoint index

One frozen snapshot per milestone. Never modified after creation — git history is the witness.

| Checkpoint | Git HEAD | Contents | Milestone note |
|---|---|---|---|
| 2026-06-10-baseline | 1ec4524e | 9 artifacts | T-2 state: everything the predictions were based on |
| 2026-06-11-T-1-pricing | b2e88482 | 10 artifacts | T-1: final pre-debut odds + benchmark closes |
| 2026-06-11-auto | c74fb448 | 11 artifacts | Evening (UTC) snapshot. An earlier same-day auto run (HEAD d0bec3b5) was overwritten in place before the tag-collision fix; its frozen data survives in git at commit 6faf899. |
| 2026-06-13-ci-verify | 416d6ba2 | 13 artifacts | |
| 2026-06-15-day1-score | 86dd7d7b | 13 artifacts | |
| 2026-06-15-day1-rescore | f43d4a26 | 13 artifacts | |
| 2026-06-15-ci-node24-verify | 880dd244 | 13 artifacts | |
| 2026-06-15-harden-verify | eace4f09 | 13 artifacts | |
| 2026-06-15-2314-auto | f741f9c0 | 13 artifacts | |
| 2026-06-18-2314-auto | 397174b3 | 13 artifacts | |
| 2026-06-22-2259-auto | 9d4609b7 | 13 artifacts | |
| 2026-06-25-2253-auto | ea43b509 | 13 artifacts | |
| 2026-06-29-2234-auto | 83bbc9f5 | 13 artifacts | |
| 2026-07-02-2233-auto | c7556f1d | 13 artifacts | |
| 2026-07-06-entry-window | 301817a2 | 14 artifacts | Strategy-B entry window (Jul 6-17). SPCX identity resolved (SpaceX live, `identity_suspect:false`); Aug ATM IV ~87% archived as `derived_atm_iv` term structure + full `spcx_ohlcv.parquet`. `montecarlo.json` is the frozen baseline MC (like every snapshot); the realized-param re-run and stand-down decision live in `notebooks/07_entry_decision`. IV > 55% gate → **no entry, stand-down**. |
| 2026-07-06-2243-auto | 0b77f981 | 14 artifacts | |
| 2026-07-09-2247-auto | 9b112896 | 14 artifacts | |
| 2026-07-13-2224-auto | 67c0f23f | 14 artifacts | |
| 2026-07-16-entry-window-close | 412c9364 | 14 artifacts | Window-close check (issue #18). All three entry gates fail: spot $135.27 (< $140, a hair above the $135 front-run invalidation), Sep ATM IV ~80% / Aug ~86% (gate < 55%), 140/135 Sep debit ~$2.89 (cap $2.30). The anticipated drop happened without a position → **no entry**; Jul 24 Fallback-1 expected to formally cancel Strategy B. Decision record: journal §2 + LOGBOOK T+34. Note: Sep IV here still from live fetch (this snapshot predates the bug-18 capture fix). |
| 2026-07-16-1457-auto | ec12b91a | 14 artifacts | |
| 2026-07-16-2227-auto | c83be143 | 14 artifacts | |
| 2026-07-20-2228-auto | 1a673878 | 14 artifacts | |
| 2026-07-23-2229-auto | 7f73d66a | 14 artifacts | |
| 2026-07-27-fallback1-decision | 1143f4bf | 14 artifacts | Phase-2 **Fallback-1** decision (issue #23). Evidence close Fri Jul 24 **$115.07**; archived `derived_atm_iv` Sep 18 ATM **101.3%**, Aug mean **128.5%**; 140/135 Sep debit **~$3.66** (BS at Sep IV — free feed carries no bid/ask on this chain). All three gates fail at the *relaxed* 60% IV threshold, and spot is below the $135 line so Fallback 2 fires too → **Strategy B formally cancelled**, no order ever placed. Decision record: journal §2 + LOGBOOK T+45. |
| 2026-07-27-2232-auto | e5ed80d7 | 14 artifacts | |
| 2026-07-30-2233-auto | ac75320d | 14 artifacts | |
| 2026-08-03-2232-auto | cf71eff7 | 14 artifacts | |
| 2026-08-07-0103-auto | d81b0c6b | 14 artifacts | |
| 2026-08-10-2204-auto | 509f7a38 | 14 artifacts | |
| 2026-08-13-2208-auto | 26e93d84 | 14 artifacts | |
| 2026-08-17-2146-auto | 8bdd7329 | 14 artifacts | |
| 2026-08-20-2150-auto | 771c13f6 | 14 artifacts | |
| 2026-08-24-1812-auto | ac75320d | 14 artifacts | |
| 2026-08-24-2150-auto | aaa0ad17 | 14 artifacts | |
| 2026-08-28-0530-auto | 9de88f21 | 14 artifacts | |
| 2026-09-01-0041-auto | fdff06c0 | 14 artifacts | |
| 2026-09-03-2322-auto | 885aad4a | 14 artifacts | |
| 2026-09-07-2337-auto | ea8718f5 | 14 artifacts | |
| 2026-09-10-2316-auto | 6b30de64 | 14 artifacts | |
| 2026-09-14-2354-auto | 536e3ec5 | 14 artifacts | |
| 2026-09-17-2335-auto | 05c7bd2b | 14 artifacts | |
| 2026-09-22-0012-auto | e7b3131a | 14 artifacts | |
| 2026-09-24-2355-auto | 4bd00ef9 | 14 artifacts | |
| 2026-09-29-0105-auto | 79fa8f56 | 14 artifacts | |
| 2026-10-02-0057-auto | 63b0161a | 14 artifacts | |
| 2026-10-06-0148-auto | 255c74cd | 14 artifacts | |
| 2026-10-09-0117-auto | 357692d0 | 14 artifacts | |
| 2026-10-13-0238-auto | 05b91ee9 | 14 artifacts | |
| 2026-10-15-2343-auto | 07ecbabe | 14 artifacts | |
| 2026-10-20-0028-auto | 447a1ae6 | 14 artifacts | |
| 2026-10-23-0002-auto | c32823b7 | 14 artifacts | |
| 2026-10-27-0038-auto | dff4fd25 | 14 artifacts | |
| 2026-10-30-0111-auto | 20acf71c | 14 artifacts | |
| 2026-11-03-0258-auto | b70d4776 | 14 artifacts | |
| 2026-11-06-0140-auto | 84e29a10 | 14 artifacts | |
| 2026-11-10-0340-auto | d842de3f | 14 artifacts | |
| 2026-11-13-0159-auto | 7abd5b80 | 14 artifacts | |
| 2026-11-17-0401-auto | 7c4957ca | 14 artifacts | |
| 2026-11-20-0227-auto | e9daf637 | 14 artifacts | |
| 2026-11-24-0523-auto | 2e1dd41e | 14 artifacts | |
| 2026-11-27-0341-auto | f0c9d844 | 14 artifacts | |
| 2026-12-01-1000-auto | 92fc0a9a | 14 artifacts | |
| 2026-12-04-1043-auto | c46c9735 | 14 artifacts | |
| 2026-12-08-0711-auto | 263d0132 | 14 artifacts | |
| 2026-12-11-1058-auto | bc943d23 | 14 artifacts | |
