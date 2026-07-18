# Projet 5.2 — Application mobile-first avec Grid (Mboka Shop)

> Semaine 5 · Niveau **Intermédiaire** · Durée estimée : 5-6 heures
> **HTML + CSS uniquement — zéro JavaScript.**

## Description
Mini application e-commerce **conçue d'abord pour 375px**, puis enrichie pour la tablette et le
desktop. Le CSS n'utilise que des `@media (min-width: …)` : on ajoute des fonctionnalités quand
l'écran grandit, on n'en retire jamais.

## Contenu
- `index.html` — header, filtres, catalogue, panier
- `style.css` — base mobile + 3 breakpoints en `min-width`
- `images/` — 6 produits en SVG

## L'approche mobile-first, breakpoint par breakpoint
| | Mobile (base, 375px) | Tablette (≥ 768px) | Desktop (≥ 1024px) |
| --- | --- | --- | --- |
| **Header** | logo + panier | + barre de recherche | complet |
| **Produits** | 1 colonne | 2 colonnes | 3 colonnes (4 dès 1440px) |
| **Filtres** | repliés derrière un bouton | sidebar gauche sticky | sidebar |
| **Panier** | drawer qui glisse | drawer | colonne toujours visible |

```css
/* Base = mobile, aucun media query */
.products { grid-template-columns: 1fr; }

/* On ajoute au fur et à mesure */
@media (min-width: 768px)  { .products { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 1024px) { .products { grid-template-columns: repeat(3, 1fr); } }
```

## Les filtres sans JavaScript
Les filtres **sont** des boutons radio (cachés), et `:has()` laisse la boutique réagir à celui
qui est coché :

```css
.shop:has(#cat-artisanat:checked) .product:not([data-category='artisanat']),
.shop:has(#prix-bas:checked) .product:not([data-prix='bas']) {
  display: none;
}
```
Chaque produit porte `data-category` et `data-prix` : le CSS n'a plus qu'à masquer ceux qui ne
correspondent pas. Les puces rondes des filtres sont dessinées en CSS (`label::before`), puisque
le vrai radio est invisible.

> Le filtre prix est passé d'un curseur à **quatre tranches** : un `<input type="range">` renvoie
> une valeur continue que le CSS ne sait pas comparer à un prix. Des tranches, si.

## Le panier (drawer) sans JavaScript
Une case à cocher, et le drawer glisse :
```css
.cart { transform: translateX(100%); transition: transform 0.3s ease; }
body:has(#cart-switch:checked) .cart { transform: translateX(0); }
```
Le bouton 🛒, la croix et le fond sombre sont trois `<label for="cart-switch">` : n'importe lequel
ouvre ou referme le panier.

## Critères couverts
- ✅ Mobile-first : **uniquement** des `min-width`, jamais de `max-width`
- ✅ 3 breakpoints (768 / 1024 / 1440px)
- ✅ Images responsive (`max-width: 100%`, `aspect-ratio`, `loading="lazy"`)
- ✅ Touch-friendly : variable `--touch: 44px` sur tous les boutons et labels
- ✅ Aucun scroll horizontal (`overflow-x: hidden` en garde-fou)

## Bonus réalisés
- ✅ Interaction différente par device : les effets `:hover` (élévation des cartes) ne sont
  activés qu'à partir de 1024px — au doigt, un survol n'existe pas
- ✅ Performance : SVG légers, `loading="lazy"`, **aucun JavaScript à télécharger ni exécuter**

## À savoir
Le contenu du panier est **statique** (deux articles d'exemple, total calculé à la main). Ajouter
et retirer des articles pour de vrai suppose de garder un état et de faire des additions : c'est
le travail du JavaScript. Le bouton « Ajouter » ouvre donc le panier, sans modifier son contenu.

## Comment lancer
Ouvrir `index.html`, puis tester dans les DevTools à 375px, 768px et 1440px.

## Ressources
- [Mobile-first methodology](https://developer.mozilla.org/fr/docs/Learn/CSS/CSS_layout/Responsive_Design)
- [Touch targets — WCAG 2.5.5](https://www.w3.org/WAI/WCAG21/Understanding/target-size.html)
- [MDN — :has()](https://developer.mozilla.org/fr/docs/Web/CSS/:has)
