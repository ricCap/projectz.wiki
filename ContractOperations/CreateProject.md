# Create a new project

Requires `ADMIN_ROLE` on the `Manager` contract.

```mermaid
sequenceDiagram
    participant Admin
    participant Manager
    Admin->>Manager: Create new project
    loop Conditions
        Manager->>Manager: isRole(ADMIN_ROLE, msg.sender)
    end
    loop Effects
        Manager->>Manager: createProject()
        Manager->>Admin: emit ProjectCreated
    end
    loop Interactions
        Manager->>Manager: None
    end    
```