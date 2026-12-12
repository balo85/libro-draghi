# Il Bestiario dei Draghi

Sito Jekyll per GitHub Pages: ogni drago è un file `.md` nella cartella `_draghi/`.

## Aggiungere un drago

1. Metti la foto in `assets/img/draghi/` (per esempio `luna.jpg`).
2. Crea `_draghi/luna.md` con questo contenuto:

```markdown
---
nome: Luna
sesso: Femmina
tipo: Drago della notte
colore: Viola con stelline argentate
tinta: "#4b2a6b"
paure: Il buio completo.
reazione_paura: Si illumina come una lucciola.
felicita: Guardare le stelle cadenti.
particolarita: Dorme a testa in giù come un pipistrello.
cibo: Mirtilli.
foto: /assets/img/draghi/luna.jpg
---

Facoltativo: un piccolo racconto sul drago.
```

- `tinta` è il colore dello stendardo e della scheda (facoltativo).
- Se `foto` manca o il file non esiste, compare un drago disegnato.
- Il nome del file diventa l'indirizzo della pagina: `_draghi/luna.md` → `/draghi/luna/`.
- Se un testo contiene i due punti `:`, mettilo tra virgolette.
