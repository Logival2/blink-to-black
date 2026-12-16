# blink-to-black

Écran blanc qui passe en noir quand les deux yeux se ferment (MediaPipe FaceLandmarker, GPU, faible latence).

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Puis ouvrir http://localhost:8765 dans Chrome et autoriser la caméra.
Touches : `d` HUD, `f` plein écran. Seuils `CLOSE_T` / `OPEN_T` en haut du script.
