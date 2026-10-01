# Tutoriels

Les tutoriels Mímir partent d'un résultat concret et expliquent progressivement
les mécanismes utilisés. Commencez par le parcours général si vous découvrez le
framework, puis choisissez un guide selon ce que vous souhaitez construire.

## Apprendre Mímir

- [Le framework en trois étapes](Tuto-01-Cours-Framework-3-Etapes) propose un
  parcours débutant, intermédiaire et avancé.
- [Parcours complet du framework](Tuto-06-Parcours-Complet-Framework) relie
  modèles, scripts, registre, runtimes et sérialisation.
- [Parcours par niveau](Getting-Started-06-Learning-Paths) aide à
  sélectionner les pages adaptées à votre expérience.

## Modèles et scripts

- [Ajouter un modèle](Tuto-02-Tuto-Ajouter-Modele)
- [Écrire un script Lua](Tuto-03-Tuto-Coder-Script)
- [Du registre au checkpoint](Tuto-08-Tuto-Registre-Pipeline-Checkpoint)
- [Créer et inspecter un package MPK](Tuto-09-Tuto-Creer-MPK)
- [Rendre un run reproductible avec JSON et `env`](User-Guide-08-Config-Driven-Scripting)
- [Valider VAEConv et son prior appris sans dataset](Tuto-07-Tuto-VAEConv-Sans-Dataset)

## Moteur et runtimes

- [Modifier ou ajouter un runtime](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime)
- [Ajouter une opération](Tuto-05-Tuto-Ajouter-Op)

> **Note**
> Les tutoriels VAEConv et registre/checkpoint n'utilisent aucun dataset. Les
> autres tutoriels indiquent leurs dépendances dans leurs prérequis.

## Avant de commencer

Compilez Mímir et validez le binaire :

```bash
./bin/mimir --help
./bin/mimir --lua scripts/tests/test_serialization_smoke.lua
```

Si cette commande échoue, revenez au
[guide d'installation](Getting-Started-02-Installation) ou au
[smoketest](Getting-Started-05-Smoketest).

## Étapes suivantes

Pour comprendre les API utilisées par les tutoriels, consultez la
[référence Lua](API-Reference-00-API-Overview). Pour modifier le code
C++, poursuivez avec le [guide développeur](Devs-00-INDEX).
