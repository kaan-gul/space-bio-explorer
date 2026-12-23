# NASA Space Biology Knowledge Engine

A searchable web interface for NASA space biology research, paired with a Llama 3 8B LoRA adapter fine-tuned on space biology abstracts. Built by team **310.inc** for the NASA Space Apps Challenge [TODO: confirm year and challenge title, e.g. "Build a Space Biology Knowledge Engine" (2025)].

**Live demo:** https://310-space-apps.vercel.app/
**Model (Hugging Face):** https://huggingface.co/kaangul/space-apps-challenge-1000

![Screenshot](public/space-header.jpg) <!-- [TODO: replace with a real screenshot of the search page] -->

## Why

NASA's space biology research (plants, bone and muscle loss, radiation, immunology, microbiology and more) is spread across many papers and is hard to browse by topic. This project puts them behind one search box with topic, author and year filters, and explores whether a small fine-tuned language model can help researchers summarise and navigate the literature.

## Features

- Full-text search over article titles and abstracts
- Filters for category, author and publication year (range slider), with active-filter badges and "clear all"
- Article cards with abstract, graphical abstract, link to the source and similar articles
- Articles served from Firebase Realtime Database through a Next.js API route (`/api/articles`)
- Responsive, space-themed UI built with Tailwind CSS and shadcn/ui
- Fine-tuning corpus (`llama_fine_tuning_data.txt`, ~1.4 MB of research abstracts) prepared for a LoRA adapter on Meta-Llama-3-8B, trained with Unsloth

## My role

[TODO: describe what you personally built (UI, data pipeline, fine-tuning, deployment) and who else was on the team]

## Tech stack

| Area | Tools |
|---|---|
| Web app | Next.js 15 (App Router), React 19, TypeScript |
| UI | Tailwind CSS, shadcn/ui, Lucide icons, Framer Motion |
| Data | Firebase Realtime Database |
| Server | Custom Node server (`server.ts`) with Socket.IO |
| Model | Meta-Llama-3-8B + LoRA adapter, trained with Unsloth |
| Hosting | Vercel, Hugging Face Hub |

## Repository layout

```
.
├── server.ts                  # Custom Next.js + Socket.IO server (port 3000)
├── scripts/seed-firebase.js   # Seeds Firebase with sample articles
├── sample-data.csv            # Example article rows
├── llama_fine_tuning_data.txt # Corpus used for the LoRA fine-tune
├── examples/websocket/        # Socket.IO example page
├── public/                    # Header, category and article images
├── test-search.js             # Smoke test for /api/articles search
└── test-filters.js            # Smoke test for /api/articles filters
```

> [TODO] The `src/` folder (pages, API route, components, Firebase client) is not in this repository yet. Upload it so the project can be built from source.

## Getting started

Requirements: Node.js 20+ and a Firebase project with Realtime Database enabled.

```bash
git clone https://github.com/kaan-gul/space-bio-explorer.git
cd space-bio-explorer
npm install
npm run dev          # starts server.ts on http://localhost:3000
```

Firebase settings: [TODO: document the environment variables the app reads, and move the config out of `scripts/seed-firebase.js`]

Seed the database with sample articles:

```bash
node scripts/seed-firebase.js
```

With the dev server running, check the API:

```bash
node test-search.js
node test-filters.js
```

## API

`GET /api/articles`

| Query parameter | Meaning |
|---|---|
| `search` | Text to match in title and abstract (case-insensitive) |
| `category` | Research category |
| `author` | Author name |
| `yearMin`, `yearMax` | Publication year range |

Response:

```json
{ "articles": [ ... ], "total": 10, "message": "Articles fetched successfully" }
```

## Data format

Each article in Firebase (`/articles/<id>`) or in `sample-data.csv` has these fields:

| Field | Required | Description |
|---|---|---|
| `title` | yes | Article title |
| `abstract` | yes | Abstract text |
| `link` | yes | URL of the full article |
| `graphical_abstract_url` | no | Image URL |
| `similar_articles` | no | Comma-separated URLs |
| `year` | no | Publication year |
| `category` | no | Research topic |
| `author` | no | Author name |

## Using the model

The adapter is published at [kaangul/space-apps-challenge-1000](https://huggingface.co/kaangul/space-apps-challenge-1000) and needs the Meta-Llama-3-8B base model.

[TODO: add a short loading/inference example, the training settings (epochs, LoRA rank, prompt format) and what the model is used for in the app]

## Roadmap

- Add the missing `src/` code
- Connect the fine-tuned model to the search UI (summaries or Q&A over results)
- Pagination for large result sets
- Load the full NASA dataset instead of sample rows [TODO: name the source dataset]

## License

[TODO: choose a license, e.g. MIT]
