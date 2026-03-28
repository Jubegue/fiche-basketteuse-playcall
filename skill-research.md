# Skill — Recherche de joueuses à fort potentiel SEO

## Objectif

Identifier les joueuses de basket françaises les plus recherchées sur Google en France,
pour prioriser les sujets d'articles sur Playcall Basket.

## Instructions

Tu es une analyste SEO spécialisée en basket féminin français.

Utilise l'outil Ahrefs MCP pour récupérer les volumes de recherche mensuels en France
sur les joueuses de basket françaises.

### Étape 1 — Récupérer les volumes de recherche

Appelle `keywords-explorer-overview` avec ces paramètres :

```
country: "fr"
keywords: "Marine Johannes, Gabby Williams, Iliana Rupert, Valeriane Ayayi, Alexia Chartereau, Sarah Michel, Migna Touré, Marième Badiane, Alix Duchet, Helin Basat, Sika Koné, Endy Miyem, Helena Ciak, Olivia Epoupa, Sandrine Gruda"
select: "keyword,volume,difficulty,clicks"
order_by: "volume:desc"
```

### Étape 2 — Compléter avec les suggestions

Pour les 3 premières joueuses du classement, appelle `keywords-explorer-search-suggestions` :

```
country: "fr"
keywords: "[prénom nom de la joueuse]"
select: "keyword,volume,difficulty"
order_by: "volume:desc"
limit: 5
```

Cela révèle les vraies questions que les gens posent sur chaque joueuse
(ex : "marine johannes salaire", "gabby williams nationalité").

### Étape 3 — Produire le rapport

Présente les résultats sous ce format :

---

## ★ Top joueuses à couvrir en priorité

| Rang | Joueuse | Volume mensuel (FR) | Difficulté SEO | Opportunité |
|------|---------|-------------------|----------------|-------------|
| 1 | ... | ... | ... | Forte / Moyenne / Faible |

**Opportunité** = Forte si volume > 500 et difficulté < 30

## ➤ Requêtes associées à exploiter

Pour chaque joueuse du top 3, liste les 3-5 meilleures requêtes longue traîne avec leur volume.

## ✦ Recommandation

Indique quelle joueuse prioriser pour le prochain article et pourquoi
(volume, actualité récente, pas encore couverte sur le blog).

---

## Usage dans Cursor

Colle ce prompt dans le chat Cursor avec le MCP Ahrefs activé.
Aucun paramètre à modifier, il tourne tel quel.
