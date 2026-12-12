# 📚 Guide de la Documentation - Mímir Framework v2.0

**Navigation rapide vers toute la documentation du framework**

---

## 🎯 Démarrage Rapide

1. **[README.md](docs_archive-02-14-README)** - Commencez ici ! Vue d'ensemble complète du framework
2. **[docs/01-Getting-Started/01-Quick-Start.md](docs_archive-02-14-docs-Getting-Started-01-Quick-Start)** - Créez votre premier modèle en 5 minutes
3. **[docs/01-Getting-Started/02-Installation.md](docs_archive-02-14-docs-Getting-Started-02-Installation)** - Guide d'installation détaillé

## 📖 Documentation Complète

### Index et Navigation
- **[docs/00-INDEX.md](docs_archive-02-14-docs-00-INDEX)** - Index complet de toute la documentation (recommandé)
- **README principal**: [README.md](docs_archive-02-14-README)

### API et Référence
- **[docs/03-API-Reference/00-API-Complete.md](docs_archive-02-14-docs-API-Reference-00-API-Complete)** - Référence complète de l'API Lua (114 fonctions)
- **[docs/02-User-Guide/03-Predefined-Architectures.md](docs_archive-02-14-docs-User-Guide-03-Predefined-Architectures)** - Détails des 9 architectures

### Architecture Technique
- **[docs/04-Architecture-Internals/03-Technical-Specifications.md](docs_archive-02-14-docs-Architecture-Internals-03-Technical-Specifications)** - Spécifications techniques complètes
- **[docs/04-Architecture-Internals/01-System-Architecture.md](docs_archive-02-14-docs-Architecture-Internals-01-System-Architecture)** - Architecture interne du framework
- **[docs/04-Architecture-Internals/07-Hardware-Optimizations.md](docs_archive-02-14-docs-Architecture-Internals-07-Hardware-Optimizations)** - Optimisations AVX2/FMA/F16C/BMI2
- **[docs/05-Advanced/04-Layer-Operations.md](docs_archive-02-14-docs-Advanced-04-Layer-Operations)** - Opérations de layers optimisées

## 💻 Exemples et Scripts

### Scripts Lua
- **[scripts/lua/test_lua_api.lua](https://github.com/brit45/mimir-framework/blob/develop/docs/docs_archive/2026-02-14/scripts/lua/tests/test_lua_api.lua)** - Tests complets de l'API (10 tests)
- **[scripts/lua/example_simple.lua](https://github.com/brit45/mimir-framework/blob/develop/docs/docs_archive/2026-02-14/scripts/lua/examples/example_simple.lua)** - Exemple minimal de Transformer
- **[scripts/lua/example_gpt.lua](https://github.com/brit45/mimir-framework/blob/develop/docs/docs_archive/2026-02-14/scripts/lua/examples/example_gpt.lua)** - Génération de texte avec GPT
- **[scripts/lua/example_training.lua](https://github.com/brit45/mimir-framework/blob/develop/docs/docs_archive/2026-02-14/scripts/lua/examples/example_training.lua)** - Boucle d'entraînement complète

### Exécution
```bash
./bin/mimir --lua scripts/lua/example_simple.lua
./bin/mimir --demo transformer
./bin/mimir --help
```

## 🛠️ Développement

- **[CONTRIBUTING.md](docs_archive-02-14-build-_deps-googletest-src-CONTRIBUTING)** - Guide de contribution au projet
- **[CHANGELOG.md](docs_archive-02-14-CHANGELOG)** - Historique des versions et changements
- **[docs/06-Contributing/05-Roadmap.md](docs_archive-02-14-docs-Contributing-05-Roadmap)** - Roadmap et features à venir

## 📊 Structure de la Documentation

```
Documentation/
│
├── Niveau 1: Démarrage (README, Quickstart, Installation)
├── Niveau 2: API et Référence (Lua API, Architectures)
├── Niveau 3: Technique (Specs, Architecture, Optimisations)
└── Niveau 4: Développement (Contributing, Changelog, Roadmap)
```

**Total**: ~135K de documentation dans 10 fichiers principaux

## 🎓 Parcours Recommandés

### Pour Débutants
1. README.md → docs/QUICKSTART.md → scripts/lua/example_simple.lua

### Pour Développeurs
1. docs/LUA_API.md → docs/MODEL_ARCHITECTURES.md → scripts/lua/test_lua_api.lua

### Pour Experts
1. docs/ARCHITECTURE.md → docs/TECHNICAL_SPECS.md → docs/HARDWARE_OPTIMIZATIONS.md

## 🔗 Liens Utiles

- **Index Complet**: [docs/00-INDEX.md](docs_archive-02-14-docs-00-INDEX)
- **GitHub**: https://github.com/brit45/mimir-framework
- **Issues**: https://github.com/brit45/mimir-framework/issues

---

**Version**: 2.0.0  
**Dernière mise à jour**: 27 décembre 2025

**Navigation**: Consultez [docs/00-INDEX.md](docs_archive-02-14-docs-00-INDEX) pour une navigation détaillée par thème.
