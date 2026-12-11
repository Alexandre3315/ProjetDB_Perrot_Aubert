# Plateforme CTF - Projet XTI107

## 1. Présentation du projet
Les participants des CTF sont soit joueurs, soit organisateurs. Les joueurs se regroupent en équipes de 1 à 5 membres. Les organisateurs créent des événements, qui proposent chacun plusieurs épreuves. Une équipe s'inscrit à un événement, puis ses joueurs soumettent des flags pour valider les épreuves. Une équipe peut débloquer des indices, ce qui lui coûte des points. Un organisateur peut aussi disqualifier une équipe. Le score d'une équipe est la somme des points des épreuves validées, moins le coût des indices débloqués.

## 2. Modélisation conceptuelle (MCD)

### 2.1 Capture du Looping
![](screenmdtplooping.png)   

### 2.2 Choix de modélisation

#### Domaine en entité plutôt qu'en attribut de EPREUVE.

Utiliser une entité DOMAINE plutôt qu'un simple attribut permet d'éviter de répéter le nom du domaine dans chaque épreuve. Le nom est unique, donc il sert d'identifiant. On peut aussi ajouter un nouveau domaine sans modifier les épreuves.

#### Role en attribut plutôt qu'une spécialisation JOUEUR / ORGANISATEUR.

Garder un attribut role évite de créer deux entités ou une spécialisation et simplifie le passage en tables. En revanche, on perd certaines contraintes dans le MCD par exemple qu'un créateur d'équipe soit forcément un joueur

#### S'INSCRIT en association avec attributs plutôt qu'en entité.

Utiliser une association entre EQUIPE et EVENEMENT permet de représenter directement le lien « une équipe s'inscrit à un événement ». Le couple (équipe, événement) suffit à identifier une inscription. La date d'inscription, la date de disqualification et le motif dépendent de ce couple, donc ils ont leur place dans l'association.

