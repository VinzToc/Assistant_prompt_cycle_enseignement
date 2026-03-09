# 🎓 Assistant de prompt pour cycle / séquence d'enseignement

> Une application web intuitive pour aider les enseignants à structurer des prompts pédagogiques destinés aux assistants IA (ChatGPT, Claude, Gemini, Mistral, etc.)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)

---

## 📚 Table des matières

- [Présentation](#-présentation)
- [Démarche de construction](#-démarche-de-construction-du-prompt)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Fonctionnalités](#-fonctionnalités)
- [Structure du prompt généré](#-structure-du-prompt-généré)
- [Technologies utilisées](#-technologies-utilisées)
- [Contribution](#-contribution)
- [Licence](#-licence)

---

## 🎯 Présentation

Cet outil a été conçu pour **simplifier la création de prompts structurés** destinés aux assistants IA dans le cadre de l'enseignement. Il permet aux enseignants de générer des instructions claires et complètes pour créer des cycles ou séquences d'enseignement adaptés à leurs besoins.

### Pourquoi cet outil ?

Les assistants IA comme ChatGPT, Claude, Gemini ou Mistral sont de plus en plus utilisés par les enseignants pour :
- Préparer des séquences pédagogiques
- Créer des évaluations
- Adapter les contenus à différents niveaux
- Proposer des activités variées

Cependant, **la qualité des résultats dépend directement de la qualité du prompt** fourni à l'IA. Un prompt mal structuré peut donner des résultats vagues ou inadaptés.

**Cet assistant vous guide** à travers un formulaire structuré pour générer automatiquement un prompt optimisé, garantissant des réponses pertinentes et exploitables.

---

## 🧠 Démarche de construction du prompt

### Principes fondamentaux

La construction d'un prompt efficace pour un assistant IA repose sur plusieurs principes pédagogiques et techniques :

#### 1. **Définition du rôle (Role-Playing)**
```
🎓 RÔLE
Tu es professeur de [Matière]
```
En assignant un rôle précis à l'IA, on active des connaissances spécifiques et un contexte disciplinaire adapté. L'IA adopte alors le vocabulaire, les méthodes et les références propres à cette discipline.

#### 2. **Clarification de l'objectif**
```
🎯 OBJECTIF PRINCIPAL
Élabore un cycle d'enseignement avec les caractéristiques suivantes :
```
Un objectif clair évite les ambiguïtés et oriente la réponse de l'IA vers un livrable précis (ici, un cycle d'enseignement structuré).

#### 3. **Spécification des contraintes**
```
📋 CARACTÉRISTIQUES DU CYCLE
• Nombre de séances : X
• Niveau de classe : Y
• Sujet/Thème : Z
```
Les contraintes encadrent la production et assurent que le résultat sera adapté au contexte réel de l'enseignant (nombre d'heures disponibles, niveau des élèves, programme à couvrir).

#### 4. **Guidage méthodologique**
```
💡 ACTIVITÉS PÉDAGOGIQUES
Tu proposeras un panel d'activités pédagogiques adaptées...
```
On indique explicitement le type de pédagogie souhaité (active, participative, ludique) pour éviter des cours magistraux classiques si ce n'est pas l'intention.

#### 5. **Ancrage dans les programmes officiels**
```
🎯 COMPÉTENCES VISÉES SELON LES PROGRAMMES
• [Compétence 1]
• [Compétence 2]
```
Lier le cycle aux compétences du socle commun ou des programmes garantit l'alignement pédagogique et la conformité institutionnelle.

#### 6. **Prise en compte de la diversité**
```
♿ ADAPTATIONS NÉCESSAIRES
[Besoins spécifiques]
```
L'inclusion est essentielle : l'IA peut proposer des aménagements pour élèves dys-, allophones, à haut potentiel, en situation de handicap, etc.

#### 7. **Structuration détaillée**
```
📝 STRUCTURE DE CHAQUE SÉANCE
• Numéro et titre
• Objectif principal
• Situation(s) clé(s)
• Évaluation prévue
• Progression
```
Une structure explicite assure la cohérence pédagogique et la progressivité des apprentissages.

#### 8. **Évaluation finale**
```
✅ ÉVALUATION FINALE DU CYCLE
Type : [Quizz, QCM, Rédaction...]
```
Préciser le mode d'évaluation permet à l'IA de calibrer les objectifs et de proposer des activités préparatoires adaptées.

#### 9. **Format de livraison**
```
📄 FORMAT DE LIVRAISON
Support modifiable (.docx) et imprimable (.pdf)
```
Indiquer le format attendu permet d'obtenir un contenu directement exploitable dans la pratique professionnelle.

### 🔄 Processus itératif

L'utilisation de cet assistant s'inscrit dans une démarche itérative :

1. **Génération initiale** : Créer un premier prompt avec l'assistant
2. **Soumission à l'IA** : Utiliser le prompt avec ChatGPT, Claude, etc.
3. **Analyse critique** : Évaluer la pertinence de la réponse
4. **Ajustement** : Modifier le prompt si nécessaire (préciser, ajouter des contraintes)
5. **Validation pédagogique** : Adapter le résultat à sa pratique

---

## 💻 Installation

### Prérequis

Aucun prérequis technique n'est nécessaire ! L'application fonctionne entièrement dans le navigateur.

### Méthode 1 : Utilisation directe

1. **Téléchargez** le fichier `prompt-structurer.html`
2. **Ouvrez-le** avec votre navigateur web (Chrome, Firefox, Safari, Edge)
3. **C'est prêt !** Aucune installation supplémentaire requise

### Méthode 2 : Clonage du dépôt

```bash
# Cloner le dépôt
git clone https://github.com/votre-username/assistant-prompt-enseignement.git

# Accéder au répertoire
cd assistant-prompt-enseignement

# Ouvrir le fichier HTML
# Sur macOS
open prompt-structurer.html

# Sur Linux
xdg-open prompt-structurer.html

# Sur Windows
start prompt-structurer.html
```

### Méthode 3 : Hébergement web

Vous pouvez également héberger l'application sur :
- **GitHub Pages**
- **Netlify**
- **Vercel**
- Votre propre serveur web

---

## 🚀 Utilisation

### Étape 1 : Remplir le formulaire

1. **Profil enseignant**
   - Sélectionnez votre matière d'enseignement
   - Si votre matière n'apparaît pas, choisissez "Autre" et précisez

2. **Caractéristiques du cycle**
   - Nombre de séances (1 à 12)
   - Niveau de classe (du primaire à l'université)
   - Thème ou sujet du cycle

3. **Compétences visées**
   - Indiquez les compétences selon les programmes officiels
   - Au moins 1 compétence est requise, jusqu'à 3 possibles

4. **Évaluation finale**
   - Sélectionnez un ou plusieurs types d'évaluation
   - Options : Quizz, QCM, Rédaction, Exposé oral, etc.

5. **Adaptations** (optionnel)
   - Précisez les besoins spécifiques de vos élèves
   - Exemple : dyslexie, TDAH, handicaps sensoriels, etc.

### Étape 2 : Générer le prompt

Cliquez sur le bouton **"✨ Générer le Prompt"**

Le prompt structuré apparaît dans une zone dédiée avec toutes vos informations formatées.

### Étape 3 : Copier et utiliser

1. Cliquez sur **"📋 Copier"** pour copier le prompt dans votre presse-papiers
2. Ouvrez votre assistant IA préféré :
   - [ChatGPT](https://chat.openai.com) (OpenAI)
   - [Claude](https://claude.ai) (Anthropic)
   - [Gemini](https://gemini.google.com) (Google)
   - [Mistral](https://chat.mistral.ai) (Mistral AI)
   - Ou tout autre modèle de langage

3. **Collez le prompt** dans l'interface de chat
4. **Analysez la réponse** et ajustez si nécessaire

### Étape 4 : Exploiter le résultat

L'IA vous fournira :
- ✅ Un plan détaillé de séances
- ✅ Des activités pédagogiques variées
- ✅ Des propositions d'évaluation
- ✅ Des adaptations pour élèves à besoins spécifiques
- ✅ Une progression cohérente

Vous pouvez ensuite demander à l'IA de :
- Générer les documents au format .docx ou .pdf
- Détailler une séance particulière
- Proposer des ressources complémentaires
- Adapter le contenu à d'autres niveaux

---

## ✨ Fonctionnalités

### 📋 Formulaire intelligent

- **Liste exhaustive de matières** couvrant :
  - Lettres et Langues (Français, Anglais, Latin, etc.)
  - Sciences (Maths, Physique-Chimie, SVT, NSI, etc.)
  - Sciences Humaines (Histoire-Géo, SES, Philosophie, etc.)
  - Arts et Culture
  - Éducation Physique
  - Enseignement Professionnel (tous secteurs)

- **Tous les niveaux scolaires** :
  - Primaire (CP à CM2)
  - Collège (6ème à 3ème)
  - Lycée général et technologique
  - Lycée professionnel (CAP, Bac Pro)
  - Supérieur (Licence, Master)

- **Validation en temps réel** des champs requis
- **Textes d'aide** pour guider la saisie

### 🎨 Interface utilisateur

- **Design responsive** : fonctionne sur ordinateur, tablette et smartphone
- **Animations fluides** pour une expérience agréable
- **Accessibilité** : contraste élevé, labels clairs
- **Mode copie rapide** avec feedback visuel

### 🔄 Gestion des prompts

- **Réinitialisation** du formulaire en un clic
- **Création multiple** : générez plusieurs prompts successifs
- **Historique** : le prompt reste visible tant que vous ne quittez pas la page

---

## 📝 Structure du prompt généré

Voici un exemple de prompt généré par l'application :

```
🎓 RÔLE
Tu es professeur de Mathématiques.

🎯 OBJECTIF PRINCIPAL
Élabore un cycle d'enseignement avec les caractéristiques suivantes :

📋 CARACTÉRISTIQUES DU CYCLE
• Nombre de séances : 6
• Niveau de classe : 5ème
• Sujet/Thème : Les fractions et opérations

💡 ACTIVITÉS PÉDAGOGIQUES
Tu proposeras un panel d'activités pédagogiques adaptées au thème 
et permettant aux élèves une mise en situation pratique (quizz, jeux, 
débats, etc.).

🎯 COMPÉTENCES VISÉES SELON LES PROGRAMMES
• Comprendre et utiliser la notion de fraction
• Effectuer des opérations sur les fractions
• Résoudre des problèmes faisant intervenir des fractions

♿ ADAPTATIONS NÉCESSAIRES
Élèves dyslexiques : support visuel renforcé, police adaptée
Élèves dyscalculiques : manipulation concrète, étapes détaillées

📝 STRUCTURE DE CHAQUE SÉANCE
Pour chaque séance, indique :
• Numéro et titre de séance
• Objectif principal
• Situation(s) clé(s)
• Évaluation prévue
• Évolution/progression par rapport à la séance précédente

✅ ÉVALUATION FINALE DU CYCLE
Ajoute une évaluation finale de cycle sous forme de : QCM, Exercices pratiques

📄 FORMAT DE LIVRAISON
Tu proposeras la création d'un support modifiable au format .docx 
et imprimable au format .pdf
```

---

## 🛠️ Technologies utilisées

- **HTML5** : Structure sémantique et accessible
- **CSS3** : 
  - Variables CSS pour la cohérence visuelle
  - Animations et transitions fluides
  - Flexbox et Grid pour la mise en page responsive
  - Design moderne sans framework externe
- **JavaScript Vanilla** :
  - Manipulation du DOM
  - Gestion des événements
  - Validation de formulaire
  - Génération dynamique de contenu
  - API Clipboard pour la copie

**Aucune dépendance externe** : l'application fonctionne de manière autonome.

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Voici comment participer :

### Signaler un bug

1. Vérifiez que le bug n'a pas déjà été signalé dans les [Issues](https://github.com/votre-username/assistant-prompt-enseignement/issues)
2. Ouvrez une nouvelle issue avec :
   - Description claire du problème
   - Étapes pour reproduire
   - Comportement attendu vs comportement observé
   - Captures d'écran si pertinent

### Proposer une amélioration

1. Ouvrez une issue décrivant votre idée
2. Attendez les retours de la communauté
3. Si validé, créez une Pull Request

### Développer une fonctionnalité

1. **Forkez** le projet
2. Créez une **branche** pour votre fonctionnalité
   ```bash
   git checkout -b feature/ma-nouvelle-fonctionnalite
   ```
3. **Committez** vos changements
   ```bash
   git commit -m "Ajout de [fonctionnalité]"
   ```
4. **Poussez** vers votre fork
   ```bash
   git push origin feature/ma-nouvelle-fonctionnalite
   ```
5. Ouvrez une **Pull Request**

### Idées de contributions

- 🌍 Traduction en d'autres langues (anglais, espagnol...)
- 📚 Ajout de templates de prompts prédéfinis
- 💾 Fonction de sauvegarde locale des prompts
- 📊 Intégration d'exemples de résultats IA
- ♿ Amélioration de l'accessibilité (lecteurs d'écran)
- 🎨 Thèmes visuels alternatifs
- 📱 Application mobile native

---

## 📄 Licence

Ce projet est sous licence **MIT**. Vous êtes libre de :

- ✅ Utiliser l'application à des fins personnelles ou professionnelles
- ✅ Modifier le code source
- ✅ Distribuer l'application
- ✅ Utiliser le code dans des projets commerciaux

Voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## 👨‍🏫 Auteur

Créé avec passion pour la communauté enseignante.

**Contact :** [Votre email ou compte GitHub]

---

## 🙏 Remerciements

- Merci à tous les enseignants qui utilisent et testent cet outil
- Merci à la communauté open-source pour l'inspiration
- Polices utilisées : [Crimson Pro](https://fonts.google.com/specimen/Crimson+Pro) et [DM Sans](https://fonts.google.com/specimen/DM+Sans) (Google Fonts)

---

## 📌 Ressources complémentaires

### Guides d'utilisation des assistants IA

- [Guide ChatGPT pour enseignants](https://openai.com/education)
- [Documentation Claude](https://www.anthropic.com/claude)
- [Gemini pour l'éducation](https://edu.google.com/gemini)

### Pédagogie et IA

- [UNESCO - IA et éducation](https://www.unesco.org/fr/artificial-intelligence/education)
- [Eduscol - Numérique éducatif](https://eduscol.education.fr/pid39067/numerique-educatif.html)
- [L'IA au service de la différenciation pédagogique](https://www.reseau-canope.fr/)

---

## ⭐ Soutenez le projet

Si cet outil vous est utile :
- ⭐ **Donnez une étoile** au projet sur GitHub
- 🔄 **Partagez-le** avec vos collègues enseignants
- 💬 **Donnez votre avis** dans les issues
- 🤝 **Contribuez** au développement

---

**Fait avec ❤️ pour les enseignants du monde entier**
