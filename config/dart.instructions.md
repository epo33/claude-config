---
applyTo: "**/*.dart"
---

> Les règles générales d'écriture de code (tous langages) sont dans `~/.claude/CLAUDE.md`, section « Écriture de code — règles générales ». Ce fichier ne contient que les règles **spécifiques à Dart**.

# Identifiants

## Conventions de nommage
- Types, enums, typedefs, extensions: `UpperCamelCase`
- Packages, fichiers, répertoires: `lowercase_with_underscores`
- Préfixes d'import: `lowercase_with_underscores`
- Variables, fonctions, paramètres: `lowerCamelCase`
- Constantes: `lowerCamelCase` (pas `SCREAMING_CAPS`)

## Acronymes
- Acronymes de plus de 2 lettres: capitaliser comme un mot normal (`HttpRequest`, pas `HTTPRequest`)
- Acronymes de 2 lettres: conserver la capitalisation anglaise (`ID`, `UI`, `TV`)

# Imports

Ordre avec lignes vides entre sections:
1. `dart:` imports
2. `package:` imports
3. imports relatifs
4. exports (section séparée)

Chaque section triée alphabétiquement.

# Formatage (spécifique Dart)

- Maximum 80 caractères par ligne.
- L'exception « `if` sans `else` sur une ligne » de `CLAUDE.md` entre en conflit avec le lint `curly_braces_in_flow_control_structures`, activé par `package:lints/recommended.yaml`. Le désactiver dans l'`analysis_options.yaml` du projet :
```yaml
linter:
  rules:
    curly_braces_in_flow_control_structures: false
```
- Préférer la syntaxe des fonctions fléchées pour les méthodes simples :
```dart
// Incorrect
int add(int a, int b) {
  return a + b;
}
// Correct
int add(int a, int b) => a + b;
```

# Typage (exemples Dart)

Exemples d'application de la règle générale « ne pas typer quand le type est évident » :
```dart
// type facultatif, peut être écrit var count = 0;
int count = 0;

calculateSum( a, b) => return a+b; // Incorrect
int calculateSum( int a, int b) => return a+b; // Correct

 // le type des éléments de la list (String) est obligatoire, mais il est inutile de typer items (List<String>)
 final items = <String>[];

// les types de context et child sont inutiles (présent dans la déclaration de la fonction de callback builder)
 AnimatedBuilder( builder:(context, child) { ... } );
```

# Bornes génériques

Pour `class C<T extends B>` : ne pas répéter `B` à l'usage. Écrire `C` plutôt que `C<B>`.

Multi-paramètres : omettre le paramètre est impossible si un autre paramètre doit être précisé. Dans ce cas, écrire le bound explicitement pour les paramètres concernés.

Exemples :
- `class Field<T extends Object>` → `Field`, jamais `Field<Object>`.
- `class Pair<K extends Object, V extends Object>`, usage avec K=String, V=int → `Pair<String, int>`.
- `class Map<K extends Object, V>`, usage avec K=Object, V=String → `Map<Object, String>` (K ne peut pas être omis seul).

# Records Dart

Les records Dart ne doivent comprendre que des champs nommés.

# Énumérations

Préférer la syntaxe abrégée pour accéder aux valeurs des énumérations:
```dart
enum Status {
  active,
  inactive,
  pending
}

final Status test = .active;
```

# Documentation (exemple Dart)

Application de la règle générale « Code muet » : aucun docComment `///`, y compris sur l'API publique d'un package. Les lints `public_member_api_docs` et `package_api_docs` restent désactivés. Contre-exemple à ne pas reproduire :

```dart
// Incorrect — tout ce qui suit est redondant avec les noms
/// Utilisateur de l'application
class User {
  /// Prénom de l'utilisateur
  String firstName;
  /// Nom de l'utilisateur
  String lastName;

  User(this.firstName, this.lastName);

  /// Crée un utilisateur à partir d'un JSON
  User.fromJson(Map<String, dynamic> json)
      : firstName = json["firstName"],
        lastName = json["lastName"];

  /// Convertit l'utilisateur en JSON
  Map<String, dynamic> toJson() => {
        "firstName": firstName,
        "lastName": lastName,
      };
}

// Correct — aucun docComment, les noms suffisent
class User {
  User(this.firstName, this.lastName);

  String firstName;
  String lastName;

  User.fromJson(Map<String, dynamic> json)
      : firstName = json["firstName"],
        lastName = json["lastName"];

  Map<String, dynamic> toJson() => {
        "firstName": firstName,
        "lastName": lastName,
      };
}
```

# Constructeurs primaires

À partir de Dart 3.13 (contrainte `sdk: ^3.13.0` dans `pubspec.yaml`), une classe dont le constructeur ne fait qu'initialiser ses champs les déclare par un constructeur primaire. Le constructeur classique reste pour ce que le primaire n'exprime pas.

```dart
class const WorldPosition(final double x, final double y);

class const Circuit(final int id, final double capacity) {
  bool get isOverloaded => capacity <= 0;
}
```

Projet en version antérieure : ne pas monter la contrainte SDK pour en profiter sans accord. Code existant : ne pas migrer au passage.

# Ordonnancement des lignes de code dans la définition d'une classe

L'ordre des éléments dans la définition d'une classe doit être le suivant:
1. constantes statiques (static const).
2. variables statiques (static final ou static var).
3. méthodes statiques (static).
4. constructeurs: les constructeurs privés, le constructeur par défaut, les constructeurs nommés puis les constructeurs factory. Le constructeur primaire, porté par l'en-tête de la classe, précède tout.
5. variables publiques (var ou final, get/set).
6. méthodes publiques.
7. méthodes privées (commençant par _).
8. variables privées (commençant par _).

# Widget Flutter

- Utiliser des widgets stateless chaque fois que possible.
- Découper les gros widgets en plusieurs petits widgets pour améliorer la lisibilité et la réutilisabilité du code.
- Il est inutile de déclarer comme privé des membres d'une classe elle même privée (cas courant: les classes d'état (extends State) dans la définition d'un widget StatefulWidget).
- Éviter de définir plusieurs widgets dans un même fichier.
- Si des petits widgets sont nécessaires pour constituer un gros widget, les définir comme des classes privées dans un fichier portant le même nom que le widget principal mais avec identifiant en suffixe. Exemple: pour un widget principal `my_widget.dart`, les petits widgets seront définis dans des fichiers `my_widget.header.dart`, `my_widget.footer.dart`, etc.
- S'ils n'ont pas vocation à être réutilisés ailleurs, les petits widgets peuvent être définis comme des classes privées et leur fichier déclaré comme `part of 'my_widget.dart';`.
- si le package "styled_widget" est utilisé, préférer la syntaxe de composition de widgets plutôt que la syntaxe de construction de widgets. Exemple: `Text("Hello").padding(all: 8)` au lieu de `Padding(padding: EdgeInsets.all(8), child: Text("Hello"))`. Les compositions les plus fréquentes sont: `padding`, `margin`, `backgroundColor`, `borderRadius`, `alignment`, `center()`, `expanded()`, etc.
- si un widget définit une liste "children" (Row, Column, etc.) longue (plus de 20 LoC) déclarer des variables locales pour les widgets enfants (nom déduit du type de widget et de son contenu/rôle) afin d'améliorer la lisibilité. Exemple: 
```dart
Widget build(BuildContext context) {
  final deviceDropdown = DropdownButton(...);
  final btnPlayPause = IconButton(...);
  final btnStop = IconButton(...);

  return Column(
    children: [
      deviceDropdown,
      btnPlayPause,
      btnStop,
    ],
  );
}
```
