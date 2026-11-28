# Reprise de session : où on en est (28/11/2026)

Brief pour démarrer une nouvelle session Claude Code sans repartir de zéro. À lire avec `topo.md` (le contexte complet) et `decisions.md`.

## Le but

Accompagnement numérique bénévole de deux associations :

- **Quartier Libre 21** (Chenôve, Maison associative) : éveil citoyen, entraide, accompagnement d'une dizaine de jeunes de 16 à 30 ans, conférence prévue fin janvier 2027. **Objectif immédiat** : un site vitrine en ligne avec l'annonce de la conférence, que la com peut modifier sans développeur.
- **Aider à Agir** (Grésilles, Dijon) : site Wix existant, gérants sur le départ. **Objectif immédiat** : récupérer les accès (site, domaine, réseaux, abonnement). **Pas de refonte décidée**, donc pas de dépôt.

Trois principes (topo §0) : tout appartient à l'asso, rien à une personne · pas de site que personne d'autre ne peut maintenir · on ne construit que ce qui répond à un besoin réel.

## Les dépôts

| Dépôt | Rôle | Branche |
|---|---|---|
| [ataieb3342/quartierlibre21-site](https://github.com/ataieb3342/quartierlibre21-site) | Le site de QL21 (public) | `main` |
| [ataieb3342/accompagnement-assos](https://github.com/ataieb3342/accompagnement-assos) | Pilotage : topo, décisions, réunions, ce fichier | `main` |

Les deux sont **provisoirement** sur le compte perso. Le site doit passer dans une organisation GitHub de l'asso **avant la mise en ligne officielle** (procédure dans son README).

### Mise en route locale

```bash
git clone https://github.com/ataieb3342/quartierlibre21-site
git clone https://github.com/ataieb3342/accompagnement-assos
cd quartierlibre21-site && npm ci && npm run dev
```

- Site : http://localhost:3000
- Édition (Keystatic, écrit directement dans `content/`) : http://localhost:3000/keystatic
- Avant de commiter : `npm run lint && npm run build`

Node 22 (fixé dans `package.json`).

## État du site QL21

**En ligne en aperçu** : https://quartierlibre21-site.onrender.com
- Render, compte perso, offre gratuite, région Francfort, service `srv-dc5bo1mc6qcc738fv5rg`. Redéploie à chaque push sur `main`.
- S'endort après ~15 min sans visite (la première visite suivante prend ~1 min).
- Variable `NEXT_PUBLIC_APERCU=1` : bandeau « Version de travail » + `noindex`. **À retirer pour la vraie mise en ligne.**

**Fait :**
- 6 pages : accueil, nos actions, jeunes 16-30, événements (+ une page par événement), contact, mentions légales.
- Contenu éditable via Keystatic, stocké en YAML dans `content/`.
- Direction artistique « affichage de quartier » : Archivo auto-hébergée (condensée très grasse pour les titres, classe `.affiche`), aplats bleu nuit / jaune / rouge, macaron « 21 ». Tous les tokens sont dans `src/app/(site)/globals.css`.
- Accroche : `*mot*` = surligné en jaune.
- Le prochain événement remonte seul sur l'accueil ; les événements passés basculent seuls.
- Aucun cookie, traceur ni formulaire.
- README (dev + mise en ligne), `GUIDE-EDITION.md` (une page pour la com), `CLAUDE.md`.

**Textes provisoires**, marqués « à compléter » sur le site : adresse exacte, mail, réseaux, président·e, RNA, date/heure/thème de la conférence (provisoirement le 30/01/2027), lien vers le dossier de ressources jeunes.

## Pièges techniques déjà rencontrés

- **Next.js 16.4 avec `cacheComponents`** : toute lecture de contenu passe par des fonctions `"use cache"` dans `src/lib/content.ts`. Lire la doc embarquée dans `node_modules/next/dist/docs/` avant de toucher au rendu (cf. `AGENTS.md`).
- **CSS** : le pipeline Next/Tailwind **ignore un `@layer base` maison**. C'est pourquoi la couleur globale des liens ne s'applique qu'à `a:not([class])` : un lien avec des classes Tailwind gère sa couleur lui-même.
- **Keystatic en production** : `/keystatic` et `/api/keystatic/*` sont désactivés tant que `NEXT_PUBLIC_KEYSTATIC_GITHUB_REPO` n'est pas défini (`src/lib/edition.ts`). Sinon Keystatic écrirait sur le disque éphémère du serveur.
- **Polices** : Atkinson Hyperlegible a été écartée (zéro barré, sans variante). Une seule famille : Archivo.
- **Après un `next build`**, redémarrer `next start`, sinon le serveur sert des fichiers CSS périmés (page sans style).

## Prochaines étapes

1. **Réunion de dimanche 29/11, 17h30** : ordre du jour dans `reunions/2026-11-29.md`. Montrer l'aperçu, valider pages + DA, récupérer les infos manquantes, caler la conférence.
2. Après la réunion : compte rendu dans le fichier de réunion, décisions dans `decisions.md`, cases cochées dans `topo.md` §6.
3. Remplacer les textes provisoires (via `content/` ou Keystatic en local).
4. Créer l'organisation GitHub de QL21 et y **transférer le site** ; mettre à jour les liens (README des deux dépôts, `CLAUDE.md`, ce fichier).
5. Activer l'édition en ligne (mode GitHub de Keystatic, README § « Activer l'édition en ligne »), avec la GitHub App **dans l'organisation de l'asso**.
6. Mise en ligne officielle : hébergement et domaine au nom de l'asso, retrait de `NEXT_PUBLIC_APERCU`, mise à jour de l'hébergeur dans *Infos de l'asso*.
7. Aider à Agir : passation des accès (topo §1.2). Pas de code tant que la refonte n'est pas décidée.

## Règles

- Aucun mot de passe, identifiant ou clé dans les dépôts : seulement *où* sont les accès et *qui* est admin.
- Rédaction en français, simple, pour des bénévoles non techniques. Écriture inclusive au point médian.
- Tout texte visible sur le site passe par Keystatic (`keystatic.config.ts`), jamais en dur dans le JSX.
- Signaler toute config qui dépend du compte perso (Render, Netlify, GitHub App).
