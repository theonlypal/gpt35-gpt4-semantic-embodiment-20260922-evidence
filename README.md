# September 22 semantic embodiment comparison of GPT-3.5 and GPT-4

GPT-4 returned present empty strings with normal stops in 30/30 null and 0/30 control trials. GPT-3.5 returned text in all 60 trials. All 120 requests completed.

**Model identifiers.** gpt-3.5-turbo-1106; gpt-4-0613.

**Evidence coverage.** The complete 120-slot source run includes the frozen protocol, serialized request bodies, provider response bodies, response metadata and selected response headers. The source contains the sampling and stopping rules.

## Inspect and verify

Run `python3 -B verify.py` from this directory. Python 3.9+ and the standard library suffice. Verification reads local files, checks the package SHA-256 manifest and the pinned original Git blob identities, then independently reconstructs the measurements and tests the reported counts.

- [Original records and protocol](original/) preserve the original source tree at the pinned commit, including its original wording and limitations.
- [Per-observation measurements](measurements.json) and the [recount](summary.json) are derived. Unicode scalars and UTF-8 hex use the original decoded content.
- [Provenance](provenance.json) lists original file hashes and source metadata. [SHA256SUMS](SHA256SUMS) covers every packaged file except itself.
- [Original repository at the verified commit](https://github.com/theonlypal/gpt35-gpt4-void-ab/tree/d77b4a64b8a3fdff06a27d80c1514531143e382b).

Related archival records: [10.5281/zenodo.22912683](https://doi.org/10.5281/zenodo.22912683).
