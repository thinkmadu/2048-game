# 2048

Um dos meus primeiros projetos em Python: o jogo 2048 com Pygame, tema claro ou escuro, quatro dificuldades e ranking salvo em SQLite.

<img src="images/menu.jpg" alt="Menu do jogo com tema, dificuldade e botões Jogar e Ranking" width="320"> <img src="images/game.jpg" alt="Tabuleiro do 2048 durante uma partida" width="320">

Com o [uv](https://docs.astral.sh/uv/) instalado:

```bash
uv run --python 3.12 --with pygame main.py
```

A dificuldade é a peça que você precisa formar para vencer: 256, 512, 1024 ou 2048.

## Créditos

A pasta `pygame_textinput` é de [Silas Gyger](https://github.com/Nearoo/pygame-text-input), sob licença MIT. Os arquivos `LICENSE` e `setup.py` são dessa biblioteca.

Fica aqui como registro de onde comecei.
