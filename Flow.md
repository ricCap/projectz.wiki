```mermaid
flowchart TD
    FindCandidates --> CreateProject
    CreateProject --> DonationPeriodStarts
    DonationPeriodStarts --> EnoughDonations{Enough donations?}
    EnoughDonations --> |Yes| DonationPeriodEnds
    EnoughDonations --> |No| ProjectPostponed --> |ReEvaluateProject| CreateProject
    DonationPeriodEnds --> |Grace period until project start day| ProjectStarts --> Checkpoint
    Checkpoint --> CheckpointPassed{ChckpointPassed?}
    CheckpointPassed --> |No| ???
    CheckpointPassed --> AllCheckpointsPassed{AllCheckpointsPassed?}
    AllCheckpointsPassed --> |No - next checkpoint| Checkpoint
    AllCheckpointsPassed --> |Yes| ProjectEnds
```

```mermaid
journey
    title Investor journey
    section Onboarding
      Download wallet: 2: investor, us
      Top up wallet: 1: investor, us
      Select projects: 4: investor
      Donate: 4: investor      
    section Project started
      Receive feedback: 5: investor, us
    section Project ended
      Cashback: 5: investor, participant
```

```mermaid
journey
    title Partner journey
    section Onboarding
      Download wallet: 2: partner, us
      Top up wallet: 1: partner, us
      Select projects: 4: partner
      Donate: 4: partner      
    section Project started
      Receive feedback: 5: partner
    section Project ended
      Cashback: 5: partner
```