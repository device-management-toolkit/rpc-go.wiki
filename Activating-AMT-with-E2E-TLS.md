```mermaid
flowchart TD
    Start([AMT Provisioning]) --> VersionCheck{AMT Version?}

    %% AMT 19+ Branch
    VersionCheck -->|19+| ODCA[ODCA cert present<br>and validatable]
    ODCA -->|Pre-Provisioning| Act19[Activates to CCM<br>over e2e TLS on port 16993<br>RPS: amt_pre_tls_reject = true]
    Act19 -->|Post-Provisioning| Self19[AMT generates its own<br>self-signed cert for<br>all future connections]
    Self19 --> RPS19[RPS: amt_post_tls_reject = false]

    %% AMT 18- with --tls-tunnel
    VersionCheck -->|18 and below| TLSCheck{--tls-tunnel<br>flag set?}

    TLSCheck -->|Yes| NoODCA[No ODCA cert available]
    NoODCA -->|Pre-Provisioning| Act18TLS[Activates to CCM<br>over non-TLS port 16992]
    Act18TLS -->|Post-Provisioning| VersionCheck2{AMT Version?}

    VersionCheck2 -->|16 - 18| Self16[AMT generates its own<br>self-signed cert]
    Self16 --> RPS16[RPS: amt_post_tls_reject = false]

    VersionCheck2 -->|15 and below| DMT[RPS generates DMT<br>self-signed cert and<br>adds it to AMT]
    DMT --> RPS15[RPS: amt_post_tls_reject = true<br>RPS owns the DMT root cert]

    %% AMT 18- without --tls-tunnel
    TLSCheck -->|No| Act18Plain[Activates to CCM<br>over non-TLS port 16992]
    Act18Plain -->|Post-Provisioning| NoTLS[No certs used or added<br>remains on port 16992]
    NoTLS --> RPS18Plain[Both RPS TLS configs<br>not applicable]

    %% Styling
    classDef version19 fill:#2563eb,stroke:#1e40af,color:#fff
    classDef version18tls fill:#7c3aed,stroke:#5b21b6,color:#fff
    classDef version15 fill:#0891b2,stroke:#0e7490,color:#fff
    classDef version18plain fill:#64748b,stroke:#475569,color:#fff
    classDef decision fill:#f59e0b,stroke:#d97706,color:#000
    classDef rps fill:#dc2626,stroke:#b91c1c,color:#fff
    classDef rpsok fill:#16a34a,stroke:#15803d,color:#fff

    class ODCA,Self19 version19
    class Act19 rpsok
    class NoODCA,Act18TLS,Self16 version18tls
    class DMT version15
    class Act18Plain,NoTLS version18plain
    class VersionCheck,TLSCheck,VersionCheck2 decision
    class RPS19,RPS16,RPS18Plain rps
    class RPS15 rpsok
```