# Parallel Agent Run Review

**SKU:** CAIN-A75-038  
**Development:** #38 Multi-agent desktop supervision  
**Product status:** DELIVERABLE  
**Engine:** `parallel_runs` (`cain_a75_engines/parallelruns/engine.py`)  
**Profile:** `two_desktop_runs`  
**Generated:** 2026-11-13T03:32:40Z UTC

## Result

VERIFIED: concurrency, workspace isolation, write conflicts/locks, merge and failed-run leakage recomputed; 17/17 parallel-run-failure cases as expected

- **two_desktop_agent_runs**: VERIFIED
- **honest_parallel_runs**: SOUND
- **concurrency_exceeded**: UNSOUND
- **shared_workspace**: UNSOUND
- **same_file_concurrent_write**: UNSOUND
- **lock_holder_unknown**: UNSOUND
- **unresolved_merge_conflict**: UNSOUND
- **merge_conflict_unknown_run**: UNSOUND
- **missing_merged_hash**: UNSOUND
- **failed_run_write_merged**: UNSOUND
- **missing_write_hash**: UNSOUND
- **over_memory**: UNSOUND
- **finish_before_start**: UNSOUND
- **duplicate_run**: UNSOUND
- **claim_overstates**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Reviews the run record. It does not supervise the desktops, prove an edit is correct, or prove the merge preserved semantics. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
