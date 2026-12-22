# Local dependency checks

Run `git config --local core.hooksPath .githooks` once per clone after checking for existing hooks. If you already use a hook manager, call `.githooks/pre-commit` from your existing hook instead.

The hook audits staged manifest and lockfile pairs in a temporary directory. Unrelated commits skip the check. Requires uv with audit support. For the exact Scrapy 2.20.0 pin, exclude PYSEC-2017-83 because [GitHub lists this version as patched](https://github.com/advisories/GHSA-h7wm-ph43-c39p) while OSV still flags it. Advisory services require network access. Failed checks stop the commit.
