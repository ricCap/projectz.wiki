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

Partners might have requirements for the candidates

How:
* Find candidates through onlus associations

```mermaid
flowchart TD
    FindPartners --> FindCandidates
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
