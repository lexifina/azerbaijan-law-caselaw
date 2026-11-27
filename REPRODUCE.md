# Reproduce

`python scripts/azerbaijan-law/runner/cc_caselaw.py [deadline-epoch]` (lexifina repo). Lists https://constcourt.gov.az/az/decisions and /az/opinions page by page (about 1.2 s between requests), fetches each detail page and writes its text paragraph by paragraph. Builds at most 200 commits per round.
