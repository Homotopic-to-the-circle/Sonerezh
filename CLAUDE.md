# Consignes pour Claude — Sonerezh (table de son du MJ)

App servie sur https://homotopic-to-the-circle.github.io/Sonerezh/ (GitHub Pages, branche `main`), utilisée en plein écran tactile dans Chromium avec l'extension Portail (source : `dalmor-ui/portail/`). Pousser directement sur `main` est autorisé par le propriétaire.

Sonerezh est **nuit par défaut** (`<html data-theme-defaut="nuit">`), passable en jour depuis le d20 du Portail (sans effet sur les autres apps). Les anciennes variables `--gold*` / `--red*` ont été renommées vers les noms communs (`--accent`, `--accent-hi`, `--line`, `--accent-soft`, `--danger`, `--danger-soft`) : ne pas les réintroduire.

## Thème et couleurs (Dal-Mor UI) — obligatoire

Les couleurs, les polices et le thème jour / nuit viennent du dépôt commun **[dalmor-ui](https://github.com/Homotopic-to-the-circle/dalmor-ui)** (lire son README). Il est chargé dans `<head>` :
`<script src="/dalmor-ui/theme.js"></script>` puis `<link rel="stylesheet" href="/dalmor-ui/theme.css">` — ne pas les retirer, ne pas les déplacer après les styles de l'app.

- **Aucune couleur en dur** (ni dans le CSS, ni dans le HTML généré par le JS) : toujours `var(--bg)`, `var(--card)`, `var(--fg)`, `var(--muted)`, `var(--accent)`, `var(--line)`… Transparence : `color-mix(in srgb, var(--accent) 20%, transparent)`. Ombre : `rgba(var(--ombre), .3)`.
- **Aucune taille de texte en dur** : seulement les 7 crans de dalmor-ui, avec leur valeur de secours — `var(--t-xs,.8rem)` étiquettes · `var(--t-sm,.92rem)` aide/détails · `var(--t-md,1.0625rem)` texte · `var(--t-lg,1.2rem)` noms · `var(--t-xl,1.35rem)` titres de section · `var(--t-2xl,1.6rem)` titres d'écran · `var(--t-3xl,2.2rem)` gros chiffres. Rien sous `--t-xs` (12,8 px). Seules exceptions : `em` et `inherit`.
- Les couleurs se changent **dans dalmor-ui**, jamais ici. Le bloc `:root{…}` en haut du CSS n'est qu'un **secours** si dalmor-ui ne charge pas : ne pas y toucher.
- Il faut une variable qui n'existe pas ? L'ajouter dans `dalmor-ui/theme.css` (dans les deux thèmes) et l'utiliser ici avec une valeur de secours : `var(--nouvelle, #valeur)`.
- **Le thème (jour / nuit) se change uniquement depuis le d20 du Portail**, pour cette app seulement (clé `dalmor-theme:<app>`). Ne pas ajouter de bouton ni de réglage de thème dans l'app.
- Toujours vérifier un changement d'interface **dans les deux thèmes** (jour et nuit). Pour tester : `Dalmor.theme.set('nuit')` dans la console.
- Exceptions assumées : visionneuse d'images plein écran (toujours sombre), pages imprimables, canvas.
