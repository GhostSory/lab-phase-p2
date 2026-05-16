# NovaOS — Page Produit (`landing.html`)

> Page de présentation et d'inscription anticipée pour **NovaOS 2.0**, la plateforme tout-en-un de NovaCore.

---

## Objectif de la page

`landing.html` est la page marketing dédiée au produit **NovaOS**. Elle a pour but de :
- Présenter les fonctionnalités et avantages de NovaOS
- Collecter des inscriptions en **accès anticipé** (lead generation)
- Rediriger les prospects vers la page de contact pour toute question

---

## Structure de la page

```
landing.html
├── Navigation (commune à tout le site)
├── Hero marketing
├── Formulaire d'inscription (accès anticipé)
├── Aperçu produit (screenshot)
├── Grille des avantages (6 cartes)
├── Bannière CTA → contact.html
└── Footer
```

---

## Sections détaillées

### Hero marketing
Section d'accroche centrée avec :
- Badge animé **"Nouveau produit · NovaOS 2.0"**
- Titre principal : *"Pilotez tout votre digital avec NovaOS"*
- Sous-titre descriptif de la plateforme
- Preuve sociale : **+1 200 entreprises** dans 40 pays, avec avatars illustratifs

### Formulaire d'inscription — Accès anticipé
Formulaire de génération de leads (`id="landingForm"`) avec les champs suivants :

| Champ | Type | Obligatoire |
|---|---|---|
| Prénom | Texte | Oui |
| Nom | Texte | Oui |
| Email professionnel | Email | Oui |
| Entreprise | Texte | Non |
| Taille de l'équipe | Select | Non |
| Ce qui vous intéresse | Select | Non |

**Options — Taille de l'équipe :**
- 1 – 10 personnes
- 11 – 50 personnes
- 51 – 200 personnes
- 200+ personnes

**Options — Centres d'intérêt :**
- Déploiement CI/CD automatisé
- Analytics & Monitoring temps réel
- Gestion de projets & équipes
- Intégrations et connecteurs
- Sécurité & conformité

À la soumission, un message de confirmation s'affiche pendant 8 secondes, avec un lien vers `contact.html`.

### Aperçu produit
Capture d'écran du dashboard NovaOS accompagnée d'un badge **"NovaOS · Live Preview"**.

### Grille des avantages
6 cartes présentant les points forts de la plateforme :

| Icône | Avantage | Description |
|---|---|---|
| 🚀 | Déploiement en 1 clic | Pipeline CI/CD intégré |
| 📊 | Analytics temps réel | Dashboards live et alertes intelligentes |
| 🔒 | Sécurité enterprise | Chiffrement, SSO, RGPD |
| 🤝 | Collaboration fluide | Gestion des rôles et notifications |
| ⚡ | Performance extrême | < 50 ms — 12 régions mondiales |
| 🔌 | 300+ intégrations | Slack, Jira, GitHub, Salesforce… |

### Bannière CTA
Appel à l'action final redirigeant vers `contact.html` avec le message :
> *"Notre équipe répond en moins de 2 heures ouvrées."*

---

## Fichiers associés

| Fichier | Rôle |
|---|---|
| `landing.html` | Structure HTML de la page produit |
| `styles.css` | Design system NovaCore partagé |
| `main.js` | Logique JavaScript (menu, formulaire) |

---

## Comportement JavaScript

La soumission du formulaire est gérée par la fonction `submitLandingForm(e)` dans `main.js` :

```javascript
function submitLandingForm(e) {
  e.preventDefault();
  // Affiche le message de succès
  document.getElementById('landingSuccess').style.display = 'block';
  // Réinitialise le formulaire
  e.target.reset();
  // Masque le message après 8 secondes
  setTimeout(() => { msg.style.display = 'none'; }, 8000);
}
```

> Note : Le formulaire ne réalise actuellement aucun appel réseau. La soumission est gérée côté client uniquement. Pour une collecte de leads réelle, il faudra connecter un backend ou un service tiers (ex. Mailchimp, HubSpot, Formspree).

---

## Navigation

La page est accessible depuis la barre de navigation principale via le lien **"Notre Produit"** (`class="active"`).

| Lien | Destination |
|---|---|
| NovaCore (logo) | `index.html` |
| Présentation | `index.html` |
| Notre Produit | `landing.html` ← page actuelle |
| Nous Contacter | `contact.html` |

---

## Design

La page utilise le même design system que `index.html` et `contact.html` (voir `styles.css`).

Classes spécifiques à `landing.html` :

| Classe CSS | Usage |
|---|---|
| `.landing-hero` | Section hero centrée de la page produit |
| `.landing-title` | Titre principal du hero |
| `.landing-subtitle` | Sous-titre descriptif |
| `.landing-glow` | Effet de lumière d'arrière-plan |
| `.social-proof` | Bloc preuve sociale (avatars + texte) |
| `.mini-av` | Avatar miniature coloré |
| `.sp-text` | Texte de preuve sociale |
| `.form-wrap` | Conteneur du formulaire d'inscription |
| `.form-title` | Titre du formulaire |
| `.form-subtitle` | Description du formulaire |
| `.form-row` | Ligne de champ de formulaire |
| `.form-row-two` | Deux champs côte à côte |
| `.form-submit` | Bouton de soumission |
| `.success-msg` | Message de confirmation (caché par défaut) |
| `.form-note` | Note de confidentialité sous le formulaire |
| `.screenshot-wrap` | Conteneur de l'aperçu produit |
| `.screenshot-badge` | Badge "Live Preview" sur la capture |
| `.benefits-grid` | Grille des 6 avantages produit |
| `.benefit-card` | Carte individuelle d'avantage |
| `.benefit-icon` | Icône colorée de la carte |
| `.benefit-title` | Titre de la carte |
| `.benefit-desc` | Description de la carte |
| `.cta-banner` | Bannière d'appel à l'action finale |
| `.cta-title` | Titre de la bannière CTA |

---

## Lancer le projet en local

```bash
# Ouvrir directement dans un navigateur
open landing.html

# Ou via un serveur local
npx serve .
# → http://localhost:3000/landing.html

python3 -m http.server 8000
# → http://localhost:8000/landing.html
```

---

*NovaCore © 2025 — Abidjan, Côte d'Ivoire*
