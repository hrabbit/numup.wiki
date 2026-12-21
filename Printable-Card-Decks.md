# Printable A4 Card Decks

NumUp uses a **104-card deck**:
- **60 Number Cards**: 6 copies each of `0`–`9` (with orientation underlines on both center and corner `6` and `9` digits).
- **44 Operation Cards**: `14 × +` (sky blue), `14 × −` (emerald), `10 × ×` (amber), `6 × ÷` (violet) — matching the **NumUp** logo palette and labeled `OPERATOR` so they remain distinct even in black-and-white printing.

## Download Ready-to-Print PDFs

| Edition | Download | Card Size (2:3) | Grid | A4 Pages |
|---|---|---|---|---|
| **Compact Playtest Deck** | [numup_cards_a4_compact.pdf](https://raw.githubusercontent.com/hrabbit/numup/main/reports/numup_cards_a4_compact.pdf) | `30 mm × 45 mm` | 5 × 6 (30/page) | 4 pages |
| **Standard Playing Card Deck** | [numup_cards_a4_standard.pdf](https://raw.githubusercontent.com/hrabbit/numup/main/reports/numup_cards_a4_standard.pdf) | `60 mm × 90 mm` | 3 × 3 (9/page) | 12 pages |

## Printing & Guillotine Cutting Tips
1. Print at **100% / Actual Size** on A4 paper or 250–300 gsm cardstock (disable "Fit to Page").
2. Both PDFs use **`0 mm` shared cut lines** and **outer margin crop marks**, so every sheet cuts cleanly with a paper guillotine in a single pass per column and row.
3. In the Compact edition, Pages 1–2 contain all 60 Number cards and Pages 3–4 contain all 44 Operator cards.

## Regenerating the PDFs
```bash
pip install -r requirements.txt
python3 -m simulation.generate_cards_pdf
```
