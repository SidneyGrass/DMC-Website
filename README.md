# DMC Website

Next.js (App Router) · React · TypeScript · Tailwind CSS v4 · gehostet auf Vercel.

## Loslegen

```bash
nvm use        # Node 22 (siehe .nvmrc)
npm install
cp .env.example .env.local
npm run dev    # http://localhost:3000
```

## Skripte

| Befehl              | Zweck                                |
| ------------------- | ------------------------------------ |
| `npm run dev`       | Entwicklungsserver                   |
| `npm run build`     | Production-Build                     |
| `npm run lint`      | ESLint                               |
| `npm run typecheck` | TypeScript-Prüfung                   |
| `npm run format`    | Prettier (inkl. Tailwind-Sortierung) |

## Struktur

```
src/
  app/          Routen, Layouts, globale Styles
  components/   Wiederverwendbare UI-Komponenten
  lib/          Hilfsfunktionen & Konfiguration (site.ts)
public/         Statische Dateien (Bilder, Icons)
```

## Deployment

Das Repo ist mit dem Vercel-Projekt **dmc-website** verbunden:

- Push auf `main` → Production-Deployment
- Push auf andere Branches / Pull Requests → Preview-Deployment

Umgebungsvariablen werden im Vercel-Dashboard unter _Settings → Environment Variables_ gepflegt.
