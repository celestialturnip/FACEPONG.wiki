Since I made this game in 30 days, there were many things that were cut from scope. I've captured everything I noted down but did not make the final release in case I ever want to revisit this game or if anyone reading this wants to improve the game.

## Features:
- Add local multi-player.
- When the ball enters a net, have the ball bounce out and have play continue.
- Add a space "asteroids" level where asteroids are on the playing field. When a ball hits one, it breaks into smaller asteroids.
- Add a "challenge mode" where you must beat all five levels in a row without losing.
- Add a "popcorn mode" where you watch AI play (and maybe bet on them).
- Allow player to choose their starting position each level.
- Add different win conditions for levels (e.g. lose all health within 10 seconds).
- Add power-ups for players with less health.
- Add player reactions when a goal is scored.
- Add mushroom power-up to increase/decrease player size.
- Add more random cars and trucks.
- Update arrows on Face Selection screen to light up when toggled.
- Add car honking when not moving.

## Refactor:
- Create common fade_in and fade_out AnimationPlayer component for enemies

## Bugs:
- Fix signal emission by Player node. Currently, if a player emits "player_health_changed", all four nets receive it and unnecessarily update their UI. A reference to the emitting player should be passed in.
- Fix spawn location of power-ups to avoid being on top of obstacles (e.g. trees, gravestones).
- Fix situation where if a player touches the ball, dies, and then hits a power-up, the power-up will try to affect a null reference.

