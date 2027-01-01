# PaintGame

A multiplayer pixel-painting game that runs in the browser. A single canvas that all players share. They can move around, paint, and talk in chat.

Made with a javalin server

## Controls

w,a,s,d to move
shift to move faster
Q to pick the color underneath the player
M (hold) to show the full map
ENTER to chat, and send a mesage
Esc to cancel chat

## how it works
- client sends each player an id to identify them
- when the player connects they get a list of all tiles that are painted, and their locations
- every player reports their osition to the client every 50 ms, which then broadcasts it back to all players
- painting and chat actions are player triggered, get sent to the client, and then back to every player

this game gan be hosted by connecting to it on https://render.com/

it was hosted publicly at https://paintgame.onrender.com/ but has been deactivated

<img width="1504" height="857" alt="Screenshot 2026-12-31 at 5 56 05 PM" src="https://github.com/user-attachments/assets/b8ea7b78-4a63-4a5b-9939-e1b91d8e3b03" />
<img width="1505" height="854" alt="Screenshot 2026-12-31 at 5 56 19 PM" src="https://github.com/user-attachments/assets/83279c71-2234-4724-b153-9b84df3208af" />

