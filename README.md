# Nitro Quiz Maze — GitHub Pages / PeerJS edition

Static HTML, CSS, JavaScript only. No Node.js server, database, Render, or credit card. The host browser coordinates the room over PeerJS data connections. PeerJS Cloud signaling and WebRTC connectivity require internet access and may be blocked by corporate firewalls/VPNs.

## Deploy
Upload **the contents of this folder** (index.html, admin.html, host.js, .nojekyll) to the root of a GitHub repository. Settings → Pages → Deploy from a branch → main / (root) → Save. Open `https://USERNAME.github.io/REPOSITORY/admin.html` to create a room, then share the participant link displayed there. Keep the host tab open.

## Play
Participants open the host's link, enter a unique name and join the lobby. The host starts the game and unlocks each next question manually. Each participant has the same 17×17 maze, a live rank panel, wrong-answer detours, and a continuous speed timer. Host sees the live score battle. Refresh recovery reconnects while the host tab and room remain alive.

## Limitations
The host browser is the only authority and stores session state in memory. Closing/reloading the host tab ends the session. GitHub Pages is static; no persistent database or secure authoritative server is available. This is suitable for a casual learning activity, not a tamper-proof competition. PeerJS signaling may be unavailable, and some corporate networks block WebRTC; test with two different laptops/networks before the event.

## Edit questions
The `QUESTIONS` array in index.html holds the 12 questions and answers. The host also needs the correct answer key, embedded in host.js as ANSWER_KEY. Update both together before starting a new room. Answer indices: A=0, B=1, C=2, D=3.
