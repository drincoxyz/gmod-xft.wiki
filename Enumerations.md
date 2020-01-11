Enumerations are predefined global variables that never change.

# STATE

These define the current state of the game.

| Name             | Decimal | Description                    |
|------------------|---------|--------------------------------|
| STATE_PRE_MATCH  | 0       | Before the match has begun.    |
| STATE_PRE_ROUND  | 1       | Before the round has begun.    |
| STATE_IN_ROUND   | 2       | A round is currently underway. |
| STATE_POST_ROUND | 3       | After the round has ended.     |
| STATE_POST_MATCH | 4       | After the match has ended.     |

# TEAM

These define the ID of each team.

| Name          | Decimal | Description      |
|---------------|---------|------------------|
| TEAM_SPECTATE | 0       | Spectating team. |
| TEAM_RED      | 1       | Red Rhinos.      |
| TEAM_BLUE     | 2       | Blue Bulls.      |
| TEAM_GREEN    | 3       | Green Gators.    |
| TEAM_YELLOW   | 4       | Yellow Yaks.     |

# TEAM_DENY

These define reasons for denying a player's request to join a team.

| Name               | Decimal | Description                              |
|--------------------|---------|------------------------------------------|
| TEAM_DENY_INVALID  | 0       | Team doesn't exist.                      |
| TEAM_DENY_COOLDOWN | 1       | Player is still on team switch cooldown. |
| TEAM_DENY_ALREADY  | 2       | Player is already on the team.           |
| TEAM_DENY_INACTIVE | 3       | The team isn't assigned to a team slot.  |