# Détection de célébrités en Java

Exercice Java qui identifie les célébrités dans un réseau d’invités. Une célébrité doit être connue de tous les autres invités et ne connaître que des célébrités.

## Fonctionnement

1. `findKnownByEveryone()` retient les invités que tous les autres connaissent.
2. `filteringCelebrities()` élimine les candidats qui connaissent des invités hors de cette liste. Le filtrage se répète jusqu’à ce que la liste se stabilise.
3. `main()` affiche les noms retenus à partir d’un exemple défini dans [Main.java](src/fr/ex/java/Main.java).

## Utilisation

Avec un JDK, depuis la racine :

```bash
javac -encoding UTF-8 -d out src/fr/ex/java/Main.java
java -cp out fr.ex.java.Main
```

Le programme utilise la bibliothèque standard Java. Aucune saisie ni dépendance externe n’est nécessaire.
