🧪 Flopworks (working title)

A browser ragdoll sandbox. Spawn floppy little test dummies, throw stuff at them, blow things up, and see what happens.

No downloads, no installs, no accounts. One HTML file that runs on PC and mobile.

▶️ Play it: https://<your-username>.github.io/<repo-name>/ (live once GitHub Pages is on)

What is it?

Flopworks is a 2D physics sandbox in the same vein as People Playground, Melon Sandbox and the Roblox ragdoll games. There are no levels, goals or score. You get a box of toys and a bunch of ragdolls, and the fun is whatever you make of it.

It's an original game. It's inspired by the genre, and it doesn't use any names, art or assets from those games.

🎯 Signature mechanic: TBD (chosen during the design pass; this is what makes Flopworks different from the others)

Features (planned for v1)
🧍 Ragdolls
Fully floppy bodies: head, two-part torso, arms and legs with realistic joint limits
Variants like a heavy one and a tiny one
Hit one hard enough and a limb pops off and the ragdoll goes limp. Damage is cartoony, never gory.
📦 Things to spawn
Category	Items
Props	Crate, ball, plank, barrel, dummy
Hazards	Bomb, spikes, spinning saw / fan
Machines	Thruster, piston, trampoline (at least one)
🛠️ Tools
Drag & fling: grab any limb or object and throw it
Pin / freeze: lock something in place
Rope: tie two things together
Explode: boom, right where you tap
Delete: clean up the mess
🌍 World
Pause, slow-mo, clear all, and undo the last spawn
Camera pan and zoom
Particles and screen shake on big hits
Controls
Action	PC	Mobile
Use current tool / grab	Left click + drag	One finger
Pan camera	Right click drag / middle mouse	Two-finger drag
Zoom	Scroll wheel	Pinch
Pause	Space	⏸️ button
Slow-mo	S	🐢 button
Undo last spawn	Ctrl + Z	↩️ button
Clear all	C	🗑️ button
Help	H	❓ button

Final shortcuts may change, so check the in-game help panel.

Tech
One file: index.html with all HTML, CSS and JavaScript inline
Custom physics: Verlet integration with distance and angle constraints. No physics library.
Rendering: HTML5 Canvas 2D. Everything is drawn in code, with no image files.
Input: Pointer Events, so mouse and touch use the same code path
Offline: works with no internet once loaded
Target: ~60fps with 15 ragdolls + 30 props on a mid-range laptop
Run it locally
Download or clone this repo
Double-click index.html
That's it
Roadmap ideas (v2+)
Sound effects (generated in code with the Web Audio API)
Save / load your contraptions
More machines: wheels, motors, hinges, buttons and wires
Liquids and fire
Custom ragdoll colours and outfits
Share-a-scene links
Credits

Designed and built with help from Claude. Inspired by the ragdoll sandbox genre. Not affiliated with People Playground, Melon Sandbox, Roblox, or any of their creators.
