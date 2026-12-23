# Sundrift

A 3D arcade flying and racing game that runs in the browser. Skim a small starship down a flooded alien canyon, alone, against bots, or in live races with up to 8 friends.

**Play:** https://muhammedrizalke.github.io/sundrift/

## Controls

| | Computer | Phone |
|---|---|---|
| Steer | Mouse or WASD | Drag anywhere, or turn on tilt steering |
| Fire | Hold click or Space | Fires while you drag, or touch and hold with tilt |
| Boost | Shift | Boost button |
| Pause | P | Pause button |

## Playing with friends

Choose **Play with friends**, pick **Race** or **Sky arena**, press **Create a room**, and send the invite link. No account is needed. In a race, everyone presses Ready to start, and three hits shoot a rival down.

## Worlds

Pick one of four worlds for solo runs, races and the arena: Coral canyon, Frostfall (ice floes and snow), Cinder peak (a volcano and a lava sea) and Harbor city (towers and canals). In a room, everyone plays in the same world.

## Missions

Sixteen solo missions, four per world, each worth up to three stars. They cover flying, collecting, dogfights and boss fights. Stars unlock the Aqua, White and Black ship colors at 10, 24 and 40 stars. Progress is saved in your browser.

## Sky arena

An open island world for dogfights. Friends in the same room can drop in at any time, and the first to 10 shootdowns wins the round. Pick up repairs, triple shot and endless boost, and use the radar to find people. Bots fill in until a friend arrives.

Players connect directly to each other (WebRTC). The free PeerJS service introduces them, so players in a room can see each other's IP addresses. The room closes when the player who created it leaves.

## Code

The whole game is `index.html`. There is no build step: open it in a browser or put it on any static host. It includes [three.js](https://threejs.org) and [PeerJS](https://peerjs.com), both under the MIT license.
