# Parcours complet du framework

Apprendre le framework de bout en bout avec un chemin guide qui couvre la compilation, les donnees, les modeles, l'entrainement, l'inference, les checkpoints, le scripting, le runtime et l'extension du code.

**Public concerné :** - Debutants qui veulent une vue d'ensemble concrete.
- Utilisateurs intermediaires qui veulent passer d'un test simple a un workflow complet.
- Contributeurs qui veulent comprendre ou se situe chaque piece du framework.

> **Prérequis**
>
> 1. Compiler Mimir.
> 2. Verifier le smoketest.
> 3. Ouvrir les pages de reference si besoin:
> - [docs/00-Framework-Philosophy.md](Framework-Philosophy)
> - [docs/01-Getting-Started/00-GET-STARTED.md](Getting-Started-00-GET-STARTED)
> - [docs/02-User-Guide/01-Core-Concepts.md](User-Guide-01-Core-Concepts)

## Vue d'ensemble

![Vue d'ensemble du framework](graphs/00_framework_overview.svg)

![Architecture en couches](graphs/01_layered_architecture.svg)

## Parcours recommande

### 1. Demarrage et philosophie

Commence par poser le cadre technique.

1. Lire [docs/00-Framework-Philosophy.md](Framework-Philosophy).
2. Lire [docs/01-Getting-Started/00-GET-STARTED.md](Getting-Started-00-GET-STARTED).
3. Suivre [docs/01-Getting-Started/01-Quick-Start.md](Getting-Started-01-Quick-Start).
4. Lancer [docs/01-Getting-Started/05-Smoketest.md](Getting-Started-05-Smoketest).

### 2. Donnees et modalites

Apprends comment Mimir voit un dataset et comment il relie texte, image, audio et video.

1. Lire [docs/02-User-Guide/03-Data.md](User-Guide-03-Data).
2. Lire [docs/03-API-Reference/13-Dataset.md](API-Reference-13-Dataset).
3. Lire [docs/02-User-Guide/09-Memory.md](User-Guide-09-Memory) pour le comportement mémoire et les évictions.
4. Ne charger des données qu'après avoir vérifié le format attendu par le
   script choisi. `Mimir.Dataset.get` expose principalement des chemins et des
   métadonnées ; il ne constitue pas un décodeur multimédia générique.

### 3. Cycle de vie d'un modele

Comprenez le chemin moderne : `create` construit le graphe, `build` est un
no-op de compatibilité, puis `allocate`, `init`, `forward` et `backward`
exécutent le cycle du modèle.

1. Lire [docs/02-User-Guide/02-Model-Lifecycle.md](User-Guide-02-Model-Lifecycle).
2. Lire [docs/03-API-Reference/01-Layers.md](API-Reference-01-Layers).
3. Lire [docs/03-API-Reference/11-Architectures.md](API-Reference-11-Architectures).
4. Lire [docs/03-API-Reference/20-Lua-API-Cpp-Mapping.md](API-Reference-20-Lua-API-Cpp-Mapping).

### 4. Entrainement et inference

Passe du build au run reproductible.

1. Lire [docs/02-User-Guide/04-Training.md](User-Guide-04-Training).
2. Lire [docs/02-User-Guide/05-Inference.md](User-Guide-05-Inference).
3. Lire [docs/02-User-Guide/08-Checkpoints.md](User-Guide-08-Checkpoints).
4. Commencer par le tutoriel sans dataset
   [du registre au checkpoint](Tuto-08-Tuto-Registre-Pipeline-Checkpoint).
5. Effectuer un entraînement seulement avec un script, un format de données et
   une loss compatibles avec l'architecture.

### 5. Scripting et automatisation

Utilise Lua pour piloter le framework sans toucher au C++.

1. Lire [docs/02-User-Guide/06-Lua-Scripting.md](User-Guide-06-Lua-Scripting).
2. Lire [docs/02-User-Guide/08-Config-Driven-Scripting.md](User-Guide-08-Config-Driven-Scripting).
3. Tester un template dans [docs/08-Tuto/03-Tuto-Coder-Script.md](Tuto-03-Tuto-Coder-Script).

### 6. Runtime, memoire et performance

Apprends ou le framework peut echouer ou ralentir.

1. Lire [docs/04-Architecture-Internals/01-Engine-Overview.md](Architecture-Internals-01-Engine-Overview).
2. Lire [docs/04-Architecture-Internals/02-Memory.md](Architecture-Internals-02-Memory).
3. Lire [docs/04-Architecture-Internals/03-Hardware-Backends.md](Architecture-Internals-03-Hardware-Backends).
4. Lire [docs/05-Advanced/01-Performance.md](Advanced-01-Performance) et [docs/05-Advanced/02-Debugging.md](Advanced-02-Debugging).

### 7. Extension du framework

Quand il manque une piece, vous devez savoir la brancher proprement.

1. Ajouter un modele avec [docs/08-Tuto/02-Tuto-Ajouter-Modele.md](Tuto-02-Tuto-Ajouter-Modele).
2. Modifier un runtime avec [docs/08-Tuto/04-Tuto-Modifier-Ou-Ajouter-Runtime.md](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime).
3. Ajouter une OP avec [docs/08-Tuto/05-Tuto-Ajouter-Op.md](Tuto-05-Tuto-Ajouter-Op).
4. Lire [docs/06-Contributing/03-Extending-Models-Runtimes-And-Features.md](Contributing-03-Extending-Models-Runtimes-And-Features).

## Atelier pratique

Suivez cette séquence sans dataset pour couvrir les blocs vérifiables :

1. Compilez le projet.
2. Lancez le smoketest.
3. Inspectez `basic_mlp` dans le registre.
4. Construisez-le avec `template_pipeline_args.lua`.
5. Sauvegardez un checkpoint.
6. Analysez ce checkpoint.
7. Exécutez les tests registre et sérialisation.
8. Lisez la section runtime si la mémoire ou la performance ne correspond pas
   aux attentes.

## Mini repere visuel

![Carte des composants](graphs/02_component_map.svg)

## En cas de blocage

- Si le probleme est conceptuel, reviens a la philosophie et au cycle de vie.
- Si le probleme est runtime, regarde la memoire, les backends et le debugging.
- Si le probleme est d'extension, passe par la couche contrib et les tutos pratiques.

## Suite logique

- Parcours numerote: [docs/08-Tuto/01-Cours-Framework-3-Etapes.md](Tuto-01-Cours-Framework-3-Etapes)
- Tuto modele: [docs/08-Tuto/02-Tuto-Ajouter-Modele.md](Tuto-02-Tuto-Ajouter-Modele)
- Tuto scripting: [docs/08-Tuto/03-Tuto-Coder-Script.md](Tuto-03-Tuto-Coder-Script)
- Tuto runtime: [docs/08-Tuto/04-Tuto-Modifier-Ou-Ajouter-Runtime.md](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime)
- Tuto op: [docs/08-Tuto/05-Tuto-Ajouter-Op.md](Tuto-05-Tuto-Ajouter-Op)

## Étapes suivantes

- [Page précédente : Tuto - Ajouter une OPs](Tuto-05-Tuto-Ajouter-Op)
- [Index de la documentation](Home)
- [Page suivante : Tutoriel : valider VAEConv sans dataset](Tuto-07-Tuto-VAEConv-Sans-Dataset)
