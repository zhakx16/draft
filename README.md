# Zak Lord — Gothic Art Archive

Personal portfolio and digital archive of **Zakaria Filali (Zak Lord)**, from Fès, Morocco.

A cabinet of curiosities: visual experiments, cinema, books, and digital relics —
built as a dark, gothic-inspired single-page site with shelves, character art,
and a locked library section currently under construction.

## About

- **Creator:** Zakaria Filali — Multimedia & Customer Service Specialist
- **Live links:** [Linktree](https://linktr.ee/zaklord) · [GitHub](https://github.com/zhakx16) · [Instagram](https://instagram.com/elf_zak)

## Structure

| File | Purpose |
|---|---|
| `index.html` | The portfolio site (inline CSS/JS): hero, shelves, atelier cards, portals |
| `assets/*.b64` | Character art, base64-encoded and loaded at runtime |
| `character.jpg.b64` | Portrait used on the "character" shelf |
| `portfolio/index.html` | Redirect stub to the Vercel deployment |
| `yes_page.html`, `yes_style.css`, `script.js`, `styles.css` | Legacy interactive "Yes/No" page — kept from the original template |

## Run locally

```bash
git clone https://github.com/zhakx16/draft.git
cd draft
python3 -m http.server 8000
# open http://localhost:8000
```

## License

MIT — see [LICENSE](LICENSE). Built for creativity and learning; please give credit when using it in public.
