# RPC Health Checks - Single Master Checklist Matrix

Detailed source: [RPC Health / Readiness Command — Consolidated Check List](rpc-health-checks-consolidated)

Keyword used in this table:

- R = Required
- C = Conditional (depends on path, policy, or AMT password/session)
- N/A = Not applicable

Brief column meanings:

- BIOS+MEI: AMT enabled in BIOS + MEI driver present
- Mode+Type: device type and control mode detection
- Net Links: wired/wireless support and link status
- LMS: LMS running status
- WSMAN: local WSMAN session availability
- CIRA: CIRA config, connected state, prerequisites
- Conn+Endpoint: connection mode + endpoint reachability
- DNS (ACM): DNS suffix correctness for ACM provisioning/upgrade
- KVM: KVM enabled + monitor + OCR check
- TLS+Consent: TLS trust inventory + redirection/consent baseline

| Device Type | State | Path | BIOS+MEI | Mode+Type | Net Links | LMS | WSMAN | CIRA | Conn+Endpoint | DNS (ACM) | KVM | TLS+Consent | SOL | IDE-R |
|-------------|-------|------|----------|-----------|-----------|-----|-------|------|---------------|-----------|-----|-------------|-----|-------|
| non-AMT/non-vPro | not activated | N/A | R | R | C | C | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| ISM | pre-provisioned | N/A | R | R | R | R | N/A | N/A | N/A | C | N/A | N/A | N/A | N/A |
| vPro/AMT | pre-provisioned | N/A | R | R | R | R | N/A | N/A | N/A | R | N/A | N/A | N/A | N/A |
| ISM | CCM | CIRA | R | R | R | R | C | R | C | C | N/A | C | C | N/A |
| ISM | CCM | direct connection | R | R | R | R | C | N/A | R | C | N/A | C | C | N/A |
| ISM | ACM | CIRA | R | R | R | R | C | R | C | N/A | N/A | C | C | N/A |
| ISM | ACM | direct connection | R | R | R | R | C | N/A | R | N/A | N/A | C | C | N/A |
| vPro/AMT | CCM | CIRA | R | R | R | R | C | R | C | R | C | C | C | C |
| vPro/AMT | CCM | direct connection | R | R | R | R | C | N/A | R | R | C | C | C | C |
| vPro/AMT | ACM | CIRA | R | R | R | R | C | R | C | N/A | R | R | R | R |
| vPro/AMT | ACM | direct connection | R | R | R | R | C | N/A | R | N/A | R | R | R | R |

Note:

- For ISM in this matrix, KVM is not applicable while SOL is applicable.
- Password-dependent checks are Conditional because they become unavailable when AMT password is not provided.
- In CCM on vPro/AMT, KVM behavior is consent-policy driven; therefore KVM checks are Conditional in vPro/AMT CCM rows.
