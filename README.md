# soju

Breakdown. flow of the SEV-0 incident, with marked delays and handovers
Anonimized.  Code bloack contains mermaid diagram.

Example of rendering ![the full size colourful picture render of the mermaid code below](soju-01.png) 


```mermaid
sequenceDiagram
    participant Customer
    participant TSE as Support Engineer (TSE)
    participant EM1 as EM1 (Shift 1)
    participant EM2 as EM2 (Shift 2)
    participant EM3 as EM3 (Shift 3)
    participant Backline
    participant Eng as Engineering
    participant AWS
    participant Slack as Incident Channel

    Note right of Customer: EM1 / EM2 / EM3 = Escalation Managers by shift (blameless abstraction)
    Note right of Customer: ⚠️ = Delay or process inefficiency
    Note right of Customer: 🔄 = Handoff between shifts


    Customer->>TSE: Reports outage
    TSE->>EM1: Escalate to Sev-0

    EM1->>Slack: Create incident channel & start coordination
    TSE->>Slack: Share logs, findings

    Backline->>Slack: Assist troubleshooting

    Note right of EM1: ⚠️ Delay #1:<br/>Paging confusion<br/>(ownership unclear)

    EM1->>Eng: Attempt to page Engineering (delayed)
    Eng-->>Slack: Late engagement

    Customer->>EM1: Requests Engineering presence

    Note over EM1,EM2: 🔄 Shift handover (US → APJ)

    EM1->>EM2: Handover context
    EM2->>Slack: Continue coordination
    TSE->>Slack: Continue troubleshooting

    EM2->>Eng: Re-page / follow-up ⚠️
    Eng-->>Slack: Intermittent participation

    AWS->>TSE: Infra investigation (latency)
    TSE->>Slack: Share AWS findings

    Backline->>Slack: Replication success ✅

    Note right of Eng: ⚠️ Delay #2:<br/>No consistent Eng owner<br/>Multiple participants

    Note over EM2,EM3: 🔄 Shift handover (APJ → EMEA/NA)

    EM2->>EM3: Handover context
    EM3->>Slack: Continue coordination

    Customer->>EM3: Continued pressure for resolution
    EM3->>Eng: Escalate again ⚠️

    Eng->>Slack: Deeper analysis (DB locks + Sentinel)

    Note right of Eng: ⚠️ Delay #3:<br/>Early signals not prioritized

    Eng->>TSE: Recommend workaround (remove Sentinel)
    TSE->>Customer: Apply workaround

    Customer->>TSE: Confirm recovery ✅

    EM3->>Slack: Declare stabilization
    EM3->>Customer: Communicate resolution
```
