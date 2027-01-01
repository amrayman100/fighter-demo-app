# Fighter demo

An early test of a fighting game, for Android phones (arm64) and Linux (x86_64). Seven kicks, feints, counters, a computer to fight, and a
mode for two players.

## Android

**[Download the app](https://github.com/amrayman100/fighter-demo-app/releases/latest/download/fighter_demo.apk)**, open it, and allow your
browser to install apps when Android asks. If you have version 0.1, remove it once. Later versions install over each other.

## Linux

```sh
curl -L https://github.com/amrayman100/fighter-demo-app/releases/latest/download/fighter_demo_linux.tar.gz | tar xz
./fighter-demo/install.sh
```

That installs it for you alone, without a password, with an entry among your programs. Do the same again for a newer version.
`./fighter-demo/install.sh --remove` takes it away. It needs glibc 2.35 or newer: Ubuntu 22.04, Debian 12, Fedora 36, SteamOS 3.

## How to play

| | Controller | Keys | Second player's keys | Phone |
|---|---|---|---|---|
| Move | stick | WASD | arrows | left thumb |
| Kicks. Hold for the head | X Y B | J K L | 1 2 3 | FRONT BACK TURN |
| Tornado kick | forward and B | forward and L | forward and 3 | forward and TURN |
| Step. To the side, it beats all kicks that go straight | A | Space | Enter | STEP |
| Guard the body. While the knee is up: feint | RB | Shift | 0 | GUARD |
| Guard the head | RT | Q | . | GUARD UP |
| Switch stance | LB | I | 5 | FEET |
| Pause | MENU | Esc | Esc | PAUSE |

The second player's numbers are on the number pad. With two players, each presses a button on what they want to play with.

Made with [Godot Engine](https://godotengine.org/license).
