# Agent_IA_N8n

This repository is the same project as **[Gerador_De_Receitas_IA_N8n](https://github.com/GabrielMr10/Gerador_De_Receitas_IA_N8n)**: an AI recipe generator in which you type the ingredients you have and an **n8n** workflow sends a recipe back to the chat.

The source code (`src/`) is identical in both repositories. Only the deployment settings differ: here, [`vite.config.ts`](vite.config.ts) sets `base: "/Agent_IA_N8n/"` for hosting under this repository's path, and [`package.json`](package.json) sets the matching `homepage`.

The interface was generated with **[Lovable](https://lovable.dev)** (React + shadcn/ui). The connection to n8n is in [`src/components/ChatInterface.tsx`](src/components/ChatInterface.tsx).

See **[Gerador_De_Receitas_IA_N8n](https://github.com/GabrielMr10/Gerador_De_Receitas_IA_N8n#readme)** for how the n8n connection works and how to run it.
