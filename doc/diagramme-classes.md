# Diagramme de classes

Classes PHP du projet (`src/`). Le diagramme est écrit en [Mermaid](https://mermaid.js.org/) : il s'affiche directement sur GitHub et dans l'aperçu Markdown de VS Code (avec l'extension *Markdown Preview Mermaid Support*).

```mermaid
classDiagram
    direction LR

    class PDO {
        <<classe native PHP>>
    }

    class Database {
        +__construct(dbname, user, password, socket, charset)
        +run(sql, params) PDOStatement
        +fetchAll(sql, params) array
        +fetchOne(sql, params) array
    }

    class AuthService {
        -Database db
        +__construct(Database db)
        +register(email, password) array
        +login(email, password) array
        +logout() array
        +currentUser() array
    }

    class Csrf {
        +token()$ string
        +isValid(token)$ bool
    }

    class IniConfig {
        -array data
        +__construct(filePath, processSections)
        +all() array
        +get(section, key) mixed
    }

    PDO <|-- Database : hérite
    AuthService o-- Database : reçoit en paramètre
```

## Lecture du diagramme

| Relation | Signification dans le code |
|---|---|
| `PDO <\|-- Database` | `class Database extends PDO` : `Database` **est** un `PDO` et y ajoute `run`, `fetchAll`, `fetchOne` |
| `AuthService o-- Database` | **Agrégation** : `AuthService` reçoit un `Database` déjà créé via son constructeur (injection de dépendance) et le range dans `$this->db`. Il ne le crée pas lui-même |
| `Csrf` isolée | Classe utilitaire à méthodes **statiques** (`Csrf::token()`) : on ne l'instancie jamais, elle ne dépend d'aucune autre classe (elle lit juste `$_SESSION`) |
| `IniConfig` isolée | Lit `config/settings.ini` ; aucune autre classe ne la référence, ce sont les scripts qui l'utilisent |

Notation : `+` public, `-` privé, `$` méthode statique.

## Qui utilise quoi (scripts procéduraux)

Les scripts d'entrée ne sont pas des classes, donc absents du diagramme ci-dessus :

| Script | Classes utilisées |
|---|---|
| `rest/authRest.php` | `IniConfig` → `Database` → `AuthService`, et `Csrf` |
| `rest/serveurRest.php` | `Csrf` uniquement (pour l'instant, données en dur) |
| `auth.php`, `ajax.php` | `IniConfig` (pour lire les URLs dans `settings.ini`) |

```mermaid
flowchart LR
    authRest["rest/authRest.php"] --> IniConfig
    authRest --> Database
    authRest --> AuthService
    authRest --> Csrf
    serveurRest["rest/serveurRest.php"] --> Csrf
    authPhp["auth.php / ajax.php"] --> IniConfig
    AuthService --> Database
    Database --> PDO
```

## Remarque sur le chargement

Aucune classe ne fait de `require` : c'est `autoload.php` qui trouve chaque fichier à partir du nom de la classe (`Csrf` → `src/Security/Csrf.php`), ce qui explique que l'arborescence `src/Auth`, `src/Config`, `src/Database`, `src/Security` ne soit qu'une organisation, pas un namespace.
