# MVP

Project from day 0 to project completed

Pre-requisites:
* Website/smart contracts ready
* Onboarding plan
  * Partners are ready (already on board)

Partners:
* onlus (to find people)
* courses platforms
* psychological support

How:
* Find candidates through onlus associations

```mermaid
flowchart TD
    FindPartners --> Onboarding
    Onboarding --> CreateProject
    FindOnlus --> FindCandidates
    FindCandidates
    FindCandidates --> Eligible{Eligible?}
    Eligible --> |Yes| Onboarding
    
    CreateProject --> DonationPeriodStarts
    CreateProject --> MarketingCampaign
    DonationPeriodStarts --> EnoughDonations{Enough donations?}
    EnoughDonations --> |Yes| DonationPeriodEnds
    EnoughDonations --> |No| DonationsReturned --> |ReEvaluateProject| CreateProject
    DonationPeriodEnds --> ProjectStarts
    DonationPeriodEnds --> CandidateMarketing
    ProjectStarts --> Checkpoint
    CriticalFailure{CriticalFailure} --> |AdminCancelsProject| ReturnFunds
    Checkpoint --> CheckpointPassed{ChckpointPassed?}
    CheckpointPassed --> |DelayCheckpoint| CheckpointPassed
    CheckpointPassed --> |MiserablyFailed| ReturnFunds
    ReturnFunds --> ProjectEnds
    CheckpointPassed --> |Yes| AllCheckpointsPassed{AllCheckpointsPassed?}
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