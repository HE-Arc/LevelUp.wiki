## Séquence : un utilisateur joue à un jeu

```mermaid
sequenceDiagram
    User->>+Frontend: List games
    Frontend->>+Backend: Fetch games list
    Backend->>-Frontend: 
    Frontend->>-User: Shows list
    User->>+Frontend: Chooses game
    Frontend->>-User: Starts game
    User->>+Frontend: Completes game
    Frontend->>Backend: Saves score
    Frontend->>-User: Shows score
```