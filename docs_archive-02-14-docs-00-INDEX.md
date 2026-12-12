# 📚 Mímir Framework - Documentation Complète

> Archive historique. Les mentions de double licence de cette page ne décrivent
> pas la licence actuelle. Consulter la [licence actuelle](https://github.com/brit45/mimir-framework/blob/develop/LICENSE)
> et la [notice du projet](https://github.com/brit45/mimir-framework/blob/develop/COPYRIGHT).

**Version:** 2.3.0  
**Licence:** GPL-2.0 (Open Source) / Commercial (avec licence)  
**Date:** Décembre 2025

Bienvenue dans la documentation complète du **Mímir Framework**, un framework de deep learning moderne, optimisé pour CPU, écrit en C++17 avec une API Lua intuitive.

---

## ⚡ NOUVEAU: Sérialisation Moderne v2.3

Le framework dispose maintenant d'un **système de sérialisation complet** avec 3 formats :

- 💾 **[SafeTensors](docs_archive-02-14-docs-API-Reference-SAVE_LOAD#1-safetensors-production-)** - Format production compatible HuggingFace
- 🔍 **[RawFolder](docs_archive-02-14-docs-API-Reference-SAVE_LOAD#2-rawfolder-debug--development-)** - Format debug avec checksums SHA256
- 📊 **[DebugJson](docs_archive-02-14-docs-API-Reference-SAVE_LOAD#3-debugjson-inspection-)** - Dump JSON avec statistiques
- 🧹 **[Legacy Cleanup](docs_archive-02-14-docs-Archives-LEGACY_CLEANUP_COMPLETE)** - Suppression code legacy (v2.3)
- 📖 **[Guide Complet](docs_archive-02-14-docs-API-Reference-SAVE_LOAD)** - Documentation sérialisation
- 🚀 **[API Lua v2.3](docs_archive-02-14-docs-API-Reference-API_LUA_UPDATE_v2.3.0)** - Nouvelle API Mimir.Serialization
- ✅ **[Validation API](docs_archive-02-14-docs-API-Reference-SERIALIZATION_API_VALIDATED)** - Tests et validation


---

## ⚡ Système Unifié des Layers v2.1

Le framework a été complètement refactorisé avec un **nouveau système unifié de layers** :

- 🎯 **[Vue d'Ensemble](docs_archive-02-14-docs-Archives-MISSION_COMPLETE)** - Mission "nettoyage" accomplie
- 📋 **[Détails Techniques](docs_archive-02-14-docs-Archives-REFONTE_COMPLETE)** - Architecture unifiée
- 📚 **[Référence des Layers](docs_archive-02-14-docs-API-Reference-LAYERS_REFERENCE)** - 67 layers supportés
- 🔧 **[Guide Développeur](docs_archive-02-14-docs-Contributing-HOWTO_ADD_LAYER)** - Ajouter un nouveau layer
- ⚡ **[Performance](docs_archive-02-14-docs-Advanced-PERFORMANCE)** - Optimisations et benchmarks

**Bénéfices :** Dispatch 10-40x plus rapide, AVX2, OpenMP, type-safe, maintenable.

---

## 🎯 Navigation Rapide

### Pour Débuter (5-30 minutes)

- 🚀 **[Démarrage Rapide](docs_archive-02-14-docs-Getting-Started-01-Quick-Start)** - Premier modèle en 5 minutes
- 📦 **[Installation](docs_archive-02-14-docs-Getting-Started-02-Installation)** - Guide d'installation complet
- 🛠️ **[Configuration IDE](docs_archive-02-14-docs-Getting-Started-03-IDE-Setup)** - VSCode, CLion, Vim
- ❓ **[Pourquoi CPU-only?](docs_archive-02-14-docs-Getting-Started-04-Why-CPU-Only)** - Philosophie du framework
- 🏗️ **[Instructions de Build](docs_archive-02-14-docs-Getting-Started-05-Build-Instructions)** - Compilation détaillée
- 🔧 **[Rebuild et Tests](docs_archive-02-14-docs-Getting-Started-06-Rebuild-And-Test)** - Recompilation et validation
- 🧩 **[Lua Scripting](docs_archive-02-14-docs-Getting-Started-07-Lua-Scripting)** - Écrire et exécuter des scripts
- 📖 **[Guide de Démarrage](docs_archive-02-14-docs-Getting-Started-START_HERE)** - Introduction complète

### Guide Utilisateur (1-3 heures)

- 📖 **[Concepts Fondamentaux](docs_archive-02-14-docs-User-Guide-01-Core-Concepts)** - Architecture et concepts clés
- 🤖 **[Création de Modèles](docs_archive-02-14-docs-User-Guide-02-Model-Creation)** - Créer et configurer des modèles
- 🎨 **[Architectures Pré-définies](docs_archive-02-14-docs-User-Guide-03-Predefined-Architectures)** - UNet, VAE, Transformer, etc.
- 🔤 **[Tokenization](docs_archive-02-14-docs-User-Guide-04-Tokenization)** - Gestion du vocabulaire et BPE
- 💾 **[Gestion des Données](docs_archive-02-14-docs-User-Guide-05-Data-Management)** - Datasets et préparation
- 🏋️ **[Entraînement](docs_archive-02-14-docs-User-Guide-06-Training)** - Boucles d'entraînement et optimisation
- 🔮 **[Inférence](docs_archive-02-14-docs-User-Guide-07-Inference)** - Génération et prédiction
- 💾 **[Sauvegarde/Chargement](docs_archive-02-14-docs-User-Guide-08-Save-Load)** - Checkpoints et persistence
- 📊 **[Monitoring](docs_archive-02-14-docs-User-Guide-09-Monitoring)** - Htop et visualisation
- 🛡️ **[Bonnes Pratiques Mémoire](docs_archive-02-14-docs-User-Guide-10-Memory-Best-Practices)** - Gestion sécurisée de la RAM
- ⚙️ **[Runtime en pratique](docs_archive-02-14-docs-User-Guide-11-Runtime-In-Practice)** - Démarrage, args Lua, mémoire, perf

### Référence API (consultation)

- 📘 **[API Complète](docs_archive-02-14-docs-API-Reference-00-API-Complete)** - Documentation complète (117 fonctions)
- 🚀 **[Référence Rapide](docs_archive-02-14-docs-API-Reference-01-API-Quick-Reference)** - Guide rapide par module
- 🌐 **[Serveur REST/WebSocket](docs_archive-02-14-docs-API-Reference-01-API-Quick-Reference#serveur-rest--websocket-lua)** - Pilotage JSON + auth/TLS
- 📚 **[Référence Layers](docs_archive-02-14-docs-API-Reference-LAYERS_REFERENCE)** - 67 layers supportés
- 💾 **[Guide Sérialisation](docs_archive-02-14-docs-API-Reference-SAVE_LOAD)** - SafeTensors, RawFolder, DebugJson
- 🔗 **[Support Multi-Input](docs_archive-02-14-docs-API-Reference-MULTI_INPUT_SUPPORT)** - Entrées multiples pour modèles
- 🚀 **[API Lua v2.3](docs_archive-02-14-docs-API-Reference-API_LUA_UPDATE_v2.3.0)** - Mimir.Serialization API
- ✅ **[Validation Sérialisation](docs_archive-02-14-docs-API-Reference-SERIALIZATION_API_VALIDATED)** - Tests complets

**Modules disponibles (API Lua):**

- `Mimir.Model` / alias global `model` - Gestion du modèle (create/allocate/init/forward/backward/train)
- `Mimir.Architectures` / alias global `architectures` - Helpers de registre (`available`, `default_config`)
- `Mimir.Layers` - Ajout et inspection de couches
- `Mimir.Tokenizer` / alias global `tokenizer` - Tokenization
- `Mimir.Dataset` / alias global `dataset` - Chargement/accès dataset
- `Mimir.Memory` - Gestion mémoire avancée
- `Mimir.Guard` et `Mimir.Checkpoint` - Legacy (compat)
- `Mimir.MemoryGuard` / alias global `MemoryGuard` - Limites RAM et monitoring
- `Mimir.Allocator` / alias global `Allocator` - Configuration allocateur
- `Mimir.Htop` / alias global `htop` - Monitoring terminal
- `Mimir.Viz` / alias global `viz` - Visualisation (SFML)
- `Mimir.Serialization` - Sérialisation moderne (save/load/detect_format/save_enhanced_debug)
- Globales : `log()`, `read_json()`, `write_json()`

**Note:** la source de vérité de l'API exportée est `src/LuaScripting.cpp`.

### Architecture et Internals (avancé)

- 🏛️ **[Architecture Système](docs_archive-02-14-docs-Architecture-Internals-01-System-Architecture)** - Vue d'ensemble système
- ⚙️ **[Runtime Engine](docs_archive-02-14-docs-Architecture-Internals-02-Runtime-Engine)** - Moteur d'exécution interne
- 📊 **[Spécifications Techniques](docs_archive-02-14-docs-Architecture-Internals-03-Technical-Specifications)** - Détails techniques
- 💾 **[Gestion Mémoire](docs_archive-02-14-docs-Architecture-Internals-04-Memory-Management)** - Système de gestion RAM 10GB
- 🧵 **[Threading et Compute](docs_archive-02-14-docs-Architecture-Internals-05-Threading-And-Compute)** - Multithreading et GPU
- 🛡️ **[Correctifs Sécurité Mémoire](docs_archive-02-14-docs-Architecture-Internals-06-Memory-Safety-Fixes)** - Fixes OOM
- ⚡ **[Optimisations Hardware](docs_archive-02-14-docs-Architecture-Internals-07-Hardware-Optimizations)** - AVX2, FMA, SIMD
- 🧮 **[Système de Tenseurs](docs_archive-02-14-docs-Architecture-Internals-08-Tensor-System)** - Refactoring tenseurs
- 🔌 **[Mises à Jour API](docs_archive-02-14-docs-Architecture-Internals-09-API-Updates)** - Évolution de l'API
- 🌊 **[Modèle Flux](docs_archive-02-14-docs-Architecture-Internals-10-Flux-Model)** - Historique (obsolète v2.3)
- 🌊 **[Implémentation Flux](docs_archive-02-14-docs-Architecture-Internals-10-Flux-Implementation)** - Historique (obsolète v2.3)
- 📊 **[Couverture Opérations](docs_archive-02-14-docs-Architecture-Internals-OP_COVERAGE)** - Liste complète des opérations
- 💾 **[Sérialisation Complète](docs_archive-02-14-docs-Architecture-Internals-SERIALIZATION_COMPLETE)** - Implémentation système
- 🔧 **[État Technique](docs_archive-02-14-docs-Architecture-Internals-TECHNICAL_STATUS)** - Status v2.3.0

### Sujets Avancés

- 🚀 **[API Pipeline](docs_archive-02-14-docs-Advanced-01-Pipeline-API)** - Pipelines haut niveau
- 🔄 **[Pipeline Complet](docs_archive-02-14-docs-Advanced-02-Pipeline-Complete)** - Workflow complet
- 🏋️ **[Training Complet](docs_archive-02-14-docs-Advanced-03-Training-Complete)** - Entraînement avancé
- 🧩 **[Opérations Layers](docs_archive-02-14-docs-Advanced-04-Layer-Operations)** - Couches personnalisées
- 🏗️ **[Architectures Modèles](docs_archive-02-14-docs-Advanced-05-Model-Architectures)** - Architectures avancées
- 🧱 **[Memory Blocking](docs_archive-02-14-docs-Advanced-06-Memory-Blocking)** - Système de blocking mémoire
- 🌿 **[Branch Operations](docs_archive-02-14-docs-Advanced-07-Branch-Operations)** - Opérations de branches
- 🌳 **[Branch System](docs_archive-02-14-docs-Advanced-08-Branch-System)** - Système de branches
- ⚡ **[Layer Fusion](docs_archive-02-14-docs-Advanced-09-Layer-Fusion)** - Fusion de couches
- 🔲 **[Conv2D Completion](docs_archive-02-14-docs-Advanced-10-Conv2D-Completion)** - Convolution 2D complète
- 🔳 **[Conv2D Improvements](docs_archive-02-14-docs-Advanced-11-Conv2D-Improvements)** - Améliorations Conv2D
- 🔄 **[Migration Strict Mode](docs_archive-02-14-docs-Advanced-MIGRATION_STRICT_MODE)** - Migration v2.1 strict
- ⚡ **[Performance](docs_archive-02-14-docs-Advanced-PERFORMANCE)** - Optimisations et benchmarks
- 📊 **[Migration Benchmarks](docs_archive-02-14-docs-Advanced-BENCHMARKS_MIGRATION)** - Migration benchmarks v2.3

### Contribution

- 🤝 **[Guide de Contribution](docs_archive-02-14-docs-Contributing-01-Contributing-Guide)** - Comment contribuer
- 📝 **[Template Pull Request](docs_archive-02-14-docs-Contributing-02-Pull-Request-Template)** - Modèle de PR
- 🔄 **[Guide de Migration](docs_archive-02-14-docs-Contributing-03-Migration-Guide)** - Migration entre versions
- 📚 **[Guide Documentation](docs_archive-02-14-docs-Contributing-04-Documentation-Guide)** - Standards de documentation
- 🗺️ **[Roadmap](docs_archive-02-14-docs-Contributing-05-Roadmap)** - Évolution future
- 🔄 **[Mises à Jour Documentation](docs_archive-02-14-docs-Contributing-06-Documentation-Updates)** - Changelog docs
- 📜 **[Mises à Jour Scripts](docs_archive-02-14-docs-Contributing-07-Scripts-Updates)** - Changelog scripts
- 🔧 **[Ajouter un Layer](docs_archive-02-14-docs-Contributing-HOWTO_ADD_LAYER)** - Guide développeur layers

### Archives et Historique

- 📦 **[Archives/](https://github.com/brit45/mimir-framework/tree/develop/docs/docs_archive/2026-02-14/docs/Archives)** - Documents historiques et rapports
- 🎯 **[Mission Complete](docs_archive-02-14-docs-Archives-MISSION_COMPLETE)** - Refonte système layers v2.1
- 📋 **[Refonte Complete](docs_archive-02-14-docs-Archives-REFONTE_COMPLETE)** - Détails refonte
- 🧹 **[Legacy Cleanup](docs_archive-02-14-docs-Archives-LEGACY_CLEANUP_COMPLETE)** - Nettoyage code v2.3
- 📝 **[Release Notes 2.1.0](docs_archive-02-14-docs-Archives-RELEASE_NOTES_2.1.0)** - Notes de version
- 📊 **[Documentation Update](docs_archive-02-14-docs-Archives-DOCUMENTATION_UPDATE_v2.3.0)** - Mise à jour docs v2.3

---

## 📊 Statistiques du Framework

| Métrique | Valeur |
| -------- | ------ |
| **Version** | 2.3.0 |
| **Lignes de code C++** | ~15,000 |
| **Fichiers source** | 30 |
| **Fonctions API Lua** | 117 (100% synchronisées) |
| **Modules API** | 14 (+ Mimir.Serialization) |
| **Layers supportés** | 67 |
| **Architectures pré-définies** | 9 |
| **Formats sérialisation** | 3 (SafeTensors, RawFolder, DebugJson) |
| **Optimisations SIMD** | AVX2, FMA, F16C, BMI2 |
| **Licence** | GPL-2.0 / Commercial |

---

## 🎯 Philosophie du Framework

**Mímir est volontairement CPU-only.** Pas de CUDA, pas de ROCm, juste des CPU modernes.

### Pourquoi CPU-only?

- 💰 **Accessibilité** : Pas besoin de GPU à 1000€+
- 🌍 **Universalité** : Fonctionne partout (laptop, serveur, edge)
- 🔧 **Simplicité** : Pas de drivers complexes
- ⚡ **Performance** : Optimisations SIMD exploitent le CPU au max
- 🎯 **Mission** : Démocratiser l'IA sans barrière financière

### Points Forts

✅ **Performance CPU maximale** - AVX2/FMA exploitent chaque cycle  
✅ **API Lua intuitive** - Prototypage rapide sans recompilation  
✅ **11 architectures intégrées** - `basic_mlp`, `t2i_autoencoder`, `transformer`, `vit`, `vae`, `resnet`, `unet`, `mobilenet`, `vgg16`, `vgg19`, `diffusion`  
✅ **Gestion mémoire avancée** - Compression LZ4, offload, allocation dynamique  
✅ **Monitoring intégré** - Htop terminal + visualisation SFML  
✅ **Open Source** - GPL-2.0, communauté active

---

## 🚀 Démarrage Ultra-Rapide (2 minutes)

```bash
# 1. Installer
git clone https://github.com/your-repo/mimir-framework
cd mimir-framework
./build.sh

# 2. Premier modèle
cat > hello_mimir.lua << 'EOF'
-- Créer un petit transformer
local cfg, err = Mimir.Architectures.default_config("transformer")
if not cfg then error(err) end

cfg.vocab_size = 1000
cfg.d_model = 128
cfg.num_layers = 2
cfg.num_heads = 4
cfg.max_seq_len = 64

local ok, create_err = Mimir.Model.create("transformer", cfg)
if not ok then error(create_err) end

local ok_alloc, num_params = Mimir.Model.allocate_params()
if not ok_alloc then error("allocate_params failed") end
Mimir.Model.init_weights("xavier", 1234)
print("✅ Modèle créé avec", num_params, "paramètres!")
EOF

# 3. Exécuter
./bin/mimir --lua hello_mimir.lua
```

**Résultat** : Modèle transformer créé et prêt en moins de 30 secondes! 🎉

---

## 📚 Organisation de la Documentation

### Niveau 1️⃣ : Getting Started (Débutant)

**Durée** : 5-30 minutes  
**Public** : Nouveaux utilisateurs, découverte  
**Objectif** : Installer et créer son premier modèle

### Niveau 2️⃣ : User Guide (Intermédiaire)

**Durée** : 1-3 heures  
**Public** : Utilisateurs réguliers  
**Objectif** : Maîtriser toutes les fonctionnalités

### Niveau 3️⃣ : API Reference (Consultation)

**Durée** : Variable  
**Public** : Développeurs actifs  
**Objectif** : Référence complète de l'API

### Niveau 4️⃣ : Architecture & Internals (Expert)

**Durée** : 3-10 heures  
**Public** : Contributors, experts  
**Objectif** : Comprendre l'implémentation interne

### Niveau 5️⃣ : Advanced Topics (Expert+)

**Durée** : Variable  
**Public** : Power users, optimisation  
**Objectif** : Maîtrise complète et personnalisation

### Niveau 6️⃣ : Contributing (Contributeur)

**Durée** : 1-2 heures  
**Public** : Contributeurs potentiels  
**Objectif** : Standards et processus de contribution

---

## 🔍 Comment Utiliser Cette Documentation

### Je débute complètement

1. Lire [Démarrage Rapide](docs_archive-02-14-docs-Getting-Started-01-Quick-Start)
2. Suivre [Installation](docs_archive-02-14-docs-Getting-Started-02-Installation)
3. Configurer votre [IDE](docs_archive-02-14-docs-Getting-Started-03-IDE-Setup)
4. Consulter [Pourquoi CPU-only?](docs_archive-02-14-docs-Getting-Started-04-Why-CPU-Only) pour comprendre la philosophie

### Je veux créer un modèle spécifique

1. Parcourir [Architectures Prédéfinies](docs_archive-02-14-docs-User-Guide-03-Predefined-Architectures)
2. Lire [Création de Modèles](docs_archive-02-14-docs-User-Guide-02-Model-Creation)
3. Consulter [API Complète](docs_archive-02-14-docs-API-Reference-00-API-Complete)
4. Voir exemples dans `/scripts`

### Je veux optimiser les performances

1. Lire [API Pipeline](docs_archive-02-14-docs-Advanced-01-Pipeline-API)
2. Consulter [Hardware Optimizations](docs_archive-02-14-docs-Architecture-Internals-07-Hardware-Optimizations)
3. Voir [Memory Blocking](docs_archive-02-14-docs-Advanced-06-Memory-Blocking)

### Je veux comprendre l'interne

1. Lire [Architecture Système](docs_archive-02-14-docs-Architecture-Internals-01-System-Architecture)
2. Étudier [Runtime Engine](docs_archive-02-14-docs-Architecture-Internals-02-Runtime-Engine)
3. Approfondir chaque composant dans Architecture-Internals/

### Je veux contribuer

1. Lire [Guide de Contribution](docs_archive-02-14-docs-Contributing-01-Contributing-Guide)
2. Suivre [Template Pull Request](docs_archive-02-14-docs-Contributing-02-Pull-Request-Template)
3. Consulter [Roadmap](docs_archive-02-14-docs-Contributing-05-Roadmap)

---

## 📖 Formats de Documentation

### Markdown (.md)

Tous les documents sont en Markdown pour faciliter la lecture sur GitHub et dans les IDEs.

### Code Samples

Tous les exemples de code sont testés et fonctionnels. Vous pouvez les copier-coller directement.

### Diagrammes

Les diagrammes sont en ASCII art pour une compatibilité maximale.

---

## 🆘 Support et Communauté

- 📧 **Email** : [support@mimir-framework.org](mailto:support@mimir-framework.org)
- 💬 **Discord** : [discord.gg/mimir](https://discord.gg/mimir)
- 🐛 **Issues** : [GitHub Issues](https://github.com/your-repo/mimir/issues)
- 📚 **Forum** : [forum.mimir-framework.org](https://forum.mimir-framework.org)

---

## 📝 Licence

Mímir Framework est sous **double licence** :

- **GPL-2.0** : Usage gratuit pour projets open source, éducation, recherche
- **Commercial** : Licence commerciale disponible pour usage propriétaire

Voir [LICENSE](https://github.com/brit45/mimir-framework/blob/develop/docs/docs_archive/2026-02-14/LICENSE) pour les détails complets.

---

## 🙏 Remerciements

Merci à tous les contributeurs et utilisateurs du Mímir Framework!

---

**© 2025 Mímir Framework - Documentation v2.0**  
*Généré automatiquement le 22 décembre 2025*
