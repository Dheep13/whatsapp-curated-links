# WhatsApp Curated Links

Useful links saved to my WhatsApp "Message Yourself" chat, pulled out and grouped by category: X posts, LinkedIn posts, YouTube videos, GitHub repos, research papers, courses and more.

**Browse the collection: [WHATSAPP_LINKS.md](WHATSAPP_LINKS.md)**

## How it works

`extract_links.py` reads a WhatsApp chat export and:

- keeps messages after a cutoff date
- pulls out every URL with a short snippet of context
- drops duplicates and private or internal links
- sorts the rest into categories and writes `WHATSAPP_LINKS.md`

## Run it yourself

Export a WhatsApp chat (without media), unzip it so the text file sits at `extracted/_chat.txt`, then run:

```bash
python extract_links.py
```

Only the Python standard library is needed.
