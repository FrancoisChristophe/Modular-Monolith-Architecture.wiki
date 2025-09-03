# Présentation du composant ModularArchitecture

## Vue d'ensemble

**ModularArchitecture** est un composant .NET (VB.NET) conçu pour faciliter la création d’applications modulaires, évolutives et maintenables. Il fournit des abstractions et des outils pour la gestion des entités, des propriétés dynamiques, et la centralisation des exceptions dans des architectures complexes.

## Objectifs principaux
- **Modularité** : Structurer l’application en modules indépendants et réutilisables.
- **Extensibilité** : Ajouter de nouvelles fonctionnalités sans impacter le noyau de l’application.
- **Traçabilité** : Centraliser et enrichir la gestion des exceptions pour un meilleur diagnostic.
- **Flexibilité** : Gérer dynamiquement des propriétés via des PropertyBags typés.

## Composants clés

- **EntityBase** : Classe de base pour les entités du domaine, intégrant des fonctionnalités communes.
- **PropertyBag / IPropertyBag** : Conteneur typé de propriétés clé/valeur, permettant d’ajouter dynamiquement des données à une entité ou un module.
- **Gestion transactionnelle des propriétés** : Via l’interface `IInternalPropertyBagUpdatable`, permettant des modifications atomiques et traçables.
- **Gestion des exceptions** : Avec `ModularArchitectureException` et `ILayerRootException`, pour une centralisation, une catégorisation et une traçabilité avancée des erreurs.

## Avantages
- **Séparation des responsabilités** : Chaque module ou entité gère ses propres propriétés et exceptions.
- **Interopérabilité** : Les interfaces et classes sont conçues pour être facilement intégrées dans différents contextes applicatifs.
- **Robustesse** : Le suivi des modifications et la gestion avancée des erreurs renforcent la fiabilité de l’application.

## Cas d’usage
- Applications métiers nécessitant une forte évolutivité.
- Systèmes où les entités doivent être enrichies dynamiquement (métadonnées, extensions…).
- Architectures nécessitant une gestion fine des erreurs et des transactions sur les propriétés.

---

Ce composant est idéal pour bâtir des solutions modulaires, robustes et prêtes à évoluer dans le temps.

---
## Plan du document (Formation interne)
1. Introduction à ModularArchitecture
   - Objectifs et contexte
   - Vue d’ensemble des fonctionnalités
2. Structure du composant (Ordre de conception)
   - Libraries (Racine)
   - Exceptions unifiées (Racine)
   - Securité (Exception unifiée)
   - PropertyBag (Exception unifiée)
   - Dto (Exception unifiée, Securité)
       - Enumerable
       - Single
   - MultiTenancy(Exception unifiée, Securité)

