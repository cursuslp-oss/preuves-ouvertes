# Contribuer à Preuves Ouvertes

Merci de vouloir enrichir cette base de cas. Plus nous documentons, plus la preuve collective devient difficile à ignorer.

## Règles de contribution

### 1. Anonymisation stricte

- **Jamais** de nom, prénom, ville, profession identifiable
- Utiliser uniquement : genre, tranche d'âge, ancienneté des symptomes
- En cas de doute, retirer l'information

### 2. Marqueurs biologiques

- Toujours indiquer les **valeurs chiffrées** avant et après
- Préciser l'**unité** de mesure
- Indiquer le **seuil fonctionnel optimal** (pas les normes labo)
- Les seuils fonctionnels sont issus de la littérature en nutrithérapie et biologie fonctionnelle

### 3. Protocole

- Lister les **molécules et dosages** sans noms de marque
- Inclure les ajustements alimentaires significatifs
- Le protocole doit être **reproductible** par n'importe quel praticien formé

### 4. Résultat clinique

- Décrire l'**évolution concrète** (pas des pourcentages abstraits)
- Ce qui a changé dans le quotidien de la personne
- Inclure la **temporalité** (à quel moment les améliorations sont apparues)

## Comment soumettre un cas

### Via Pull Request (recommandé)

1. Fork ce repo
2. Ajoute ton cas dans le tableau `CASES` du fichier `index.html`
3. Respecte le format JSON existant
4. Soumets une Pull Request avec une description courte du cas

### Via Issue

Si tu n'es pas à l'aise avec Git, ouvre une Issue avec ton cas au format suivant :

```
Profil : [genre, âge]
Durée de suivi : [durée]
Motif : [plainte principale]
Diagnostic conventionnel : [ce qui a été dit]

Marqueurs :
- [Nom] : [avant] → [après] [unité] (optimal : [seuil])

Protocole :
- [Molécule dosage/j]

Résultat :
[Description de l'évolution clinique]
```

## Code de conduite

- Pas de cas inventés. Chaque cas doit correspondre à un accompagnement réel.
- Pas de noms de marque dans les protocoles.
- Pas de promotion personnelle dans les fiches de cas.
- Respect de l'anonymisation à 100%.

## Questions ?

Ouvre une Issue sur ce repo.
