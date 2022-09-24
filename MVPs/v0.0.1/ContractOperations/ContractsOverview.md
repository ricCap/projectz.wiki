# MVP

## Contracts
* Manager (upgradable, access control)
* ProjectInterface
* ProjectTemplate implements ProjectInterface (e.g MasterZ, psychologist)
* Project (NFT) is ProjectTemplate -> owned by Manager
* ProjectFundsManager

## On-chain data
* partner, participants...


## Template
* Info:
  1. Which and how many checkpoints belong to the templatr
  2. List of partecipants (projects)
  3. Guaranted return (maximum 30% / 50%) -> Cashback per checkpoint in case of failure
  4. Choose amount of cash for donation (fixed to 10\$ / 20\$ / 30\$ etc or free of choice ...)
  5. general info (list of partners, ...)

## Checkpoints
* Goals
  1. define progress of the project
  2. Can contain checklist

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
* Visualize list of projects which I am part of
* Monitoring
  1. Monitor new partecipants and organize Preliminary interviews.
  2. Approve new partecipants after interview
  3. Monitor participants (both ongoing and projects waiting for funds)
* Give feedbacks every x amount of time over partecipants.
* Approve checkpoints (money management?)
  * Generate QR code.
  * Make sure to share it with partecipant.
* Checkpoints overview (pending checkpoints)
* New participants view
* Withdraw

### Participants
* My project with roadmap and checkpoints description (checklist)
* notifications on checkpoints approved/failed

### Us
* Select partecipants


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