# 12 Mermaid flowchart examples

From the [Mermaid flowchart guide](https://markdific.com/guides/mermaid-flowchart-examples/). All examples are fictional. You may copy, change and reuse them, including for commercial work, without attribution.

Open this file in a Markdown app that renders Mermaid to see the flowcharts. For the Mermaid Live Editor or an .mmd file, copy only the lines inside a fence.

Tested on 15 December 2026 in Markdific 1.6.0 (Mermaid 11.17.2) and in Mermaid 11.15.0 and 10.9.6. Examples 4 and 9 use the @{ shape } syntax, which needs Mermaid 11.3.0 or later.

## 1. Approval Workflow Flowchart

```mermaid
flowchart TD
    A([Employee submits expense claim]) --> B[Team lead reviews]
    B --> C{Approved by lead?}
    C -->|No| R[Claim rejected]
    C -->|Yes| D{Amount over $500?}
    D -->|No| P[Finance pays the claim]
    D -->|Yes| E[Finance manager reviews]
    E --> F{Approved by finance?}
    F -->|Yes| P
    F -->|No| R
    R --> N[Employee notified with the reason]
    P --> Z([Done])
    N --> Z
    classDef yes fill:#e8f5e9,stroke:#2e7d32
    classDef no fill:#ffebee,stroke:#c62828
    class P yes
    class R no
```

## 2. CI/CD Pipeline Flowchart

```mermaid
flowchart TD
    push([Push to main]) --> build
    subgraph CI [Continuous integration]
        build[Install and build] --> lint[Lint] --> test[Unit tests]
    end
    test ==> stage
    subgraph CD [Continuous delivery]
        stage[Deploy to staging] --> smoke{Smoke tests pass?}
        smoke -->|Yes| approve[/Manual approval/]
        approve --> prod[Deploy to production]
    end
    smoke -->|No| fail[Notify team and stop]
    prod --> done([Release tagged])
    style fail fill:#ffebee,stroke:#c62828
```

## 3. Research Process Flowchart

```mermaid
flowchart TD
    Q[Define the research question] --> L[Literature review]
    L --> H[Form a hypothesis]
    H --> M[Choose methods and sample]
    M --> E{Ethics approval needed?}
    E -->|Yes| EA[Submit to ethics board] --> C
    E -->|No| C[Collect data]
    C --> A[Analyse data]
    A --> S{Results support the hypothesis?}
    S -->|Yes| W[Write up findings]
    S -->|No| R[Revise the hypothesis]
    R -.-> H
    W --> P[Peer review]
    P -->|Revisions requested| W
    P -->|Accepted| PUB([Publish])
```

## 4. Photo Editing Workflow Flowchart

```mermaid
flowchart TD
    import@{ shape: docs, label: "Import RAW files" } --> cull@{ shape: diam, label: "Keep?" }
    cull -->|No| reject@{ shape: stadium, label: "Move to rejects" }
    cull -->|Yes| basic[Basic edits: exposure, white balance, crop]
    basic --> retouch[Retouch and remove spots]
    retouch --> grade[Colour grade]
    grade --> check@{ shape: diam, label: "Client happy?" }
    check -->|Changes| retouch
    check -->|Yes| export@{ shape: lean-r, label: "Export JPEG and TIFF" }
    export --> archive@{ shape: cyl, label: "Archive originals" }
    export --> deliver@{ shape: doc, label: "Deliver gallery" }
```

## 5. User Sign-up Flowchart

```mermaid
flowchart TD
    start((Start)) --> form[User fills in sign-up form]
    form --> valid{Email and password valid?}
    valid -->|No| err[Show field errors] --> form
    valid -->|Yes| exists{Email already registered?}
    exists -->|Yes| login[Offer to sign in or reset password]
    exists -->|No| create[Create account]
    create --> mail[Send verification email]
    mail --> verified{Link clicked within 24 hours?}
    verified -->|Yes| active[Account active]
    verified -->|No| resend[Offer to resend the email] -.-> mail
    active --> welcome[Show welcome screen]
    welcome --> stop(((End)))
```

## 6. Support Ticket Triage Flowchart

```mermaid
flowchart TD
    T[New ticket] --> K{Service down for many users?}
    K -->|Yes| P1[Priority 1: page on-call engineer]
    K -->|No| B{Billing or account question?}
    B -->|Yes| BIL[Route to billing team]
    B -->|No| BUG{Bug with steps to reproduce?}
    BUG -->|Yes| ENG[Priority 2: create engineering issue]
    BUG -->|No| HOW{Answered in the help center?}
    HOW -->|Yes| KB[Reply with help article and close]
    HOW -->|No| L1[Priority 3: first-line support]
    class P1 p1
    class ENG p2
    class L1,BIL,KB p3
    classDef p1 fill:#ffcdd2,stroke:#b71c1c,stroke-width:2px
    classDef p2 fill:#ffe0b2,stroke:#e65100
    classDef p3 fill:#e3f2fd,stroke:#1565c0
```

## 7. Decision Tree Flowchart

```mermaid
flowchart TD
    Q{What do you want to show?} -->|Steps and choices| F[Flowchart]
    Q -->|Messages between systems| S[Sequence diagram]
    Q -->|Parts of a whole| P[Pie chart]
    Q -->|Events in time order| TQ{Exact dates and durations?}
    TQ -->|Yes| G[Gantt chart]
    TQ -->|No| T[Timeline]
    click F "https://mermaid.js.org/syntax/flowchart.html" "Flowchart syntax" _blank
    click S "https://mermaid.js.org/syntax/sequenceDiagram.html" "Sequence diagram syntax" _blank
    click P "https://markdific.com/guides/mermaid-pie-chart-examples/" "Pie chart examples" _blank
    click G "https://mermaid.js.org/syntax/gantt.html" "Gantt syntax" _blank
    click T "https://markdific.com/guides/mermaid-timeline-examples/" "Timeline examples" _blank
```

## 8. Git Branching Flowchart

```mermaid
flowchart TD
    main1[(main)] --> branch[Create feature branch]
    branch --> commit[Commit changes]
    commit --> push[Push and open pull request]
    push --> ci{CI checks pass?}
    ci -->|No| fix[Fix and push again] --> ci
    ci -->|Yes| review{Approved in review?}
    review -->|Changes requested| commit
    review -->|Approved| merge[Squash and merge]
    merge --> main2[(main)]
    main2 --> del[Delete the branch]
    main2 -.->|on tag| release([Release build])
```

## 9. Data Pipeline Flowchart

```mermaid
flowchart TD
    subgraph Sources
        direction LR
        app[(App database)] ~~~ crm[(CRM)] ~~~ csv@{ shape: docs, label: "CSV exports" }
    end
    Sources --> extract
    subgraph Pipeline [Nightly pipeline]
        extract[Extract] --> clean[Clean and deduplicate] --> transform[Join and aggregate]
        transform --> qc{Row counts OK?}
    end
    qc -->|Yes| wh[(Data warehouse)]
    qc -->|No| alert[Alert data team]
    wh --> dash[Dashboards]
    wh --> ml[Forecast model]
```

## 10. Incident Response Flowchart

```mermaid
flowchart TD
    detect([Alert fires or user report]) --> ack[On-call engineer acknowledges]
    ack --> sev{Severity?}
    sev -->|SEV1: outage| war[Open incident channel and call]:::sev1
    sev -->|SEV2: degraded| inv[Investigate in team channel]:::sev2
    sev -->|SEV3: minor| ticket[Create ticket for next workday]:::sev3
    war --> status[Post status page update]
    war --> mitigate[Mitigate: roll back or fail over]
    inv --> mitigate
    mitigate --> verify{Service healthy?}
    verify -->|No| mitigate
    verify -->|Yes| resolve[Resolve the incident]
    resolve --> pm[Write blameless postmortem]
    pm --> actions[Track follow-up actions]
    classDef sev1 fill:#ffcdd2,stroke:#b71c1c,stroke-width:2px
    classDef sev2 fill:#ffe0b2,stroke:#e65100
    classDef sev3 fill:#fff9c4,stroke:#f9a825
```

## 11. Project Timeline Flowchart

```mermaid
flowchart TD
    subgraph Q1 [Q1: Discovery]
        direction LR
        a1[User interviews] --> a2[Problem statement]
    end
    subgraph Q2 [Q2: Build]
        direction LR
        b1[Prototype] --> b2[Beta with 20 customers]
    end
    subgraph Q3 [Q3: Launch]
        direction LR
        c1[Pricing and docs] --> c2[Public launch]
    end
    Q1 ==> m1{{Milestone: scope signed off}} ==> Q2
    Q2 ==> m2{{Milestone: beta review}} ==> Q3
    classDef milestone fill:#fff3e0,stroke:#ef6c00
    class m1,m2 milestone
```

## 12. Two-Factor Login Flowchart

```mermaid
flowchart TD
    A[Enter email and password] --> B{Credentials correct?}
    B -->|No| C[Add 1 to failed attempts]
    C --> D{5 failed attempts?}
    D -->|No| A
    D -->|Yes| E[Lock account for 15 minutes]
    B -->|Yes| F{Two-factor enabled?}
    F -->|No| OK([Signed in])
    F -->|Yes| G[/Enter 6-digit code/]
    G --> H{Code valid?}
    H -->|Yes| OK
    H -->|No| I[Show error] --> G
```
