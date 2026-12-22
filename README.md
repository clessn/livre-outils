# Outils de recherche en sciences sociales numériques
## De l'idéation à la publication scientifique

**Lire le livre en ligne : <https://www.clessn.com/livre-outils/>** · [Télécharger le PDF](https://github.com/clessn/livre-outils/releases/latest/download/livre-outils.pdf) · [Journal des versions](https://github.com/clessn/livre-outils/releases)

Manuscrit d'un livre académique dirigé par **Alexis Bibeau-Gagnon**,
**Adrien Cloutier** et **Yannick Dufresne** (Université Laval / CLESSN).

Ce livre présente une sélection d'outils numériques à l'intention des chercheurs et étudiants en sciences
sociales. Il couvre la gestion de projet, les données, la bibliographie,
la collecte, la visualisation, la rédaction et l'intelligence artificielle.

> **Statut** : Manuscrit **accepté pour publication** aux Presses de l'Université Laval
> (confirmation du 15 juin 2026), dans la collection « Méthodes de recherche en sciences
> humaines ». Le manuscrit définitif est remis aux PUL à l'automne 2026 pour la révision
> linguistique ; la version en ligne continue d'évoluer. Ce dépôt contient les sources
> ouvertes du livre (format Quarto), une démarche reconnue par les PUL.

<!-- badges: start -->
<!-- badges: end -->

## Comment contribuer au projet du livre d'outils

Bienvenue ! Ce guide vous aidera à contribuer à notre projet de livre hébergé sur GitHub. Ne vous inquiétez pas si vous êtes nouveau sur Git ou GitHub ; ce guide étape par étape est conçu pour les débutants ayant une expérience technique limitée.

En proposant une modification, vous acceptez qu'elle soit publiée sous la [licence du livre](LICENSE.md) et qu'elle puisse être reprise dans ses éditions imprimées.

## Table des matières

1. [Prérequis](#prérequis)
2. [Installation de Git](#installation-de-git)
3. [Forker le dépôt](#forker-le-dépôt)
4. [Cloner votre fork](#cloner-votre-fork)
5. [Mettre votre fork à jour](#mettre-votre-fork-à-jour)
6. [Créer une branche pour votre contribution](#créer-une-branche-pour-votre-contribution)
7. [Apporter des modifications localement](#apporter-des-modifications-localement)
8. [Valider vos modifications](#valider-vos-modifications)
9. [Pousser les modifications sur GitHub](#pousser-les-modifications-sur-github)
10. [Créer une Pull Request](#créer-une-pull-request)
11. [Compiler le livre complet](#compiler-le-livre-complet)
12. [À propos du fichier .gitignore](#à-propos-du-fichier-gitignore)
13. [Gestion de la bibliographie avec Zotero](#gestion-de-la-bibliographie-avec-zotero)
14. [Étapes suivantes](#étapes-suivantes)

---

## Prérequis

- **Git** : Un système de contrôle de version que nous utiliserons pour gérer les modifications.
- **Compte GitHub** : Si vous n'en avez pas, vous pouvez vous inscrire sur [github.com](https://github.com).
- **Éditeur de texte** : Tout éditeur de texte simple comme Notepad, TextEdit, ou des éditeurs plus avancés comme Visual Studio Code.

## Installation de Git

### Installer Git

- **Windows** : Téléchargez et installez depuis [git-scm.com/download/win](https://git-scm.com/download/win).
- **macOS** : Téléchargez et installez depuis [git-scm.com/download/mac](https://git-scm.com/download/mac).
- **Linux** : Installez via votre gestionnaire de paquets, par exemple, `sudo apt-get install git`.

### Vérifier l'installation

Ouvrez votre invite de commande ou terminal et tapez :

```bash
git --version
```

Vous devriez voir la version de Git installée.

## Forker le dépôt

1. Accédez au [dépôt du livre](https://github.com/clessn/livre-outils).
2. Cliquez sur le bouton **Fork** dans le coin supérieur droit de la page.
3. Cela crée une copie du dépôt sous votre compte GitHub.

**Pourquoi un fork, et pas simplement un clone ?** Le dépôt est public, donc vous pouvez le cloner directement sur votre ordinateur. Vous ne pourrez toutefois pas y renvoyer vos modifications, parce que seuls les responsables du livre ont le droit d'écrire dans le dépôt de la CLESSN. Le fork est votre copie à vous sur GitHub, celle où vous avez le droit de pousser votre travail. C'est à partir de cette copie que vous proposerez vos modifications, au moyen d'une *pull request*.

## Cloner votre fork

1. Naviguez vers votre dépôt forké sur GitHub (il devrait être `github.com/VOTRE-NOM-D'UTILISATEUR/livre-outils`).
2. Cliquez sur le bouton **Code** et copiez l'URL.
3. Ouvrez votre invite de commande ou terminal.
4. Naviguez vers le répertoire où vous souhaitez stocker le projet, par exemple :

   ```bash
   cd Documents
   ```

5. Clonez votre dépôt forké :

   ```bash
   git clone https://github.com/VOTRE-NOM-D'UTILISATEUR/livre-outils.git
   ```

   Remplacez `VOTRE-NOM-D'UTILISATEUR` par votre nom d'utilisateur GitHub.

6. Accédez au dossier du projet :

   ```bash
   cd livre-outils
   ```

## Mettre votre fork à jour

Votre fork est une photo du livre au moment où vous l'avez créé. Le livre, lui, continue de changer, parce que d'autres contributions y sont fusionnées chaque semaine. Si vous travaillez à partir d'un fork qui date, vous modifierez un texte qui n'existe peut-être plus sous cette forme, et votre contribution entrera en conflit avec la version actuelle.

Avant de commencer une contribution, et chaque fois que vous en commencez une nouvelle :

1. Allez sur la page de votre fork sur GitHub.
2. Cliquez sur **Sync fork**, puis sur **Update branch**. Si GitHub indique que votre branche est déjà à jour, il n'y a rien à faire.
3. Ramenez ensuite ces changements sur votre ordinateur :

   ```bash
   git checkout main
   git pull
   ```

## Créer une branche pour votre contribution

Ne travaillez pas directement sur la branche `main` de votre fork. Créez une branche pour chaque contribution, avec un nom qui dit ce qu'elle contient :

```bash
git checkout -b correction-chapitre-1
```

Une branche garde vos contributions séparées les unes des autres. Si vous travaillez sur `main`, tout ce que vous pousserez par la suite s'ajoutera à votre première *pull request*, même si cela n'a aucun rapport avec elle. Avec une branche par contribution, vous pouvez en proposer plusieurs en même temps, et chacune peut être révisée et acceptée séparément. Votre branche `main`, elle, reste une copie fidèle du livre, facile à remettre à jour.

## Apporter des modifications localement

1. Ouvrez le fichier que vous souhaitez modifier à l'aide de votre éditeur de texte. Par exemple :

   - **Utiliser Positron** (l'interface de référence du livre) :

     ```bash
     positron chapitre_1.qmd
     ```
     
2. Apportez vos modifications et enregistrez le fichier.

## Valider vos modifications

1. Revenez à votre invite de commande ou terminal.
2. Vérifiez l'état de vos modifications :

   ```bash
   git status
   ```

3. Ajoutez vos modifications pour les valider :

   ```bash
   git add chapitre_1.qmd
   ```

4. Validez vos modifications avec un message :

   ```bash
   git commit -m "Correction des fautes de frappe dans le chapitre 1"
   ```

## Pousser les modifications sur GitHub

Envoyez votre branche vers votre fork sur GitHub, en reprenant le nom que vous lui avez donné :

```bash
git push --set-upstream origin correction-chapitre-1
```

L'option `--set-upstream` n'est nécessaire que la première fois. Si vous ajoutez d'autres modifications à la même branche par la suite, `git push` suffit.

## Créer une Pull Request

1. Allez sur votre dépôt forké sur GitHub. Juste après un `git push`, GitHub affiche un bandeau avec le bouton **Compare & pull request**. S'il est là, cliquez dessus et passez à l'étape 4.

2. Sinon, cliquez sur l'onglet **Pull Requests**, puis sur **New Pull Request**.

3. Choisissez votre branche (par exemple `correction-chapitre-1`) comme branche à comparer.

4. Assurez-vous que la *pull request* va de votre branche vers la branche `main` du dépôt original, `clessn/livre-outils`.

5. Cliquez sur **Create Pull Request**.

6. Ajoutez un titre descriptif et un commentaire sur vos modifications.

7. Cliquez à nouveau sur **Create Pull Request** pour soumettre.

## Compiler le livre complet

### Pourquoi compiler le livre complet ?

Ce projet est un **livre Quarto**, pas une collection de documents indépendants. Il est essentiel de toujours compiler le livre dans son ensemble et **jamais** les chapitres individuellement.

### La commande à utiliser

Pour compiler le livre en PDF, ouvrez votre terminal dans le dossier du projet et exécutez :

```bash
quarto render index.qmd --to pdf
```

Ou simplement :

```bash
quarto render
```

Le PDF final sera généré dans le dossier `_book/`.

**⚠️ NE PAS compiler les chapitres individuellement !**

### Prévisualiser pendant l'édition

Pour voir vos modifications en temps réel pendant que vous éditez :

```bash
quarto preview
```

Cela ouvre le livre dans votre navigateur et se met à jour automatiquement quand vous sauvegardez vos changements.

## À propos du fichier .gitignore

### Qu'est-ce que le .gitignore ?

Le fichier `.gitignore` indique à Git quels fichiers et dossiers **ne doivent pas** être suivis dans le dépôt. Cela garde le projet propre et évite de partager des fichiers inutiles ou problématiques.

### Ce qui est ignoré dans ce projet

Le `.gitignore` est configuré pour exclure :

- **`_book/`** : Le dossier contenant le PDF compilé (peut être regénéré)
- **`.quarto/`** : Cache interne de Quarto
- **`*_files/` et `*_cache/`** : Dossiers créés par erreur lors de rendus de chapitres individuels
- **Fichiers LaTeX temporaires** : `.aux`, `.log`, `.toc`, `.out`, etc.
- **Fichiers système** : `.DS_Store` (macOS), `Thumbs.db` (Windows)
- **Fichiers Office temporaires** : `~$*.docx`, `~$*.xlsx`, etc.

## Gestion de la bibliographie avec Zotero

**Cette section explique comment gérer les références bibliographiques du livre.** Toutes les citations dans le texte (format `@auteur_annee`) sont automatiquement compilées en une bibliographie à la fin du livre. La source unique de vérité pour toutes les références est la bibliothèque de groupe Zotero **CLESSN**, qui est automatiquement exportée vers le fichier `livre-outils.bib`.

### Installation et configuration de Zotero

Dans cette section, vous serez amené à installer Zotero ainsi que Better BibTeX, une extension de Zotero servant à générer et maintenir à jour des fichiers .bib à partir de Zotero.

#### Zotero

- Installer [Zotero](https://www.zotero.org/download/)
- Installer [Zotero Connector](https://www.zotero.org/download/)

- Une fois Zotero installé, créer un [compte Zotero](https://www.zotero.org/user/register/). Prenez note de votre identifiant et partagez-le avec un mainteneur du projet pour qu'il vous ajoute sur le groupe Zotero CLESSN.

- Allez dans vos courriels et suivez les directives pour joindre le groupe Zotero CLESSN.

#### Better BibTeX

- La prochaine étape sera d'installer [Better BibTeX](https://retorque.re/zotero-better-bibtex/installation/). Pour ce faire, allez dans l'onglet tools > Add-ons ensuite cliquez sur l'icône de paramètre et faites Install Add-on From File. Sélectionnez le fichier .xpi que vous avez téléchargé.

*IMPORTANT*

- Une fois l'add-on installé, allez dans les paramètres de Better BibTeX en allant dans l'onglet Zotero > Settings > Onglet Better BibTeX > Open Better BibTeX preferences...

- Dans la section Citation Key Format, collez ceci: `authEtal2.fold.lower.replace(find=".",replace=_) + len + shortyear | veryshorttitle + shortyear`

#### Génération du fichier .bib

Dans Zotero, vous devriez maintenant voir le groupe Zotero CLESSN dans les Group Libraries.

*Il est important de comprendre que tout changement que vous faites dans Zotero sera automatiquement synchronisé avec le groupe Zotero CLESSN. Si vous supprimez une référence, elle sera supprimée pour tout le monde!*

Clic-droit sur la collection livre-outils > Export Collection, choisissez le format Better BibLaTeX et cochez la case [x] Keep updated. Faites OK et sauvegardez le fichier dans le repo du projet livre-outils. Ce dossier sera constamment mis à jour avec les changements que vous faites dans Zotero et sera synchronisé avec le projet GitHub quand vous ferez vos pull requests.

Vous remarquerez qu'il y a déjà un fichier .bib dans le dossier. Vous pouvez le supprimer et le remplacer par le fichier que vous venez de générer.

#### Utilisation de Zotero lors de l'écriture

Lors de l'écriture, vous n'avez qu'à écrire @ dans votre éditeur pour faire sortir la palette de référencement.

#### Ajouter des références à Zotero

Il y a différentes façons d'ajouter des références au groupe Zotero CLESSN.

- Drag & drop à partir de votre librairie personnelle
- Drag & drop les PDF que vous avez sur votre ordinateur dans la collection livre-outils. Zotero va essayer de trouver les métadonnées automatiquement.
- Si il ne réussit pas, vous pourrez ajouter la référence en cliquant sur la baguette magique en haut à gauche du symbole " + " vert. L'outil de baguette magique est utile si vous possédez le DOI ou le ISBN de l'article/livre que vous devez ajouter. Dans les rares cas où Zotero ne trouve rien à propos de votre référence, vous pourrez remplir les différents champs manuellement.
- Utiliser le connecteur à l'intérieur de votre fureteur web. Zotero va aussi tenter de télécharger l'article directement et l'inclure dans la collection appropriée.

#### Autres avantages de Zotero
- Centralisation des PDFs
- Organisation des lectures par projet
- Annotations et notes directement dans Zotero
- Recherche rapide dans votre bibliothèque

## Étapes suivantes

- **Attendre la revue** : La branche `main` est protégée — toute PR doit être approuvée par **au moins un mainteneur** avant d'être fusionnée. Soyez patient, la revue peut prendre quelques jours.
- **Répondre aux commentaires** : Si des modifications sont demandées, apportez-les localement, validez, poussez, et elles seront automatiquement mises à jour dans votre pull request.
- **Pour une nouvelle contribution** : ne réutilisez pas la même branche. [Mettez votre fork à jour](#mettre-votre-fork-à-jour), puis [créez une nouvelle branche](#créer-une-branche-pour-votre-contribution).
- **Restez engagé** : N'hésitez pas à contribuer davantage ou à poser des questions si vous avez des doutes.

## Licence

Le texte et les figures du livre sont diffusés sous la licence [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.fr) : vous pouvez les lire et les partager tels quels, en citant la source, sans usage commercial et sans modification. Les extraits de code sont sous licence MIT et peuvent être réutilisés et adaptés librement. Le détail est dans [LICENSE.md](LICENSE.md).

## Versions et mise en ligne

Le livre porte un numéro de version, affiché sur la page de titre du PDF et sur le site.

- `0.9` : manuscrit soumis aux Presses de l'Université Laval.
- `1.0` : texte de l'édition imprimée, et son équivalent en ligne.
- `1.1`, `1.2`, etc. : révisions de la version en ligne.
- `2.0` : prochaine édition imprimée.

Le site n'est pas republié à chaque modification fusionnée. Il l'est à chaque nouvelle version, pour que le numéro affiché corresponde toujours au texte qu'on lit. Une contribution acceptée paraît donc en ligne avec la révision suivante.

Pour publier une version, les responsables du livre :

1. changent le numéro et la mention dans `_variables.yml`, le seul endroit où ils s'écrivent ;
2. compilent le PDF (`quarto render index.qmd --to pdf`) et créent une *release* GitHub portant ce numéro, avec `_book/livre-outils.pdf` en pièce jointe ;
3. compilent la version web (`quarto render --to html`) et la poussent sur la branche `gh-pages` ;
4. relancent la publication du site de la CLESSN (`gh workflow run cd.yml -R clessn/site-web --ref master`), qui copie la branche `gh-pages` à l'adresse du livre, <https://www.clessn.com/livre-outils/>. L'ancienne adresse, clessn.github.io/livre-outils, renvoie vers la même page sur clessn.com.

---

## Besoin d'aide ?

Si vous rencontrez des problèmes ou avez des questions, veuillez contacter les mainteneurs du projet. Nous sommes là pour vous aider à apprendre et à contribuer !

## Ressources supplémentaires

- [Guides GitHub](https://guides.github.com/activities/hello-world/)
- [Vidéos sur les bases de Git](https://www.youtube.com/watch?v=HVsySz-h9r4)

---

Merci pour votre contribution !


