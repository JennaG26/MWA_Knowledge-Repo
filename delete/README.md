# Duplicate and cleanup review

This is a review manifest. It does not itself delete files. The available repository tools in this session can add or update files, but cannot move or delete existing paths, so the originals remain where they are. Exact duplicates below are identified by identical Git blob SHA (byte-for-byte content). The available history results show these copies in the same initial commit (2026-11-24), so I could not establish which path is older; no copy is labeled as the older one without evidence.

## Exact byte-for-byte duplicates in `MWA_Knowledge-Repo`

| Duplicate paths | Blob SHA | Recommendation |
| --- | --- | --- |
| `Agents/Large Prompt template.txt` and `Prompts/Large Prompt template.txt` | `a5c6f56c482335514c867b14db83606759924b89` | Keep `Prompts/Large Prompt template.txt` as the canonical prompt location; consider removing the `Agents/` copy after confirming. |
| `Main/ReadMe.md` and `ReadMe.md` | `cb1142a1527adf2600f215c520631f032b6033ae` | Keep root `ReadMe.md` as the repository landing page; consider removing `Main/ReadMe.md` after confirming. |
| `Main/pipeline` and `pipeline` | `e69de29bb2d1d6434b8b29ae775ad8c2e48c5391` | Both are empty. They contain no pipeline configuration; remove both if accidental placeholders, or keep one if an empty marker is intentional. |

## Empty / likely accidental placeholder

| Path | Observed content | Recommendation |
| --- | --- | --- |
| `Documentation& Processes` | Empty except for a newline | Confirm it is not intended as a future directory marker, then remove or replace it with a directory containing documentation. |

## Repository scan and suggested structure

Repositories visible under `JennaG26` at scan time:

- `MWA_Knowledge-Repo` — contains the substantive knowledge-base materials. Existing areas include `Agents/`, `Prompts/`, `Research/`, `Record retention Policy'/`, and `Main/`, alongside root-level documents. A clearer future layout could group content as `docs/`, `research/`, `policies/retention/`, `prompts/`, `agents/`, and `pipelines/`; move only after validating links, references, and intended ownership. The unusual apostrophe in `Record retention Policy'` should be corrected during a deliberate rename.
- `MWA_KnowledgeTestData` — contains only `README.md`; it appears to be a small test-data repository. No exact duplicate was found from the available listing.
- `Jenna-Work` — repository metadata indicates size 0; no files were available to organize.

The `AI_Tokens_Study_Guide` files have different blob SHAs, so they are not byte-for-byte duplicates; they may be distinct versions and were not marked for removal. Other research documents likewise have distinct SHAs. The test-data README is also not byte-for-byte identical to the knowledge repo README.

No existing file was moved or deleted, and no document content was copied into this folder. This manifest records candidates for a human-reviewed cleanup rather than pretending a deletion has occurred.