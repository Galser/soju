# soju

Breakdown. flow of the SEV-0 incident, with marked delays and handovers
Anonimized.  Code bloack contains mermaid diagram.

Example of rendering ![the full size colourful picture render of the mermaid code below](soju-02.png) 


```mermaid
sequenceDiagram
    participant Customer
    participant TSE as Support Engineer (TSE)
    participant EM1 as EM1 (Shift 1)
    participant EM2 as EM2 (Shift 2)
    participant EM3 as EM3 (Shift 3)
    participant EM4 as EM4 (Shift 4)
    participant Backline
    participant Eng as Engineering
    participant AWS
    participant Slack as Incident Channel


    Customer->>TSE: Reports outage
    TSE->>EM1: Escalate to Sev-0

    EM1->>Slack: Create incident channel & start coordination
    TSE->>Slack: Share logs, findings

    Backline->>Slack: Assist troubleshooting

    Note right of EM1: ⚠️ Delay 

    EM1->>Eng: Attempt to page Engineering (delayed)
    Eng-->>Slack: Late engagement

    Customer->>EM1: Requests Engineering presence

    Note over EM1,EM2: 🔄 Shift handover (US → APJ)
      EM1->>EM2: Handover contente
      EM2->>Slack: Continue coordinati
      TSE->>Slack: Continue troubleshooti
    Note over EM3,EM4: 🔄 Shift handover (IND --> EMEA)
      EM3->>Eng: Re-page / follow-up 
      Eng-->>Slack: Intermittent participati
      AWS->>TSE: Infra investigation (latenc)
      TSE->>Slack: Share AWS findin
      Backline->>Slack: Replication success
      Note right of Eng: ⚠️ Delay
      Note over EM2,EM4: 🔄 Shift handover (APJ → EMEA)
        EM2->>EM4: Handover con
        EM4->>Slack: Continue coordina
        Customer->>EM4: Continued pressure for resolu
        EM4->>Eng: Escalate agai
        Eng->>Slack: Deeper analysis (DB locks + Senti)
        Note right of Eng: ⚠️ Delay
        Eng->>TSE: Recommend workaround (remove Senti)
        TSE->>Customer: Apply workar
        Customer->>TSE: Confirm recove
        EM4->>Slack: Declare stabiliza
        EM4->>Customer: Communicate resolu
```
