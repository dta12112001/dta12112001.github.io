# Lunar Sword

- Original URL: https://dta-gamedev.squarespace.com/lunar-sword
- Page title: Lunar Sword — Dong Ta - Game Programmer/Designer
- Screenshots: reference/screenshots/lunar-sword-desktop.png, lunar-sword-phone.png

## Layout

White sections, then the grey site footer. Two columns on desktop, one column on phone.

1. Intro section. Left column: H2 title, bold-italic info line, description, "Contributions:" list and an outlined "Download" button. Right column: the trailer video (Squarespace-hosted, 16:9, 1:09 long).
2. Feature row. Text left (H3 "Engine" and paragraph), screenshot right.
3. Feature row, flipped. Animated GIF left, text right (H3 "Entity Deserialized" and two paragraphs).
4. Feature row. Text left (H3 "Telemetry System" and paragraph), screenshot right.
5. Site footer.

On phone each row stacks as image, then heading, then text.

## Content

## Lunar Sword

***Platform: PC | Engine: Custom C++ | Development Time: 9 Months | Team Size: 7  
Play Time: 15- 20 minutes | Role: Programmer***

A 2D turn-based RPG where you create a party of up to 3 adventurers and battle enemies, unlocking new skills as you progress.

Contributions:

- Developed different parts of the engine such as the components for the ECS (Entity Component System) architecture, collision detection, player behaviors, and telemetry.
- Implemented various parts of gameplay such as the turn-based player interaction/gameplay and quick time events

[Button: Download](https://www.dropbox.com/scl/fi/hz52c9rgv5toy7tp37il6/LunarSword_setup.exe?rlkey=t9wdjbaw9j1gw5cul91weosao&dl=0)

Video: Lunar Sword trailer (Squarespace-hosted, 1:09). Saved as assets/videos/lunar-sword-trailer-video.ts and lunar-sword-trailer-audio.ts.

---

![Engine code screenshot](../assets/images/lunar-sword/engine-screenshot.png)

### Engine

Our game engine was built from the ground up using the ECS (Entity Component System) architecture. Created some of the systems used for the engine, as well as the objects to be used by these systems (such as physics and transform component)

---

![Entity JSON animation](../assets/images/lunar-sword/entity-deserialized.gif)

### Entity Deserialized

Each entity or game object is deserialized in a json file, and its data is read in whenever needed.

This not only allows designers to be able to create game objects and edit their parameters easily without needing to understand programming, it also allows us to make quick edits to its parameters (such as its transform or physics component parameters) without having to recompile the entire build.

---

![Telemetry output screenshot](../assets/images/lunar-sword/telemetry-system-screenshot.png)

### Telemetry System

Implemented a telemetry system that tracks all relevant data during gameplay and writes it to a text file. This allows us to identify issues relating to balancing, bugs, or AI behaviors.

## Videos on this page

- Squarespace-hosted trailer, 1:09. It cannot be embedded on GitHub Pages as is. Saved locally (see INVENTORY.md). Best plan: upload Dong's original file to YouTube and embed it.

## Outside links on this page

- Download (Dropbox): https://www.dropbox.com/scl/fi/hz52c9rgv5toy7tp37il6/LunarSword_setup.exe?rlkey=t9wdjbaw9j1gw5cul91weosao&dl=0
