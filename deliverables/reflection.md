# Module 7 – Lab 2: System Patching and SBOM Analysis

**Pablo Rodríguez**

## Initial and Final Results

The system used for this lab was Debian 12 (Bookworm). There was an initial problem with the Python installation during the Codespace setup. Removing the additional Python feature allowed the container to start correctly.

Syft detected 1,667 packages both before and after patching.

| Severity | Before | After |
|---|---:|---:|
| Critical | 51 | 51 |
| High | 358 | 352 |
| Medium | 439 | 432 |
| Low | 95 | 94 |
| Negligible | 848 | 848 |
| Unknown | 29 | 29 |
| Total | 1,820 | 1,806 |

The vulnerability reports contained 14 fewer findings after patching, a reduction of approximately 0.77%.

## Package Updates

Nine packages were successfully updated. Some examples are:

| Package | Previous version | Updated version |
|---|---|---|
| libpam0g | 1.5.2-6+deb12u2 | 1.5.2-6+deb12u3 |
| linux-libc-dev | 6.1.192-2 | 6.1.192-3 |
| patch | 2.7.6-7 | 2.7.6-7+deb12u1 |
| zlib1g-dev | 1:1.2.13.dfsg-1 | 1:1.2.13.dfsg-1+deb12u1 |

No additional updates were available after running the upgrade.

## CVE Investigation

CVE-2023-45853 is an integer overflow vulnerability in MiniZip that can cause a heap-based buffer overflow. Grype classified it as Critical and continued reporting it after the zlib1g-dev update. However, Debian explains that the affected component is not built into its zlib package, showing why vulnerability reports need further investigation.

References:
- https://nvd.nist.gov/vuln/detail/CVE-2023-45853
- https://security-tracker.debian.org/tracker/CVE-2023-45853

## Reflection

**1. Complete Mediation**

When a process attempts to open a protected file, the operating system should check its permissions every time. Security patches help maintain this protection by correcting weaknesses that could allow a process to bypass access controls.

**2. SBOM and Assurance**

Generating another SBOM provides updated information about the software installed on the system. In this lab, the package count stayed the same, but several versions changed and fewer vulnerabilities were reported, which demonstrates why verification after patching is important.

**3. Risks of Delaying Updates**

Delaying updates gives attackers more opportunities to exploit known weaknesses. It can also put other applications at risk because they depend on shared system libraries and services.

**4. Secure Design Lifecycle**

This exercise demonstrates that security requires maintenance throughout a system's lifetime. Identifying vulnerabilities, applying updates and checking the results form a continuous process rather than a task that is completed only once.