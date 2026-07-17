# Third-party notice

This repository embeds and redistributes a third-party script:

**Reset-KrbTgt-Password-For-RWDCs-And-RODCs.ps1** (v4.0, 2026-04-06)
Author: Jorge de Almeida Pinto (MVP Identity and Access - Security / Lead Identity/Security Architect)
Original source: https://github.com/zjorz/Public-AD-Scripts/blob/master/Reset-KrbTgt-Password-For-RWDCs-And-RODCs.ps1
Blog: https://jorgequestforknowledge.wordpress.com/category/active-directory-domain-services-adds/krbtgt-account/

Per the original author's own terms (reproduced from the script's header):

> The script is FREEWARE, you are free to distribute/update it, but always
> refer to the original source(s) as the location where you got it. This
> script is furnished "AS IS". NO warranty is expressed or implied. The
> author has not tested it in every scenario or environment. Always test
> first in a lab environment. Use this script at your own risk - you are
> responsible for any outcome/result. The author does not guarantee the
> script will not damage or destroy your system(s), environment, or anything
> else due to improper use or bugs, and does not accept liability in any way.

This repository is not affiliated with, and does not claim authorship of,
the engine script above. It is included so that `Invoke-KrbtgtRotation.ps1`
can be distributed as a single, self-contained file (see "Architecture" in
README.md for why and how it's embedded). A plain, unmodified copy of the
engine also ships alongside it (`zjorz_Reset-KrbTgt-Password-For-RWDCs-And-RODCs.ps1`)
for transparency - it is byte-for-byte what gets embedded and later
materialized at runtime.

If you update the engine to a newer upstream release, please keep this
NOTICE and the original source links intact.

---

All other code in this repository (the CLI/TUI wrapper, orchestration,
scheduling, and safety-gate logic in `Invoke-KrbtgtRotation.ps1`) is original
work by AYI NEDJIMI Consultants, licensed under the MIT License (see LICENSE).
