# Vue d’ensemble de l’API et des bridges

Trouver rapidement le contrat API réel et les paramètres utilisables.

**Public concerné :** Développeur et utilisateur intermédiaire/avancé.

> **Prérequis**
>
> Connaître les commandes de base de Mímir.

La table publique est enregistrée dans
`src/scriptings/Lua/luaScripting/LuaScripting.cpp`. Les implémentations sont
réparties dans les autres `LuaScripting*.cpp` du même répertoire.

Le contrat système commun (noms globaux et alias, partagé entre langages de
scripting) est défini dans [ScriptingContext.hpp](https://github.com/brit45/mimir-framework/blob/develop/src/scriptings/ScriptingContext.hpp).
JavaScript, Rust et C# réutilisent les callbacks natifs enregistrés. La
composition objet `Mimir.nn` est propre au bridge JavaScript.

La specification officielle du contrat de scripting est ici: [docs/03-API-Reference/00-Scripting-Contract.md](API-Reference-00-Scripting-Contract).

Pour utiliser directement le moteur dans un programme C++, consultez
[la bibliothèque et son intégration CMake](Getting-Started-07-Library).
Le package `Mimir` expose la cible `Mimir::Core` et les en-têtes natifs, dont
`Model.hpp` et les sous-modules de sérialisation.

## Modules principaux

- `Mimir.Model` : création par registre, configuration ou graphe validé, allocation, initialisation, forward/backward et entraînement
- `Mimir.Architectures` : liste et config par défaut des architectures (+ `info`, `dtypes`)
- `Mimir.Serialization` : checkpoints, ONNX, imports externes et export d’architecture MPK
- `Mimir.Tokenizer` : tokenize/detokenize, BPE
- `Mimir.Dataset` : chargement et itération (selon scripts)
- `Mimir.Database` : builder de chargement avec cache
- `Mimir.IO` : lecture d'images (RGB u8)
- `Mimir.Layers` : inspection du graphe courant par type
- `Mimir.Memory`, `Guard`, `MemoryGuard`, `Allocator` : gestion mémoire
- `Mimir.Htop`, `Mimir.Viz` : monitoring
- `Mimir.Distributed` : initialisation MPI, rang, taille et synchronisation
- `Mimir.Benchmark` : horloge monotone pour mesurer les durées
- Environnement : variables `MIMIR_*` runtime/bridge

Pages de référence associées :

| Sujet | Référence |
| --- | --- |
| Modèles et registre | [`Model`](API-Reference-10-Model), [`Architectures`](API-Reference-11-Architectures) |
| Données et texte | [`Dataset`](API-Reference-13-Dataset), [`Tokenizer`](API-Reference-12-Tokenizer), [`IO`](API-Reference-21-IO) |
| Mémoire et observation | [Mémoire](API-Reference-14-Memory), [Viz et Htop](API-Reference-15-Viz-Htop) |
| Artefacts | [Formats et cycle](API-Reference-02-Serialization), [options et imports](API-Reference-16-Serialization) |
| Inspection des couches | [`Layers`](API-Reference-18-Layers-Module) |
| Conventions | [Variables globales](API-Reference-19-Globals), [environnement](API-Reference-22-Environment-Variables) |
| Bridges | [JavaScript](API-Reference-21-JavaScript-API), [Rust](API-Reference-23-Rust-API), [C#](API-Reference-24-CSharp-API) |
| Composition JS | [Tutoriel `nn.Module`, gradients et MPK](Tuto-18-Tuto-Architecture-JavaScript) |
| Moteur C++ | [Correspondance des callbacks](API-Reference-20-Lua-API-Cpp-Mapping), [Doctypes](Doctypes-00-INDEX) |

## Convention d’arguments

La plupart des API retournent soit :

- `true/false` + message d’erreur
- ou une table Lua + erreur

Les exemples de scripts dans `scripts/` restent les meilleurs “tests vivants” de l’API.

Ces conventions de retour sont celles de Lua. Les bridges externes convertissent
les erreurs selon leur contrat : exceptions JS/C# ou `Err` en Rust. Un accès
aux retours natifs bruts reste disponible dans chaque bridge.

## Étapes suivantes

- [Index de la documentation](Home)
- [Page suivante : Scripting Contract](API-Reference-00-Scripting-Contract)
