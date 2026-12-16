# 🕹️ The Loom Arcade

Dix jeux de vocabulaire pour le secondaire, à partir des listes du professeur, en cinq langues : anglais, espagnol, allemand, italien ou portugais, avec le français en face. Un seul fichier HTML, aucune installation, aucun serveur à gérer. Les élèves jouent sur ordinateur, sur tablette ou sur téléphone. **Une connexion Internet est nécessaire à l'ouverture** : l'application charge React et Babel depuis un service externe.

Fait partie de la [Lesson Loom Suite](https://lessonloom.fr).

---

## Démo

**En ligne, sans téléchargement :** [lessonloom.fr/app/the-loom-arcade.html](https://lessonloom.fr/app/the-loom-arcade.html). Toujours à jour.

**Ou en local :** ouvrir `the-loom-arcade.html` dans un navigateur. C'est tout.

---

## Principe

1. **Le prof** choisit la langue de la liste, puis crée des paires (ex: *dog → chien*)
2. **Le prof** donne la liste à ses élèves — soit en partageant un lien depuis la
   version en ligne (bouton 🔗, avec son code QR), soit en téléchargeant un fichier qui
   contient déjà la liste (bouton 📥)
3. **L'élève** ouvre le lien ou le fichier et joue à 10 jeux différents avec cette liste

---

## 10 jeux

### Classiques

| Jeu | Description |
|---|---|
| 🃏 **Memory** | Retourner les cartes pour associer les paires |
| 🗂️ **Flashcards** | Carte FR → clic pour retourner → mot étranger, auto-évaluation |
| 🛸 **Le pendu** | Deviner le mot lettre par lettre, 6 vies |
| 🟩 **Word Guess** | Style Wordle — 6 essais, clavier AZERTY coloré (vert/jaune/gris) |
| 🔍 **Mots mêlés** | Grille auto-générée, 8 directions, choix du nombre de mots |

### 🕹️ Arcade

| Jeu | Description |
|---|---|
| ⚡ **Word Rush** | QCM chronométré avec combo 🔥 et vitesse croissante — et le mode **⏱ 60 s CHALLENGE** |
| 🧱 **Word Breaker** | Casse-briques — casse les lettres dans l'ordre pour former le mot |
| 👻 **Vocab Maze** | Ramasse les lettres sur une grille en évitant le fantôme (lent, normal ou rapide) |
| 🔨 **Whack-a-Word** | Tape la bonne taupe avant qu'elle disparaisse |
| 🪐 **Word Catcher** | Attrape la bonne traduction française avant qu'elle touche le sol — en mode Normal ou **FIRE** |

La plupart des jeux demandent de retrouver le mot étranger. **Word Catcher fait l'inverse** : le mot étranger est affiché, l'élève attrape sa traduction française.

**⇄ inverser** — sur l'écran de choix des jeux, ce bouton inverse le sens des questions pour tous les jeux (par exemple « Anglais → Français »). Dans un jeu, l'étiquette « ⇄ INVERSÉ » le rappelle. Le choix vaut pour la séance en cours.

**Lettres accentuées** — quand la liste contient des lettres comme `é`, `ñ`, `ü` ou `ç`, elles s'ajoutent aux claviers du pendu et de Word Guess.

**Expressions de plusieurs mots** — espaces, apostrophes et traits d'union s'affichent dans tous les jeux : `get up`, `don't`, `well-known`. L'élève ne tape que les lettres.

Dans **Word Guess**, si la liste mêle mots courts et longues expressions, l'élève choisit avant de jouer : les mots courts seulement (12 lettres maximum, sans compter espaces et signes), ou tous. La grille s'adapte à la largeur de l'écran ; sur téléphone, les longues expressions deviennent difficiles à lire.

---

## Fonctionnalités

### Saisie rapide
- **La langue de la liste** se choisit d'abord : anglais, espagnol, allemand, italien ou portugais, en face du français
- **Collage instantané** : colle une liste depuis Word, Excel, un site… les paires sont détectées automatiquement
- Séparateurs reconnus : `tab` `;` `:` `→` `=` `–` ou 2+ espaces
- Saisie manuelle aussi disponible (champ par champ)
- **Un collage (`Ctrl+V` ou par le menu) ajoute les paires tout seul.** Si le texte arrive
  autrement — saisi à la main ou glissé — l'application affiche
  « ✓ N détectées » mais **il faut cliquer sur « + Ajouter »** pour qu'elles entrent
  dans la liste. Tant que ce n'est pas fait, le bouton 💾 Sauvegarder reste gris

### Combien de paires par jeu

Chaque jeu a besoin d'un minimum. En dessous, il ne s'affiche pas.

| Minimum | Jeux |
|---|---|
| 1 paire | Flashcards, Le pendu, Word Guess, Word Breaker, Vocab Maze |
| 2 paires | Memory |
| 3 paires | Mots mêlés, Word Rush, Whack-a-Word |
| 4 paires | Word Catcher |

**Une dizaine de paires** est un bon format : tous les jeux fonctionnent, et une partie
tient dans une fin d'heure.

### Scoring
- **3 étoiles par mot** (critères adaptés par jeu)
- Écran récap coloré avec grille de maîtrise par mot
- Bouton **"Rejouer les ratés"** pour relancer uniquement les mots ≤ 1 étoile
- **Bilan de session** cumulé (remis à zéro si on quitte la page)

### Word Rush — le mode ⏱ 60 s CHALLENGE
Le plus de mots possible en 60 secondes. Chaque bonne réponse ajoute un mot au score ; chaque erreur retire 3 secondes. Quand la liste est finie, elle repart mélangée.

- Le **record** est gardé pour chaque liste, dans le navigateur de l'élève : « NEW RECORD! » s'affiche quand il est battu
- L'écran de fin rappelle le record et les mots à revoir

### Word Catcher — le sens inverse
Le mot étranger reste affiché en haut ; quatre traductions tombent du ciel, une seule est la bonne, les autres sont tirées de votre propre liste. L'élève déplace une soucoupe aux flèches ou au doigt.

- Attraper le bon mot fait passer au suivant ; attraper un mauvais coûte une vie, sur les trois disponibles
- Laisser tomber le bon mot ne coûte pas de vie : il revient **une fois**, puis il est compté sans étoile
- La vitesse augmente d'un cran tous les cinq mots réussis, jusqu'à un plafond
- **Mode FIRE**, à choisir avant de jouer : ça tombe très vite dès le début, et ça accélère plus fort
- **Quatre paires minimum** dans la liste, puisqu'il faut une bonne réponse et trois leurres crédibles

### Au clavier, au doigt, avec ou sans son
- **Sur ordinateur, au clavier** : les lettres pour le pendu ; Espace puis → ou ← pour les Flashcards ; les flèches ← et → pour Word Breaker et Word Catcher ; les quatre flèches ou Z Q S D pour Vocab Maze ; **Entrée** passe au mot suivant dans le pendu, Word Guess, Word Breaker et Vocab Maze.
- **Sur téléphone**, tout se joue au doigt. Sur petit écran, l'Arcade se resserre : bandeau du haut sur une ligne, mention du bas rangée en fin de page, grille de Vocab Maze à la largeur de l'écran. Vocab Maze se joue le téléphone debout.
- **Le son** est coupé à l'ouverture. Le bouton en haut à droite le rallume, et l'Arcade s'en souvient sur cet appareil.

### Guide d'accueil
Un guide s'affiche au premier lancement côté professeur : créer une liste, jouer, partager par fichier ou par lien, prévisualiser en mode élève. Il ne réapparaît plus ensuite, et reste accessible par le bouton **Guide** de la barre du haut. Les élèves arrivant par un lien partagé ne le voient jamais.

### Mode prof / élève
- **Prof** : crée et gère des listes sauvegardées (localStorage), accès à tous les jeux
- **Élève** : arrive via un lien partagé, voit uniquement les jeux pour cette liste
- Bouton 👁️ pour prévisualiser en mode élève
- Bouton 🔗 pour copier le lien de partage, avec son code QR

### Ranger et retrouver ses listes
- **Recherche** : un champ en haut de « Mes listes » filtre en direct, dans les titres **et dans les mots** des listes, sans tenir compte des accents. Le mot trouvé passe en tête des étiquettes de la carte, en jaune.
- **Archives** : le bouton 🗄️ range une liste terminée dans la section « Archives », repliée en bas de page ; ↩️ la ressort. Une liste archivée garde ses liens et ses fichiers élèves : seul son affichage change.
- La corbeille 🗑️ demande confirmation avant de supprimer une liste.

### Sauvegarder et échanger ses listes
Les listes sont enregistrées dans le navigateur, pas dans le fichier. Elles restent en place tant qu'on ouvre l'Arcade au même endroit, avec le même navigateur.

- **⬇️ Exporter** : on coche les listes voulues et l'on obtient un fichier `.json`. Tout cocher, c'est une sauvegarde complète ; une ou deux listes, c'est un fichier à envoyer à une collègue.
- **⬆️ Importer** : l'écran montre ce que contient le fichier avant d'accepter. Les listes importées **s'ajoutent** aux siennes, rien n'est remplacé ; une liste dont le nom existe déjà reçoit la mention « (importée) ». Les listes archivées reviennent archivées.

Le fichier exporté ne s'ouvre que dans The Loom Arcade.

### Partage

**Le lien (bouton 🔗)**, depuis la version en ligne — la liste est compressée dans
l'adresse elle-même (`#l=...`). Aucun serveur, aucune base de données : tout est dans
le lien. Il se colle dans Pronote, sur l'ENT ou dans le cahier de textes ; ses élèves
cliquent et jouent aussitôt. Le message qui confirme la copie propose aussi le **code QR**
du lien, à projeter en classe ou à enregistrer en image. Les anciens liens (`#shared=...`)
s'ouvrent toujours.

Un fichier ouvert depuis son ordinateur ne peut pas donner de lien : il mènerait au
disque du professeur. L'Arcade le signale et propose le fichier élève.

**Le fichier (bouton 📥)**, dans les deux versions — un fichier HTML se télécharge avec
votre liste déjà dedans. À déposer sur l'ENT, dans le cahier de textes, ou à envoyer par
courriel. Le fichier obtenu n'affiche pas le guide d'accueil, et porte le bandeau **ÉLÈVE**.

---

## Limites

- **Une connexion Internet est nécessaire à chaque ouverture**, y compris pour un fichier téléchargé. Sans connexion, un message le signale.
- **Certains réseaux d'établissement filtrent les services externes** : testez depuis votre poste avant de diffuser à vos élèves.
- **Plus la liste est longue, plus le lien l'est aussi** — environ 240 caractères pour 10 paires, 760 pour 50, 1 300 pour 100. Certaines messageries ou ENT coupent les liens très longs, et un lien coupé donne une liste vide : pour une grande liste, préférez le fichier téléchargé.
- **Les listes et les scores restent dans le navigateur.** Le professeur ne reçoit pas les scores de ses élèves ; vider les données de navigation efface les listes (pensez à ⬇️ Exporter).

---

## Installation

Il n'y en a pas. C'est un fichier HTML unique.

### Option 1 : en ligne
Ouvrir [lessonloom.fr/app/the-loom-arcade.html](https://lessonloom.fr/app/the-loom-arcade.html). C'est aussi la version où le lien 🔗 marche chez les élèves.

### Option 2 : en local
Télécharger `the-loom-arcade.html` et l'ouvrir dans un navigateur.

### Option 3 : sur un site
Héberger le fichier sur n'importe quel serveur web ou GitHub Pages.

```html
<a href="https://votre-site.fr/the-loom-arcade.html" target="_blank">
  🎮 The Loom Arcade
</a>
```

### Option 4 : GitHub Pages
1. Forker ce repo
2. Activer GitHub Pages (Settings → Pages → Source: main branch)
3. Le jeu est accessible à `https://votre-username.github.io/the-loom-arcade/the-loom-arcade.html`

---

## Stack technique

- **React 18** via CDN (pas de build, pas de node_modules)
- **Babel standalone** pour la transpilation JSX dans le navigateur
- **localStorage** pour sauvegarder les listes du prof
- **Compression intégrée au navigateur** pour le lien, et un fabricant de codes QR inclus dans le fichier
- **Aucune dépendance serveur** — tout tourne côté client

---

## Structure du projet

```
the-loom-arcade/
├── the-loom-arcade.html   ← le fichier unique, prêt à l'emploi
├── README.md              ← ce fichier
└── LICENSE                ← AGPLv3
```

---

## Personnalisation

Le fichier est auto-contenu. Pour modifier :

- **Couleurs / design** : chercher l'objet `C = {` en haut du script (tokens de design)
- **Ajouter un jeu** : créer un composant React, l'ajouter au tableau `GAMES` et à l'objet `GM`
- **Langues des listes** : tableau `LANGUES` (code, nom, exemple de saisie)
- **Langue de l'interface** : tous les textes FR sont en dur dans le code

---

## Crédits

- Design inspiré des jeux vidéo rétro en pixel art (nuages, tuyaux, couleurs)

---

## Licence

**GNU Affero General Public License v3 (AGPLv3)** — © 2026 Maïwena Gadegbeku

Vous êtes libre d'utiliser, d'étudier, de modifier et de redistribuer cet outil. En contrepartie, toute version modifiée qui est redistribuée **ou mise à disposition sur un serveur** doit être publiée sous cette même licence, code source compris.

Une condition supplémentaire s'ajoute, au titre de l'article 7(b) : toute version modifiée diffusée publiquement doit créditer visiblement l'autrice originale, dans l'interface ou dans la documentation :

> "Based on The Loom Arcade by Maïwena Gadegbeku"

Ce crédit ne peut être ni retiré, ni dissimulé aux utilisateurs.

Voir le fichier [LICENSE](LICENSE) pour le texte complet, et <https://www.gnu.org/licenses/agpl-3.0.html> pour la licence officielle.
