# MVP

## Contracts
* Manager (upgradable, access control)
* ProjectInterface
* ProjectTemplate implements ProjectInterface (e.g MasterZ, psychologist)
* Project (NFT) is ProjectTemplate -> owned by Manager
* ProjectFundsManager

## On-chain data
* partner, participants...


# Actors
* partners
* participants
* donors
* us

# UI
### All
* Change wallet address

### Donors
* Value proposition + FAQ + onboarding guides...
* List of project categories/templates
  * List of projects
  * Finance project
* Feedback dashboard (financed projects)
  * notifications on checkpoints approved/failed

### Partner
* List of projects which I am part of
* Monitor participants (both ongoing and projects waiting for funds)
* Approve checkpoints (money management?)
* Checkpoints overview (pending checkpoints)
* New participants view
* Withdraw

### Participants
* My project with roadmap and checkpoints description (checklist)
* notifications on checkpoints approved/failed


# Requisites
* [1] Checkpoints should match payment points throughout the project. E.g, a candidate that subscribes to a partner's platform can be a checkpoint for the subscribtion fee payed to the partner.
* [5] All users should be able to change their default wallet (all payments should then be redirected to the new wallet)

# MVP v0.0.1
Admins can create projects, approve checkpoints and ...

## Manager
* createProject()
* listProjects()

## Project
* getInfo()
* donate()
* startProject()
* listCheckpoints()
* getCheckpoint(id)
* approveCheckpoint(id)
* endProject()
* returnFunds() aka kill switch
  * calls endProject()
  * return remaining funds to donors (?)
* withdrawFunds()