```mermaid
flowchart TD
    Start([AMT Provisioning]) --> VersionCheck{AMT Version?}

    %% AMT 19+ Branch
    VersionCheck -->|19+| ODCA[ODCA cert present<br>and validatable]
    ODCA -->|Pre-Provisioning| Act19[Activates to CCM<br>over e2e TLS on port 16993<br>rejectUnauthorized = true is valid]
    Act19 -->|Post-Provisioning| Self19[AMT switches to<br>self-signed cert for<br>all future connections]
    Self19 --> RPS19[rejectUnauthorized = false<br>required in RPS]

    %% AMT 18- with --tls-tunnel
    VersionCheck -->|18 and below| TLSCheck{--tls-tunnel<br>flag set?}

    TLSCheck -->|Yes| NoODCA[No ODCA cert available]
    NoODCA -->|Pre-Provisioning| Act18TLS[Activates to CCM<br>over non-TLS port 16992]
    Act18TLS -->|Post-Provisioning| Self18TLS[RPS injects self-signed cert<br>then reconnects over TLS]
    Self18TLS --> RPS18TLS[rejectUnauthorized = false<br>required in RPS]

    %% AMT 18- without --tls-tunnel
    TLSCheck -->|No| Act18Plain[Activates to CCM<br>over non-TLS port 16992]
    Act18Plain -->|Post-Provisioning| NoTLS[No certs used or added<br>remains on port 16992]
    NoTLS --> RPS18Plain[rejectUnauthorized<br>is irrelevant]

    %% Styling
    classDef version19 fill:#2563eb,stroke:#1e40af,color:#fff
    classDef version18tls fill:#7c3aed,stroke:#5b21b6,color:#fff
    classDef version18plain fill:#64748b,stroke:#475569,color:#fff
    classDef decision fill:#f59e0b,stroke:#d97706,color:#000
    classDef rps fill:#dc2626,stroke:#b91c1c,color:#fff
    classDef rpsok fill:#16a34a,stroke:#15803d,color:#fff

    class ODCA,Self19 version19
    class Act19 rpsok
    class NoODCA,Act18TLS,Self18TLS version18tls
    class Act18Plain,NoTLS version18plain
    class VersionCheck,TLSCheck decision
    class RPS19,RPS18TLS,RPS18Plain rps
```