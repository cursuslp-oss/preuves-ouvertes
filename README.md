# Preuves Ouvertes

Base de données ouverte de cas documentés en biologie fonctionnelle.

> *"Toute vérité passe par trois étapes. D'abord elle est ridiculisée. Ensuite elle est violemment combattue. Enfin, elle est acceptée comme une évidence."* — Arthur Schopenhauer

## Le problème

Personne ne finance d'essais cliniques sur ce qui n'est pas brevetable. Des résultats concrets, mesurables, reproductibles mettent des décennies à être intégrés dans les protocoles officiels. Ce n'est pas par ignorance. C'est parce que le système fonctionne au rythme de ceux qui le financent.

Semmelweis a prouvé que se laver les mains sauvait des vies en 1847. Il a été interné. James Lind a guéri le scorbut avec du jus de citron en 1747 : 48 ans avant que la Royal Navy adopte la pratique. Barry Marshall a bu une culture de H. pylori pour prouver l'origine des ulcères en 1984 : Nobel 20 ans plus tard.

## La solution

Documenter publiquement ce que le système ne regarde pas. Chaque cas est :
- **Anonymisé** : aucun nom, aucune ville, aucune donnée identifiante
- **Standardisé** : même format pour tous les cas, comparaison possible
- **Vérifiable** : marqueurs biologiques chiffrés, avant et après
- **Reproductible** : protocoles détaillés, molécules et dosages

## Comment utiliser ce projet

### Option 1 : Fork et déploie ta propre base

1. Clique sur **Fork** en haut de cette page
2. Ouvre `index.html` et cherche le tableau `CASES`
3. Remplace les cas d'exemple par tes propres cas anonymisés
4. Déploie gratuitement sur [Netlify](https://netlify.com), [Vercel](https://vercel.com), ou [GitHub Pages](https://pages.github.com)

### Option 2 : Contribue au repo principal

1. Fork le projet
2. Ajoute ton cas au format JSON (voir ci-dessous)
3. Soumets une Pull Request

### Format d'un cas

```javascript
{
  id: "PO-XXX",
  profile: "Genre, âge",
  duration: "Durée du suivi",
  complaint: "Motif de consultation principal",
  conventional: "Diagnostic conventionnel reçu",
  markers: [
    {
      name: "Nom du marqueur",
      before: "Valeur initiale",
      after: "Valeur après protocole",
      unit: "Unité",
      ref: "Seuil fonctionnel optimal (pas la norme labo)"
    }
  ],
  protocol: ["Molécule dosage/j", "Ajustement alimentaire"],
  outcome: "Evolution clinique concrète observée"
}
```

## Important

- Les seuils indiqués sont des **seuils fonctionnels optimaux** issus de la littérature en nutrithérapie et biologie fonctionnelle. Ils diffèrent des valeurs de référence des laboratoires d'analyses.
- Cette base **ne constitue pas un avis médical**. Chaque situation est individuelle.
- Les cas sont anonymisés. Aucune information ne permet d'identifier un patient.

## Licence

MIT — Libre d'utilisation, de modification et de redistribution.

## Crédits

Projet initié par [Mathieu Magnoac](https://www.biocursus.com), praticien en biologie fonctionnelle.
