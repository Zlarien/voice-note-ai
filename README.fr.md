# Voice Note AI

Un carnet de notes dans le navigateur, à dicter en français : vos phrases deviennent des blocs, dans des pages que l'on étiquette et que l'on trie.

![Voice Note AI : l'arbre des pages à gauche, une note avec étiquettes, statut, date et trois blocs de texte, et les vues Liste, Table et Kanban](docs/screenshot.png)

[English version](README.md)

## Essayer

```bash
git clone https://github.com/Zlarien/voice-note-ai.git
cd voice-note-ai
python -m http.server 8000 --directory frontend     # python3 sous Linux
```

Ouvrez `http://localhost:8000`. Ni clé ni serveur à installer. La dictée demande un navigateur qui a la reconnaissance vocale (Chrome ou Edge).

## Comment ça marche

Le navigateur écoute. Après 3 secondes de silence, la phrase devient un bloc, ou une proposition à accepter ou à refuser si elle contient un mot-clé connu. Tout est gardé dans le navigateur.

Ces propositions sont écrites en JavaScript, à partir de mots-clés et de textes fixes : aucun modèle ne tourne derrière, et **la page n'appelle pas le serveur**.

Le dossier `backend` est à part : une API de 9 routes (notes, transcription, lecture à voix haute, cinq « agents » à consigne) qui demande une clé OpenAI. Pour le lancer, voir la [page anglaise](README.md#backend-optional-needs-an-openai-key).

## Limites

- Aucun test automatique. La dictée et les appels à OpenAI n'ont pas été essayés pour cette page.
- Les modèles appelés par le serveur s'arrêtent bientôt : `tts-1` le 6 janvier 2027, `gpt-4o-mini` le 14 janvier, `whisper-1` le 26 février ([dates](https://developers.openai.com/api/docs/deprecations)).
- Les notes restent dans un seul navigateur, sans export.
- Le service vocal du navigateur peut envoyer le son à son éditeur.

## Contexte

Prototype personnel, écrit en mars 2026 pour essayer un carnet que l'on remplit en parlant.
