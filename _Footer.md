Class: Player
Responsibilities: 
- Represent a player in the app, including their username and current score.

Collaborators: 
- QRScanner class
- Leaderboard class

---

Class: QRScanner
Responsibilities: 
- Read QR Codes and determine their properties, such as type, value, and points.

Collaborators: 
- Player class
- QRCode class

---

Class: QRCode
Responsibilities: 
- Represent a QR Code in the app, including its type, value, and points.

Collaborators: 
- QRScanner class
- Leaderboard class

---

Class: Leaderboard
Responsibilities: 
- Keep track of the ranking of players based on their total points from scanning QR Codes.

Collaborators: 
- Player class
- QRCode class
