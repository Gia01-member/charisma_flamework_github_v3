# Charisma FlameWork (v3)

- PDF: Japanese supported via CID font (HeiseiKakuGo-W5) to avoid ■ tofu.
- UI: white background + Hiragino font stack (Hiragino on Mac; fallbacks elsewhere).
- Result layout: left (result/chart/PDF) and right (roadmap).
- Loading overlay on result page.

## Render
Build: pip install -r requirements.txt
Start: gunicorn wsgi:app
