# Topo — Accompagnement numérique : Aider à Agir & Quartier Libre 21

> Document de travail issu de la réunion avec Hicham et Ayoub (fin novembre 2026).
> Objectif : servir de brief pour reprendre le chantier proprement (notamment dans Claude Code).
> Rythme des réunions : **tous les dimanches à 17h30**.

---

## 0. Résumé en 30 secondes

| | Aider à Agir | Quartier Libre 21 |
|---|---|---|
| Lieu | Grésilles (Dijon) | Chenôve — locaux dans la Maison associative |
| Site actuel | Oui, sur **Wix** | Aucun |
| Com | Une responsable com existe, à mieux structurer | Réseaux sociaux : **Ayoub** |
| Urgence | **Récupérer les accès avant le départ des gérants** | Préparer la **conférence de fin janvier** |
| Besoin web | Reprise + restructuration (refonte éventuelle) | Page vitrine simple + ressources pour les jeunes |

Trois principes à tenir sur les deux assos :
1. **Tout appartient à l'asso, rien à une personne.** Comptes, domaine, hébergement : au nom d'une adresse mail de l'asso.
2. **Pas de site que personne d'autre ne peut maintenir.** Si un bénévole s'en va, l'asso doit pouvoir continuer sans lui.
3. **On ne construit que ce qui répond à un besoin réel.** Pas de techno pour la techno.

---

## 1. Aider à Agir (Grésilles)

### 1.1 Situation
- Le site existe déjà, sur Wix.
- Les gérants actuels **arrêtent** : on risque de perdre les accès (site, domaine, réseaux).
- Il y a une responsable com, mais l'organisation de la communication est à structurer.
- On ne sait pas encore qui détient les identifiants des réseaux sociaux.
- Idée de départ : récupérer les données et **refaire le site de zéro**.

### 1.2 Urgent — à faire AVANT le départ des gérants

**a) Créer l'identité numérique de l'asso**
- [ ] Créer une adresse mail générique (ex. `contact@…` ou une adresse Gmail dédiée) dont le mot de passe est connu d'au moins 2 membres du bureau.
- [ ] Mettre en place un gestionnaire de mots de passe partagé (ex. Bitwarden), avec au moins 2 personnes qui y ont accès.

**b) Récupérer le site Wix**
- [ ] Demander aux gérants de **transférer la propriété du site** vers le compte Wix de l'asso. Ça se fait depuis le tableau de bord Wix (paramètres du site → transfert). C'est plus propre que de récupérer un mot de passe perso.
- [ ] Vérifier **l'abonnement Wix** : qui paie, avec quelle carte, quand il se renouvelle. Si la carte d'un gérant qui part est enregistrée, le site peut tomber à la prochaine échéance.
- [ ] Inviter la responsable com comme collaboratrice du site.

**c) Récupérer le nom de domaine**
- [ ] Savoir **où** le domaine a été acheté (chez Wix ou chez un registrar externe type OVH, Gandi…) et **sur quel compte**.
- [ ] Le faire passer sur un compte au nom de l'asso.
- [ ] À savoir : un domaine acheté ou transféré récemment est généralement bloqué environ 60 jours avant de pouvoir changer de registrar.

**d) Récupérer les réseaux sociaux**
- [ ] Lister tous les comptes (Facebook, Instagram, TikTok, LinkedIn…).
- [ ] Pour chaque compte, changer le mail de récupération pour celui de l'asso, et ajouter au moins 2 admins (sur les pages Meta, en tant qu'admins de la page plutôt qu'avec des identifiants partagés).
- [ ] Mettre tous les accès dans le gestionnaire de mots de passe.

**e) Sauvegarder le contenu**
- [ ] Exporter ce que Wix permet d'exporter : contacts, réponses aux formulaires (CSV).
- [ ] Copier à la main les textes, images, logos et documents (Wix n'exporte pas un site complet).
- [ ] Faire des captures de toutes les pages, pour garder une trace de la structure actuelle.

### 1.3 Refaire le site de zéro : oui ou non ?

**Ma position : pas tout de suite.** Le problème décrit, c'est « mieux structurer », et ça relève du contenu et de l'organisation avant la technique.

| Option | Pour | Contre |
|---|---|---|
| **A. Garder Wix et le restructurer** | La responsable com reste autonome, rien à migrer, opérationnel tout de suite | Abonnement payant, design limité, dépendance à Wix |
| **B. Refaire en Next.js** (ma stack) | Gratuit à héberger, sur mesure, performant | Si je pars, personne ne peut le maintenir ; la com ne peut plus modifier seule sans CMS |
| **C. Refaire en Next.js + CMS éditable** | Sur mesure ET autonomie de la com | Plus de travail initial ; il faut former la com |

**Ordre conseillé :**
1. Récupérer les accès (section 1.2) : non négociable.
2. Restructurer le contenu sur Wix avec la responsable com : arborescence, messages clés, actions mises en avant.
3. Ne refaire le site (option C) que si une limite concrète apparaît : coût de l'abonnement, fonctionnalité impossible, etc.

**Question à trancher avec l'asso :** combien coûte l'abonnement Wix aujourd'hui, et qui le paie ? Si c'est le seul vrai motif de refonte, c'est un argument valable pour l'option C.

---

## 2. Quartier Libre 21 (Chenôve)

### 2.1 Identité et missions
- Locaux dans la **Maison associative de Chenôve**.
- Missions :
  - **Éveil citoyen** et **encourager l'entraide**.
  - **Accompagner les jeunes de 16 à 30 ans** (une dizaine aujourd'hui) : orientation, préparation aux entretiens, CV.
  - **Éclairer** les gens : conférence prévue **fin janvier**.
  - **Dénoncer** : logement, chômage, racisme.
- Réseaux sociaux : **Ayoub**.
- Identifiants des réseaux : à clarifier (même procédure qu'en 1.2-d).

### 2.2 Le site : ce qu'il faut vraiment
Idée de départ : une **mini-formation en ligne** avec des entretiens.

**Ma position : c'est disproportionné pour 10 jeunes.** Produire une formation en ligne prend beaucoup de temps, et peu de gens la suivront jusqu'au bout. Ce qui répond au besoin :

- **Ateliers en présentiel** à la Maison associative (CV, simulation d'entretien, orientation).
- **Un dossier partagé de ressources** (Google Drive ou équivalent) : modèles de CV, fiches « préparer un entretien », liens utiles (France Travail, Mission Locale, etc.).
- **Une page web simple** :
  - Qui on est, nos missions.
  - Contact + lien vers les réseaux.
  - Prochains événements (la conférence de janvier en premier).
  - Section « Jeunes 16-30 » : comment être accompagné, lien vers les ressources.

Si plus tard le nombre de jeunes augmente fortement, on pourra repenser un format en ligne.

### 2.3 Conférence de fin janvier
À fixer **d'ici mi-décembre**, sinon la com n'aura pas le temps de tourner :
- [ ] Date exacte
- [ ] Lieu (salle de la Maison associative ? capacité ?)
- [ ] Thème précis (logement ? chômage ? racisme ? un seul thème vaut mieux que trois)
- [ ] Intervenant·e(s)
- [ ] Format (conférence + débat ? témoignages ?)
- [ ] Plan de com : visuel, publications réseaux à J-21 / J-7 / J-1, affichage dans le quartier
- [ ] Captation vidéo ? (cf. matériel, section 4)

### 2.4 Contenus « dénoncer »
- Format envisagé : **micro-trottoirs** et vidéos courtes sur le logement, le chômage, le racisme.
- À définir : qui tourne, qui monte, quelle fréquence de publication, quelle charte (consentement des personnes filmées, droit à l'image, surtout pour les mineurs de 16-17 ans → autorisation parentale).

---

## 3. Hébergement web : le point complet

### 3.1 Vercel (gratuit) : oui, mais
- Le plan **Hobby** de Vercel est gratuit, mais **réservé à un usage personnel et non commercial**.
- Un projet bénévole pour une asso à but non lucratif peut en principe y rester.
- **Piège :** Vercel range les **dons** parmi les usages commerciaux (comme les paiements, la pub ou les liens d'affiliation). Un bouton « Faire un don » ou une adhésion payante en ligne sort donc en théorie du cadre gratuit.
- **Deuxième piège :** un compte Hobby est un compte **personnel**. Le site serait sur MON compte, c'est-à-dire exactement le problème qu'a Aider à Agir aujourd'hui.

### 3.2 Alternatives gratuites
- **Cloudflare Pages** : gratuit, pas de restriction commerciale. Next.js déployable (via l'adaptateur OpenNext pour les fonctionnalités serveur).
- **Netlify** (offre gratuite) : supporte Next.js nativement.
- Dans les deux cas : **créer le compte avec l'adresse mail de l'asso**.

### 3.3 Coûts réels
- Hébergement : 0 €.
- Nom de domaine : environ une dizaine d'euros par an (`.fr` ou `.org`).
- Si Aider à Agir reste sur Wix : l'abonnement Wix actuel (à vérifier).

### 3.4 Dons et adhésions
Si les assos veulent collecter en ligne : passer par **HelloAsso** (plateforme dédiée aux associations, sans frais pour l'asso, financée par des pourboires facultatifs des donateurs). Le site met juste un lien ou un widget vers HelloAsso, ce qui évite de gérer les paiements soi-même.

---

## 4. Matériel vidéo et micro-trottoir

**Principe : un smartphone récent suffit. C'est le son qui fait la qualité perçue.**

| Besoin | Recommandation | Priorité |
|---|---|---|
| Son pour micro-trottoir | Kit micro-cravate sans fil pour smartphone (type DJI Mic ou Rode Wireless) | **1** |
| Stabilité | Trépied pour smartphone (+ éventuellement une perche) | 2 |
| Lumière (intérieur, conférence) | Petite lampe LED sur batterie | 3 |
| Caméra | Pas nécessaire | — |
| Montage | CapCut (gratuit) ou équivalent | — |

**Avant d'acheter :**
- [ ] Demander si la Maison associative ou la mairie de Chenôve **prête du matériel**.
- [ ] Voir si un membre a déjà un smartphone récent qui filme bien.

---

## 5. Financements possibles

À creuser avant tout achat :
- **Politique de la ville** : les Grésilles (Dijon) et Le Mail (Chenôve) sont des quartiers prioritaires (à confirmer sur la carte officielle des QPV). Les actions qui y sont menées peuvent être financées via le contrat de ville (appels à projets, généralement annuels).
- **FDVA** (Fonds pour le développement de la vie associative) : subventions de fonctionnement et projets innovants pour les petites assos, appel à projets annuel.
- **Mairies** (Dijon, Chenôve) et **Dijon Métropole** : subventions aux associations, prêt de salles et de matériel.
- **Maison associative de Chenôve** : souvent un relais pour l'accompagnement (montage de dossiers, matériel).

### Point de vigilance : neutralité
- Dénoncer le mal-logement, le chômage ou le racisme est **légitime** pour une asso.
- Mais il faut garder une séparation nette entre la communication de l'asso et tout engagement partisan de ses membres ou bénévoles. Un lien partisan visible peut compliquer l'accès aux subventions publiques et entamer la confiance des habitants.

---

## 6. Plan d'action

### Cette semaine (priorité absolue)
- [ ] **Aider à Agir** : contacter les gérants sortants pour planifier la passation (site Wix, domaine, réseaux, abonnement).
- [ ] **Les deux assos** : créer une adresse mail générique + un gestionnaire de mots de passe partagé.
- [ ] **Quartier Libre 21** : faire l'inventaire des comptes réseaux sociaux existants avec Ayoub.

### D'ici mi-décembre
- [ ] **Aider à Agir** : passation terminée, sauvegarde du contenu faite.
- [ ] **Quartier Libre 21** : conférence calée (date, lieu, thème, intervenant).
- [ ] **Quartier Libre 21** : arborescence de la page vitrine validée.
- [ ] Se renseigner sur le prêt de matériel et les appels à projets.

### Janvier
- [ ] **Quartier Libre 21** : page vitrine en ligne avec l'annonce de la conférence.
- [ ] **Quartier Libre 21** : premiers ateliers CV/entretien à la Maison associative.
- [ ] **Aider à Agir** : point avec la responsable com sur la restructuration ; décision refonte oui/non.
- [ ] Fin janvier : conférence.

---

## 7. Questions ouvertes (à poser dimanche)

1. **Qui fait quoi ?** Est-ce que je prends les deux sites ? Quel est le rôle de Hicham dans chaque asso ?
2. Les réunions du **dimanche 17h30** concernent-elles les deux assos ou une seule ?
3. **Aider à Agir** : quand partent exactement les gérants ? Sont-ils coopératifs pour la passation ?
4. **Aider à Agir** : combien coûte l'abonnement Wix, qui le paie ?
5. **Aider à Agir** : la responsable com veut-elle garder la main sur le site elle-même ?
6. Les assos veulent-elles **collecter des dons ou des adhésions en ligne** ? (Ça décide de l'hébergement.)
7. **Quartier Libre 21** : y a-t-il déjà un logo, une charte graphique, un nom de domaine ?
8. Budget disponible pour le matériel ?

---

## 8. Brief technique (pour Claude Code)

> À utiliser **uniquement une fois les décisions de la section 7 prises.**

### 8.1 Contraintes communes
- **Éditable par des non-développeurs.** Les textes, événements et images doivent pouvoir être modifiés sans toucher au code.
- **Maintenable par quelqu'un d'autre que moi** : stack standard, README clair, pas de solution exotique.
- **Hébergement gratuit, sur un compte au nom de l'asso.**
- **Mobile d'abord** : la majorité des visiteurs viendront des réseaux sociaux, donc sur téléphone.
- **Accessibilité** : contraste, tailles de texte, navigation au clavier, textes alternatifs.
- **RGPD** : pas de tracking tiers inutile ; si formulaire de contact, mention de l'usage des données.

### 8.2 Stack proposée
- **Next.js** (App Router), en génération statique autant que possible.
- **CMS basé sur Git** pour l'édition sans dev : **Keystatic** (s'intègre bien à Next.js, gratuit, contenu stocké dans le repo). Alternatives : Decap CMS, TinaCMS.
- **Hébergement** : Cloudflare Pages ou Netlify (cf. section 3), compte au nom de l'asso. Vercel Hobby seulement si aucun don/adhésion en ligne et si on accepte que le compte soit perso.
- **Dons/adhésions** : lien ou widget HelloAsso, pas de paiement intégré.
- **Repo GitHub** : dans une organisation GitHub au nom de l'asso, pas sur mon compte perso.

### 8.3 Quartier Libre 21 : page vitrine (à faire en premier)
Pages / sections :
- **Accueil** : accroche, missions (éveil citoyen, entraide, accompagnement jeunes), prochain événement mis en avant.
- **Nos actions** : accompagnement 16-30 ans, conférences, prises de parole.
- **Jeunes 16-30 ans** : comment être accompagné, lien vers le dossier de ressources, contact.
- **Événements** : liste éditable depuis le CMS (titre, date, lieu, description, visuel).
- **Contact** : adresse (Maison associative de Chenôve), mail, liens réseaux.
- Mentions légales.

### 8.4 Aider à Agir : refonte (seulement si décidée)
- Point de départ : les captures et le contenu sauvegardés (section 1.2-e).
- Reprendre l'arborescence restructurée avec la responsable com.
- Mêmes briques que Quartier Libre 21 (CMS, événements, contact) → envisager un **template commun** réutilisable pour les deux assos.
- Plan de redirections des anciennes URL Wix vers les nouvelles, pour ne pas perdre le référencement.
- Bascule du nom de domaine en dernier, une fois le nouveau site validé.

### 8.5 Livrables attendus pour chaque site
- Code dans le repo de l'asso.
- README : comment modifier le contenu (pour la com), comment déployer (pour un dev).
- Un **guide d'une page** pour la personne qui édite : se connecter au CMS, modifier un texte, ajouter un événement.
- Liste des accès (où sont les comptes, qui est admin), stockée dans le gestionnaire de mots de passe, **pas dans le repo**.
