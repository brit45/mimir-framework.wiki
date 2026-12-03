# Internals du framework

Cette section décrit l'implémentation C++ de Mímir : stockage des tenseurs,
exécution des layers, autograd, mémoire, sérialisation, registre et runtimes.
Elle est destinée aux développeurs qui doivent vérifier ou modifier le
comportement du moteur.

Pour lire les signatures et les relations entre classes, consultez
[Doctypes C/C++ : prototypes et contrats du moteur](Doctypes-00-INDEX).

## Moteur

- [Vue d'ensemble](Architecture-Internals-01-Engine-Overview)
- [Classe `Model`](Architecture-Internals-10-Model-Class)
- [Stockage des tenseurs](Architecture-Internals-12-Tensor-Storage)
- [Layers et opérations](Architecture-Internals-14-Layers-And-Ops)
- [Formules des 97 types et audit des runtimes](Architecture-Internals-23-Layer-Formula-Audit)
- [Autograd et gradients](Architecture-Internals-13-Autograd-Gradients)
- [Planification](Architecture-Internals-22-Planning)

## Mémoire

- [Gestion de la mémoire](Architecture-Internals-02-Memory)
- [AdvancedRAMManager](Architecture-Internals-05-AdvancedRAMManager)
- [Runtime allocator et scratchpads](Architecture-Internals-18-RuntimeAllocator-And-Scratchpads)

## Runtimes

- [Backends matériels](Architecture-Internals-03-Hardware-Backends)
- [Runtimes GPU](Architecture-Internals-21-GPU-Runtimes)
- [Monitoring, Htop et visualizer](Architecture-Internals-04-Monitoring-Htop-Visualizer)

## Modèles et services

- [Registre et builders](Architecture-Internals-19-Models-Registry-And-Builders)
- [Sérialisation](Architecture-Internals-15-Serialization-Internals)
- [Tokenizer et encodeur](Architecture-Internals-16-Tokenizer-Encoder-Internals)
- [Bindings Lua](Architecture-Internals-17-Lua-Bindings-Internals)
- [Entrées CLI](Architecture-Internals-20-CLI-EntryPoints)
- [Helpers C++](Architecture-Internals-11-Helpers)

## Lire une page interne

Chaque page distingue autant que possible :

- la source de vérité ;
- les responsabilités du composant ;
- le flux d'exécution ;
- les invariants et formes de tenseurs ;
- les fallbacks ;
- les limites connues ;
- les tests qui couvrent le comportement.

Les structures historiques encore utilisées sont signalées comme telles. Une
capacité déclarée par un backend est distinguée d'un kernel matériel réellement
spécialisé.

## Étapes suivantes

Pour une modification guidée, utilisez le
[guide développeur](Devs-00-INDEX). Pour ajouter un composant, consultez
les [tutoriels moteur et runtime](Tuto-00-INDEX).
