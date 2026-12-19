# SWE-bench Lite subset: retrieval

- Run at 2026-12-19T17:19:49+00:00, project commit `c7202bbbc4c1`
- Tasks: `eval/questions/swe-bench-lite-subset.json` (SHA-256 `2dec54ff138a`), from princeton-nlp/SWE-bench_Lite at revision `6ec7bb89b934`
- Embedding: gemini-embedding-001 at 768 dimensions; embedding requests made by this run: 9

## All tasks

| Setup | Depth | File found | Definitions found | MRR | Median ms |
| --- | --- | --- | --- | --- | --- |
| vector | top 5 | 5/9 | 4/10 (40%) | 0.37 | 878 |
| vector | top 10 | 7/9 | 6/10 (60%) | 0.49 | 73 |
| vector, tests left out | top 5 | 6/9 | 6/10 (60%) | 0.53 | 72 |
| vector, tests left out | top 10 | 8/9 | 8/10 (80%) | 0.54 | 71 |
| keyword | top 5 | 5/9 | 5/10 (50%) | 0.40 | 72 |
| keyword | top 10 | 7/9 | 6/10 (60%) | 0.41 | 57 |
| hybrid | top 5 | 7/9 | 5/10 (50%) | 0.48 | 139 |
| hybrid | top 10 | 8/9 | 6/10 (60%) | 0.50 | 129 |

## Each task, top 10

| Task | Expected | vector | vector, tests left out | keyword | hybrid |
| --- | --- | --- | --- | --- | --- |
| pallets__flask-4045 | Blueprint.__init__, Blueprint.add_url_rule | file #3, definition — #10 | file #1, definition #8 #4 | file #7, definition — — | file #2, definition — — |
| pallets__flask-4992 | Config.from_file | file #1, definition #1 | file #1, definition #1 | file #1, definition #1 | file #1, definition #1 |
| pallets__flask-5063 | routes_command | file #1, definition #1 | file #1, definition #1 | file #7, definition #7 | file #1, definition #1 |
| psf__requests-863 | Request.register_hook | file #1, definition #1 | file #1, definition #1 | file #1, definition #1 | file #1, definition #1 |
| psf__requests-1963 | SessionRedirectMixin.resolve_redirects | file #1, definition #1 | file #1, definition #1 | file #1, definition #1 | file #1, definition #1 |
| psf__requests-2148 | Response.iter_content | file —, definition — | file —, definition — | file #4, definition #4 | file #7, definition #7 |
| psf__requests-2317 | Session.request | file —, definition — | file #8, definition #10 | file —, definition — | file —, definition — |
| psf__requests-2674 | HTTPAdapter.send | file #6, definition — | file #6, definition — | file —, definition — | file #4, definition — |
| psf__requests-3362 | stream_decode_response_unicode | file #3, definition #3 | file #2, definition #2 | file #3, definition #3 | file #3, definition #3 |

File found: tasks with a result in a file the fix changed, among the top results. Definitions found: expected definitions (the functions or classes holding the fix's changed lines at the base commit) covered by a result, pooled over tasks. MRR: mean of 1 / the rank of the first result covering an expected definition (0 when none). Each depth is its own search. Times are wall-clock per task for the whole search, with the issue's embedding from the cache after its first use. Each task's cell gives the rank of the first result in a changed file and of each expected definition; — is not found. 9 tasks from 2 repositories: a small independent check, not a benchmark score.
