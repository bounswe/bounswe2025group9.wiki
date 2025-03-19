## Template

```mermaid
sequenceDiagram
    actor Client
    Client->>Object1: request(data)
    activate Object1
    
    Object1->>Object2: processData(data)
    activate Object2
    Object2->>Database: query(data)
    activate Database
    Database-->>Object2: result
    deactivate Database
    Object2-->>Object1: processedResult
    deactivate Object2
    
    alt success
        Object1-->>Client: response(result)
    else error
        Object1-->>Client: errorResponse(error)
        deactivate Object1
    end

```

## [Scenario 6: Resetting Password](https://github.com/bounswe/bounswe2025group9/wiki/Scenario-6:-Kadir-Resets-His-Password)

```mermaid
sequenceDiagram
    actor Kadir
    participant LoginPage 
    participant AuthorizationAPI 
    participant Database 
    
    Kadir->>LoginPage: requestPasswordReset(username)
    activate LoginPage 
    
    LoginPage->>AuthorizationAPI: validateResetRequest(username)
    activate AuthorizationAPI 
    AuthorizationAPI->>Database: getUserEmail(username)
    activate Database 
    Database-->>AuthorizationAPI: userEmail
    deactivate Database
    AuthorizationAPI-->>LoginPage: resetToken
    deactivate AuthorizationAPI
    
    alt status == 200 (email found)
        LoginPage-->>Kadir: resetEmailSent
        
        Kadir->>LoginPage: submitNewPassword(resetToken, newPassword)
        LoginPage->>AuthorizationAPI: validateToken(resetToken)
        activate AuthorizationAPI 
        AuthorizationAPI->>Database: updatePassword(username, newPasswordHash)
        activate Database 
        Database-->>AuthorizationAPI: passwordUpdateResponse
        deactivate Database
        AuthorizationAPI-->>LoginPage: passwordUpdateResponse
        deactivate AuthorizationAPI
        
        alt status == 200 (password update successful)
            LoginPage-->>Kadir: passwordResetSuccess
        else status != 200 (password update failed)
            LoginPage-->>Kadir: passwordResetError
        end
        
    else status != 200 (email not found)
        LoginPage-->>Kadir: userNotFound
    end
    
    deactivate LoginPage
```
