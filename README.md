# Lexa Music Tour - Fiche de lecture

Site educatif (niveau secondaire) sur **la musique dans differents pays du monde**.

## 1) Objectif du projet

Ce projet a ete cree pour :
- presenter la richesse musicale de plusieurs pays ;
- montrer le lien entre musique, histoire et culture ;
- proposer une navigation simple et visuelle pour un public scolaire.

Le site contient :
- une page d'accueil avec une grille de cartes par pays ;
- 12 pages pays avec video, resume, contexte culturel et artistes.

## 2) Technologies utilisees

- **HTML5** : structure des pages (`index.html` + pages pays).
- **CSS3** : mise en page, design, animations, responsive (`style.css`).
- **YouTube Embed** : integration de videos via `iframe`.
- **Aucun framework** : pas de React, Bootstrap ou bibliotheque JS lourde.

## 3) Organisation des fichiers

```text
Lexa Music Tour/
|- index.html
|- style.css
|- README.md
|- pages/
   |- guadeloupe.html
   |- martinique.html
   |- congo.html
   |- france.html
   |- etats-unis.html
   |- cote-divoire.html
   |- haiti.html
   |- bresil.html
   |- nigeria.html
   |- royaume-uni.html
   |- afrique-du-sud.html
   |- madagascar.html
```

## 4) Etapes de creation du site

1. **Creation de la base visuelle globale**  
   - mise en place du style principal (couleurs, typographie, cartes, ombres).

2. **Creation de la page d'accueil**  
   - ajout d'une introduction ;  
   - construction d'une grille responsive de cartes pays ;  
   - ajout des liens vers chaque page.

3. **Creation des pages pays**  
   Chaque page respecte la meme structure :
   - header visuel avec couleurs du drapeau ;
   - video YouTube integree ;
   - resume de la video ;
   - informations supplementaires (histoire + styles + evolution) ;
   - liste d'artistes (nom, style, description, actualite/influence).

4. **Verification finale**  
   - controle des liens ;
   - verification responsive mobile/desktop ;
   - verification de l'absence d'erreurs de lint.

## 5) Codes importants a connaitre (pour presentation orale)

### A. Grille responsive des cartes (accueil)

Pourquoi c'est important :
- permet d'afficher automatiquement les cartes sur plusieurs colonnes ;
- s'adapte facilement a la taille d'ecran.

```css
.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 1.1rem;
}
```

### B. Effet hover moderne sur les cartes

Pourquoi c'est important :
- rend l'interface vivante ;
- donne un retour visuel clair a l'utilisateur.

```css
.country-card {
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.country-card:hover {
  transform: translateY(-6px) scale(1.01);
  box-shadow: 0 18px 30px rgba(15, 23, 42, 0.2);
}
```

### C. Video YouTube responsive (format 16:9)

Pourquoi c'est important :
- l'iframe garde une bonne proportion sur mobile et desktop.

```css
.video-wrapper {
  position: relative;
  width: 100%;
  padding-top: 56.25%;
}

.video-wrapper iframe {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}
```

### D. Structure HTML d'une carte pays

Pourquoi c'est important :
- combine image, titre et lien vers une page detail.

```html
<a class="country-card" href="pages/france.html">
  <img src="https://flagcdn.com/w640/fr.png" alt="Drapeau de la France" />
  <div class="card-content"><h3>France</h3></div>
</a>
```

### E. Header colore selon le pays

Pourquoi c'est important :
- donne une identite visuelle immediate a chaque page.

```html
<header class="country-header" style="background: linear-gradient(120deg, #0055a4, #ffffff, #ef4135);">
  <h1>France</h1>
</header>
```

## 6) Points forts du projet

- Design moderne mais simple (adapté au secondaire).
- Navigation claire entre accueil et pages pays.
- Contenu pedagogique (video + explications + artistes).
- Site responsive (ordinateur, tablette, mobile).

## 7) Axes d'amelioration possibles

- ajouter une barre de recherche par pays/style musical ;
- ajouter un menu de navigation global ;
- ajouter une mini frise chronologique musicale par pays ;
- optimiser les images locales pour de meilleures performances offline.

## 8) Conseils pour ta presentation

Tu peux structurer ton oral en 4 parties :
1. **Besoin** : "Je voulais un site educatif simple sur la musique dans le monde."  
2. **Solution technique** : "J'ai utilise HTML/CSS, sans framework, avec une grille responsive."  
3. **Demonstration** : accueil -> clic sur un pays -> lecture d'une page complete.  
4. **Bilan** : points forts + ameliorations futures.

---

Projet realise pour un usage scolaire et pedagogique.
