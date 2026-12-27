# 03. Audit Log & Backlog (`DOCUMENTS-STRUCTURE`) — `<PROJECT_NAME>`

> Last updated: `<YYYY-MM-DD>` | Local project record. Strict **Zero-Secret** compliance; never published into `<CLEAN_DIR>`. Do not record names or details from `<DEV_DIR>/private/` here.

## 1. Source Register
| Source | Author / Origin | Location in `sources/` or Link | May Be Published? | Used In |
|---|---|---|---|---|
| `<title>` | `<name, year / unknown>` | `<path or URL>` | `<quote only / yes, license / no>` | `<page>` |

## 2. Backup Log
| Date | Folder | Reason | What It Covers |
|---|---|---|---|
| `<YYYY-MM-DD>` | `backup/<YYYY-MM-DD>-<reason>/` | `<rewrite / merge / delete>` | `<pages>` |

## 3. Review Log
| Date | Issue / PR | Reviewed Commit | Reviewer | Verdict |
|---|---|---|---|---|
| `<YYYY-MM-DD>` | `<Issue #N / PR #M>` | `<SHA>` | `<name / session>` | `<APPROVED / CHANGES REQUESTED / WAIVED BY USER>` |

## 4. Editions (Optional)
| Tag | Date | What Changed | SHA-256 | Safety Scan |
|---|---|---|---|---|
| `b<N>` | `<YYYY-MM-DD>` | `<summary>` | `<sha256>` | `<tool or command>: 0 hits` |

## 5. Publishing Decisions
What the user allowed or refused to publish from private material. Describe it without names or details.

| Date | Page | Kind of Content | Decision |
|---|---|---|---|
| `<YYYY-MM-DD>` | `<page>` | `<an interview, without the name>` | `<publish / publish without ... / keep in DEV>` |

## 6. Open Questions and Backlog
1. `<statement still without a source>`
2. `<topic to write or improve>`
