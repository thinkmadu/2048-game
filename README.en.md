<h1 align="center">2048</h1>

<p align="center">One of my first Python projects: the 2048 game with Pygame, four difficulty levels and a ranking.</p>

<p align="center">
  <a href="README.md" title="Ler em português" aria-label="Ler em português">Português</a> · <strong>English</strong>
</p>

---

It has a light and a dark theme, and the ranking is stored in SQLite.

<img src="images/menu.jpg" alt="Game menu with theme, difficulty and the Play and Ranking buttons" width="320"> <img src="images/game.jpg" alt="2048 board during a game" width="320">

With [uv](https://docs.astral.sh/uv/) installed:

```bash
uv run --python 3.12 --with pygame main.py
```

The difficulty is the tile you need to build to win: 256, 512, 1024 or 2048.

## Credits

The `pygame_textinput` folder is by [Silas Gyger](https://github.com/Nearoo/pygame-text-input), under the MIT license. The `LICENSE` and `setup.py` files belong to that library.

Kept here as a record of where I started.
