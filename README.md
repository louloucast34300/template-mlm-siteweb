# template-mlm-siteweb

Modèle de site vitrine pour des conseillers qui vendent des formations en réseau. Le site est le même pour tous : on l'adapte à un conseiller en modifiant un seul fichier de coordonnées.

> Projet réalisé entre avril et juin 2022. Il n'est plus maintenu et reste en ligne comme archive.

## Pages

| Page | Contenu |
|---|---|
| Accueil | Présentation, catégories de formations et chiffres clés |
| Nos formations | Catalogue de 35 formations réparties en 8 catégories |
| Détail d'une formation | Programme, prérequis, durée, tarif et modalités |
| Marketing de réseau | Bandeau seul, contenu à rédiger |
| Contact | Coordonnées du conseiller et formulaire |

## Stack

- HTML, CSS et JavaScript (modules ES), sans framework ni étape de build
- Bootstrap 5.1 et Font Awesome 6.1, chargés par CDN

## Lancer le site

Les modules JavaScript ont besoin d'un serveur local : ouvrir `index.html` directement dans le navigateur ne suffit pas.

```bash
git clone https://github.com/louloucast34300/template-mlm-siteweb.git
cd template-mlm-siteweb
python3 -m http.server 8000
```

Ouvrir ensuite http://localhost:8000/, sans ajouter `index.html` à l'adresse.

## Personnaliser

### Le conseiller

Ses coordonnées sont dans `data/user.js`. Elles alimentent la page Contact et le pied de page de tout le site.

```js
export const user = {
    id: 1,
    username: "David",
    lastname: "Levy",
    phone: "06787654543",
    email: "david.levy@template.com",
    postal: "18 rue de la République - 84000 AVIGNON",
    img: "../images/profil.png",
}
```

### Les formations

Chaque catégorie a son fichier dans `data/` (`anglais.js`, `wordpress.js`, etc.).

- **Ajouter une formation :** copier une entrée du fichier concerné et lui donner un `id_forma` unique.
- **Ajouter une catégorie :** créer son fichier, puis le déclarer dans `data/formations.js`.
- **Modifier les vignettes de l'accueil :** elles sont dans `data/accueilFormation.js`.

## Structure

```
index.html      page d'accueil
pages/          autres pages
css/            styles
js/
  main.js         accueil, catalogue, contact et pied de page
  detailForma.js  fiche d'une formation
  modal.js        fenêtre « Devenez partenaire »
data/           conseiller et formations
images/         visuels
```

## Limites connues

- Les formulaires n'envoient rien : il faut les relier à un service d'envoi.
- Les chemins sont absolus : le site doit être hébergé à la racine d'un domaine.
- Le titre « ANGLAIS A1-C2 » s'affiche sur toutes les fiches, car il est écrit en dur dans `js/detailForma.js`.
- La page Contact déborde sur mobile.

## Contenu et logos

Les coordonnées et les textes servent d'exemple. Les logos Qualiopi et Mon Compte Formation appartiennent à leurs propriétaires et ne doivent être conservés que par un organisme qui y a droit.

## Auteur

Louis Castel, [castel-studio.fr](https://www.castel-studio.fr)
