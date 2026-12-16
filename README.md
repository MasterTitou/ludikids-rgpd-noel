# Ludikids SA — Formulaire de consentement RGPD (Édition Noël)

Mini-site web autonome réalisé dans le cadre de l’exercice du cours **« Aspects organisationnels, juridiques et éthiques — La protection des données (RGPD) »** (HELMo).

## Objectif de l’exercice

Concevoir un formulaire de consentement conforme au RGPD pour une entreprise de jeux et jouets pour enfants (**Ludikids SA**) souhaitant informer ses clients par e-mail :

- de ses **catalogues saisonniers** (Pâques, Saint-Nicolas, Noël),
- de ses **actions promotionnelles en magasin**,
- de ses **enquêtes de satisfaction**,
- des **nouveautés de ses partenaires**, et en particulier la marque **LEGO®**.

## Points de conformité RGPD mis en œuvre

- **Principe de proportionnalité (minimisation)** : collecte limitée à l’e-mail (obligatoire) et au prénom (facultatif), sans données excessives.
- **Consentement actif et univoque** : toutes les cases sont décochées par défaut, aucun consentement passif.
- **Consentement libre** : inscription 100 % facultative (validation autorisée même avec 0 case cochée), aucun blocage d’accès au service (modèle *Walmart*).
- **Consentement spécifique & granulaire** :
  - sélection par fête (Pâques, Saint-Nicolas, Noël),
  - dissociation stricte des communications Ludikids SA et des partenaires commerciaux nommément désignés (*LEGO System A/S*, *Playmobil*, *Ravensburger*, *Asmodee*, *Kapla* — modèle *DigitaWeb*),
  - séparation claire d’avec les Conditions Générales (modèle *Sainsbury’s*).
- **Consentement éclairé** : infobulles contextuelles `?` sur chaque champ (modèle *Cyber-Duck*), synthèse 2 colonnes façon *LinkedIn*, questions-réponses accessibles (*Renault / L’Oréal*), mentions complètes Art. 13 (*France Télévisions*).
- **Démontrabilité (Art. 7.1)** : journal de preuve horodaté avec piste d’audit et export JSON du reçu.
- **Retrait facile et granulaire (Art. 7.3)** : choix du rythme de contact modéré (*Spotify / The Daily Sip*), interrupteurs individuels à effet immédiat et bouton rouge de désinscription totale en un clic (*The Guardian*).

## Habillage de Noël & fonctionnalités bonus

- Chute de flocons de neige sur `<canvas>` 60 FPS (désactivable via le bouton **Neige : ON / OFF** et respectueux de `prefers-reduced-motion`).
- Guirlande lumineuse animée, ruban festif, bonnet de Noël sur le logo, illustration sapin/cadeau, houx et compte à rebours dynamique jusqu’au 25 décembre.
- **Bouton « Repères cours RGPD »** dans l’en-tête pour afficher les références exactes aux slides et exemples du cours lors d’une présentation.

## Aperçu local

Ouvrir directement `index.html` dans n’importe quel navigateur web (aucune installation requise).
