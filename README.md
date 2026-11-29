# Pokédex

Pokédex desktop app built with PyQt6, QtWebEngine and PokeAPI.
Python hosts the window and a persistent SQLite cache; the UI and all async API calls run in JavaScript, connected through QWebChannel.

## Screenshot

<img width="1906" height="1110" alt="image" src="https://github.com/user-attachments/assets/ed9579c7-d23d-4c7a-85ae-f7489632c366" />

## Run

```
pip install -r requirements.txt
python main.py
```

## Layout

- `main.py` – window, QWebChannel bridge, SQLite cache
- `web/` – `index.html`, `style.css`, `app.js`

Cache is stored in `~/.pokedex_qt/cache.db`.
