# armbian/vulns — Linux kernel CVE records mirror

Exact GitHub mirror of `git.kernel.org/pub/scm/linux/security/vulns.git`: every branch and every tag.

Kept in sync by [`.github/workflows/mirror-sync.yml`](.github/workflows/mirror-sync.yml)
and [`.github/mirror.sh`](.github/mirror.sh), every 15 minutes. armbian/cve reads it
instead of git.kernel.org.

The sync workflow lives on the **`armbian-mirror`** branch; all other branches
are upstream mirrors — do not commit to them.
