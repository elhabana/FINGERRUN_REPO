# Finger Run

2D endless runner made with **Unity 6**. You are a hand running on two fingers through a farm: jump the obstacles, last as long as you can and beat your best score.

[![Finger Run cover: a hand running on two fingers across a farm](docs/cover.jpg)](https://vimeo.com/1165044149)

**[Watch the gameplay](https://vimeo.com/1165044149)** · [Project page on The Rookies](https://www.therookies.co/projects/95465)

## What it does

- **Endless run:** cows, birds and fences appear at random intervals, and the game keeps getting faster.
- **Score:** you earn points for every second you survive. Every 1,000 points the sky slowly changes colour.
- **Ranking:** the ten best scores are saved on your computer with the player's name.
- **Menus:** main menu, pause, options with volume and full screen, ranking and game over.

## Controls

| Action | Key |
|---|---|
| Jump | Space |
| Pause / options | Esc |

## Code

All in [`Assets/Scripts`](Porsiak/Assets/Scripts):

| Script | Role |
|---|---|
| [`GameManager`](Porsiak/Assets/Scripts/GameManager.cs) | Score, speed, music and sky colour |
| [`Player`](Porsiak/Assets/Scripts/Player/Player.cs) | Jump, animations and collisions |
| [`Spawner`](Porsiak/Assets/Scripts/Obstacles/Spawner.cs) | Random obstacles |
| [`Ranking Manager`](Porsiak/Assets/Scripts/Highscore/Ranking%20Manager.cs) | Saved top ten |
| [`MenuSystem`](Porsiak/Assets/Scripts/MenuScripts/MenuSystem.cs) | Menus, pause and restart |

## Open the project

1. Clone the repository: `git clone https://github.com/elhabana/FINGERRUN_REPO.git`
2. Open the `Porsiak` folder with Unity **6000.2.10f1**.
3. Open `Assets/Scenes/GAMESCENE.unity` and press Play.

## Credits

Academic project by [@elhabana](https://github.com/elhabana) and [@marqu3na](https://github.com/marqu3na).

Music: "Night Shade" by AdhesiveWombat.
