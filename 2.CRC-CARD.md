## Class: Player

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a player in the app, including their username and current score. | QRScanner class |
|                 | Leaderboard class |

## Class: QRScanner

| Responsibilities | Collaborators |
|------------------|---------------|
| Read QR Codes and determine their properties, such as type, value, and points. | Player class |
|                 | QRCode class |

## Class: QRCode

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a QR Code in the app, including its type, value, and points. | QRScanner class |
|                 | Leaderboard class |

## Class: Leaderboard

| Responsibilities | Collaborators |
|------------------|---------------|
| Keep track of the ranking of players based on their total points from scanning QR Codes. | Player class |
|                 | QRCode class |
