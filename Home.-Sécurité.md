# Documentation de la classe Session

## Présentation
La classe `Session` (namespace `Security`) représente une session utilisateur dans l’application. Elle encapsule toutes les informations nécessaires pour identifier un utilisateur, son contexte applicatif et ses droits d’accès.

## Constructeurs
- **Session fictive (anonyme)** :
  - Crée une session par défaut pour un utilisateur non authentifié.
  - Génère un token unique (GUID).
  - Crée un utilisateur, une application et un rôle par défaut avec des permissions fictives.
  - Marque la session comme fictive (`_Isfictional = True`).

- **Session réelle (authentifiée)** :
  - Prend en paramètres un token, un utilisateur, une application et un rôle.
  - Valide que chaque paramètre est non nul et non vide.
  - Marque la session comme réelle (`_Isfictional = False`).

## Propriétés principales
- `Isfictional` : Indique si la session est fictive (anonyme) ou réelle.
- `User` : Utilisateur associé à la session.
- `Application` : Application associée à la session.
- `Role` : Rôle de l’utilisateur (avec ses permissions).
- `Token` : Identifiant unique de la session.

Toutes ces propriétés sont en lecture seule et initialisées uniquement lors de la construction de l’objet, garantissant l’immutabilité de la session.

## Méthodes principales
- `GetHashCode()` : Calcule un code de hachage unique pour la session, basé sur le token, l’utilisateur, l’application, le rôle et l’état fictif/réel.
- `Equals(obj As Object)` : Compare deux sessions pour l’égalité sur tous les champs importants.
- `GetPrincipal()` : Retourne un objet `IPrincipal` .NET basé sur l’identité de l’utilisateur et le nom du rôle, pour l’intégration avec les mécanismes de sécurité standards.

## Sécurité et bonnes pratiques
- Les champs sont privés et en lecture seule, protégés par l’attribut `DebuggerBrowsable` pour éviter l’exposition accidentelle.
- Les validations dans le constructeur réel empêchent la création de sessions invalides.
- L’immutabilité garantit que l’état de la session ne peut pas être modifié après sa création.

## Cas d’utilisation
- **Session fictive** : Pour les utilisateurs anonymes, les tests ou les accès publics limités.
- **Session réelle** : Pour les utilisateurs authentifiés, avec gestion complète des droits et du contexte applicatif.

## Suggestions d’amélioration
- Ajouter la gestion de l’expiration de session si nécessaire.
- Envisager la sérialisation pour la persistance ou la transmission.
- Documenter la logique de permissions fictives pour éviter toute confusion.

La classe `Session` est donc un composant central pour la gestion sécurisée et fiable des sessions utilisateur dans l’application.
