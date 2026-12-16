# Al-Firdaws

**Application de bureau Windows qui fait travailler une équipe d'agents IA sur mon propre ordinateur.**

![Écran d'accueil d'Al-Firdaws : zone pour confier une tâche à l'équipe d'agents IA](captures/accueil.jpg)

> 🚧 **En développement.** Le projet a commencé comme un tableau de bord web ; je le transforme en application de bureau.

> 🔒 **Le code source est privé.** Ce dépôt est une simple présentation : il ne contient ni code, ni configuration, ni accès au système. Il n'existe pas de démonstration en ligne.

## L'idée

Confier un objectif à une équipe d'agents IA spécialisés, tout en gardant le contrôle sur ce qui compte. Un agent principal découpe l'objectif, répartit le travail, vérifie les résultats et rend compte.

```mermaid
flowchart LR
    A[Objectif] --> B[Agent principal]
    B --> C[Recherche]
    B --> D[Sites web]
    B --> E[Images et vidéos]
    C --> F[Contrôles automatiques]
    D --> F
    E --> F
    F --> G{Action sensible ?}
    G -- non --> I[Résultat]
    G -- oui --> H[Validation]
    H --> I
```

## Ce que fait le projet

- **Recherche** : synthèses rédigées et classées dans une base de notes.
- **Création** : sites vitrines, images et vidéos courtes.
- **Suivi** : tableau de bord pour lancer les tâches, suivre leur avancement et valider les actions.
- **Maîtrise des coûts** : choix du modèle d'IA par des règles fixes, avec des plafonds de dépense.

## Principes de conception

- **Règles de validation** avant les actions sensibles, comme une publication ou un envoi.
- **Droits limités** : chaque agent n'accède qu'à ce dont il a besoin.
- **Traçabilité** : un journal d'audit conserve les décisions et les actions.
- **Confidentialité** : les tâches marquées comme privées ne sont pas envoyées aux services d'IA gratuits.

## Technique

| Élément | Choix |
|---|---|
| Serveur | Python, surtout avec la bibliothèque standard |
| Données | SQLite |
| Interface | HTML, CSS et JavaScript, en cours de passage en application de bureau Windows |
| Qualité | Environ 500 tests automatisés |

## Réalisé avec l'aide de l'IA

Le code a été écrit en grande partie par une IA (Claude Code). J'ai défini les objectifs, les règles de sécurité et les priorités, fait les choix importants, testé les résultats et demandé les corrections.

**Ce que ce projet m'a appris** : cadrer un projet long, raisonner en termes de droits et de risques, tester avant de valider et documenter.

## État

Projet personnel en cours. Je peux le présenter lors d'un entretien.
