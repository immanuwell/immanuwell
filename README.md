## Hi, my name is Immanuel Tikhonov

**Security researcher & cloud-native engineer (CKA, CKS)**

I report security flaws in widely used open-source software and check whether shipped fixes actually hold.
Background: 5+ years in DevOps, SRE and cloud infrastructure.

![GitHub advisories](https://img.shields.io/badge/GitHub_advisories-19-111827?style=flat-square)
![CVEs](https://img.shields.io/badge/CVEs-5-111827?style=flat-square)
![Vivaldi Hall of Fame](https://img.shields.io/badge/Vivaldi_Hall_of_Fame-Critical-EF4444?style=flat-square)
![CKA + CKS](https://img.shields.io/badge/CKA_%2B_CKS-certified-2563EB?style=flat-square)

[Website](https://immanuwell.github.io/) · [Security research](https://immanuwell.github.io/#security) · [Resume](https://github.com/immanuwell/Resume/blob/main/Immanuel-Tikhonov-Resume.pdf)

## Security research

| Finding | Issue | Score | Fixed in |
| --- | --- | --- | --- |
| **[Apache Jena](https://www.cve.org/CVERecord?id=CVE-2026-86155)** `CVE-2026-86155` | SHACL validation SSRF | 10.0 (CVSS 4.0) | 6.3.0 |
| **[datalab](https://github.com/datalab-org/datalab/security/advisories/GHSA-g5xr-w7m6-97wv)** | Magic-link account takeover | 10.0 Critical | 0.7.13 / 0.8.0a6 |
| **[MapServer](https://github.com/MapServer/MapServer/security/advisories/GHSA-5w5w-2385-fggq)** | Unauthenticated MSSQL SQL injection | 9.8 Critical | 8.6.7 |
| **[calibre](https://github.com/kovidgoyal/calibre/security/advisories/GHSA-95rp-798f-9c45)** | Content Server stored XSS and viewer sandbox escape | 8.7 High | 9.21.0 |
| **[LiteLLM](https://github.com/BerriAI/litellm/security/advisories/GHSA-f67f-9557-458c)** | Config pass-through authentication bypass | 8.2 High | 1.108.32 / 1.114.0 |
| **[mailcow](https://github.com/mailcow/mailcow-dockerized/security/advisories/GHSA-73v2-g9fm-rj8j)** | Stored XSS in admin UI | 8.1 High | 2026-12 |
| **[http4k](https://github.com/http4k/http4k/security/advisories/GHSA-96pg-gr7h-87hj)** | Fory deserialization | 8.1 High | 6.65.0.0-ee |
| **[FileRise](https://github.com/error311/FileRise/security/advisories/GHSA-vh9x-424v-3rp4)** | Read-only source bypass in folder move | 7.1 High | 3.48.0 |

**Fix verification:** [CUPS](https://github.com/OpenPrinting/cups/security/advisories/GHSA-w4qm-rj5q-46jx) 2.4.21 crash fix still reachable; OpenPrinting credited the follow-up. LiteLLM pass-through bypass returned as a public advisory after an incomplete private fix.

<details>
<summary><b>More public advisories</b> (LocalSend, OctoPrint, Opencast, MCP Inspector, Wagtail, TYPO3, Pretix, OpenBao and more)</summary>

| Project | Issue | Score |
| --- | --- | --- |
| [LocalSend](https://github.com/localsend/localsend/security/advisories/GHSA-g5c4-q232-hhq8) `CVE-2026-155346` | Favorites-dialog TLS peer-identity bypass (LAN file interception) | 5.4 Medium |
| [OctoPrint](https://github.com/OctoPrint/OctoPrint/security/advisories/GHSA-5rrm-jgq6-q357) | Serial G-code injection via upload filename | 4.8 Moderate |
| [Opencast](https://github.com/opencast/opencast/security/advisories/GHSA-4w8f-xx35-m736) | Missing system-role check (user impersonation) | 5.4 Medium |
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2hc-926m-x3hr) | Sandbox-frame data exfiltration (v1 line) | 4.7 Moderate |
| [Wagtail](https://github.com/wagtail/wagtail/security/advisories/GHSA-8wrj-7wfc-w73m) | Draft snippet disclosure via API v3 | 4.3 Medium |
| [TYPO3 `sic_address`](https://news.typo3.com/security/advisory/typo3-ext-sa-2026-044) `CVE-2026-138250` | SQL injection in third-party extension | 6.0 Medium |
| [Pretix](https://pretix.eu/about/en/security) `CVE-2026-125744`, `CVE-2026-127174` | Permission flaws in ticket layouts and scheduled exports | Low (vendor) / 5.1 Medium (CNA) |
| [SuperTokens](https://github.com/supertokens/supertokens-golang/security/advisories/GHSA-gqxr-rwq8-hvrq) | Audience validation | 8.1 High |
| [phpMyFAQ](https://github.com/thorsten/phpMyFAQ/security/advisories/GHSA-7jxx-h8hx-jxxf) | Stored XSS via delegated configuration | 7.7 High |
| [Modoboa](https://github.com/modoboa/modoboa/security/advisories/GHSA-3vvv-hfx8-4jhm) | OAuth2 tokens survived account deactivation | 7.2 High |
| [Wekan](https://github.com/wekan/wekan/security/advisories/GHSA-83w9-74mx-7v83) | List permission bypass | 6.5 Moderate |
| [OpenBao](https://github.com/openbao/openbao/security/advisories/GHSA-6746-jjxj-w8mv) | Canonicalization ACL bypasses | High label |

</details>

### Recognition

- **Vivaldi Security Hall of Fame** — Critical product finding, 2026 ([Hall of Fame](https://vivaldi.com/security/hall-of-fame/)) · **MsgHub VDP Hall of Fame** — Critical 9.1, Founding Researcher ([Hall of Fame](https://msghub.info/bug-bounty))
- **IISc RVDP Hall of Fame** ([Hall of Fame](https://rvdp-iso.iisc.ac.in/hall-of-fame/)) · **Efficy Hall of Fame** ([Hall of Fame](https://www.efficy.com/group/hall-of-fame/)) · **WinRAR 7.30** — credited for item j ([release notes](https://www.rarlab.com/rarnew.htm))

## Open source & cloud-native

- **Cilium Tetragon** — event-drop and TLS fixes, code review
- **Kubernetes** — controller, DNS and snapshot fixes
- **LZ4** — released fixes for data loss and unsafe overwrites
- **Cilium community** — member

### CKA & CKS

<img width="1824" height="867" alt="image" src="https://github.com/user-attachments/assets/6a24fbcb-a93f-4e29-94cb-9b5200a275db" />

<details id="cka-cks">
  <summary>CKA and CKS certificates - originals</summary>

  <img width="1238" height="958" alt="image" src="https://github.com/user-attachments/assets/3477086c-ec4f-4abf-b615-733bd56deb2e" />

  <img width="2475" height="1914" alt="image" src="https://github.com/user-attachments/assets/c23a41cb-e7a7-4263-bb63-1af526562d90" />

</details>

## Tech Stack

| Domain | Technologies |
| --- | --- |
| **Cloud** | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=FF9900) ![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white) |
| **CI/CD** | ![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat&logo=gitlab&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat&logo=argo&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white) |
| **Containers** | ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white) |
| **IaC** | ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white) ![CloudFormation](https://img.shields.io/badge/CloudFormation-232F3E?style=flat&logo=amazonwebservices&logoColor=white) |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white) |
| **Observability** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white) ![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=flat&logo=datadog&logoColor=white) ![ELK](https://img.shields.io/badge/ELK_Stack-005571?style=flat&logo=elasticstack&logoColor=white) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat&logo=redis&logoColor=white) |
| **OS** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=flat&logo=windows&logoColor=white) |

## [More about me, Resume/CV, etc](https://immanuwell.github.io)

▶ [immanuwell.github.io](https://immanuwell.github.io)

## Selected open-source projects

### a dockerfile linter that actually has opinions 🔥 (written in Rust btw)

- [github.com/immanuwell/dockerfile-roast](https://github.com/immanuwell/dockerfile-roast)

<img width="1800" height="862" alt="image" src="https://github.com/user-attachments/assets/e1739b57-5477-41b1-8f4e-193a54780482" />

### CKA/CKS lab that could actually break kubelet, systemd, containerd (uses LXC, Lima)

- [github.com/immanuwell/k16s-exam-simulator](https://github.com/immanuwell/k16s-exam-simulator)

<img width="2636" height="357" alt="image" src="https://github.com/user-attachments/assets/834a742c-8539-4c71-8dc7-abe81f5f81fe" />

### pktz - eBPF-powered network traffic monitor (per process, per connection, live)

- [github.com/immanuwell/pktz](https://github.com/immanuwell/pktz)
