# Playcall Basket — Générateur d'articles

Automatise la création d'articles sur les joueuses de basket françaises pour [playcall-basket.com](https://playcall-basket.com).

## Comment ça marche

2 skills à lancer dans l'ordre :

1. **`skill-research.md`** → trouve les joueuses françaises les plus recherchées sur Google (via Ahrefs MCP)
2. **`skill-write.md`** → rédige l'article complet en suivant la charte éditoriale Playcall

## Prérequis

- Cursor avec le MCP Ahrefs connecté
- Clé API Ahrefs configurée dans Cursor

## Usage

### Étape 1 — Trouver une joueuse à couvrir
Ouvre Cursor, colle le contenu de `skill-research.md` dans le chat.

### Étape 2 — Rédiger l'article
Colle le contenu de `skill-write.md` dans le chat en précisant la joueuse choisie.
Ex : `Rédige un article sur Marine Johannès`

## Fichiers

| Fichier | Rôle |
|---|---|
| `skill-research.md` | Prompt : recherche les joueuses à fort potentiel SEO |
| `skill-write.md` | Prompt : rédige l'article complet |
| `tone-of-voice.md` | Charte éditoriale Playcall Basket |
| `README.md` | Ce fichier |
