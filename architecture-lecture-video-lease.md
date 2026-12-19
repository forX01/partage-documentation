# Limiter la lecture vidéo à un flux par compte

## Objectif

Permettre à un membre de rester connecté sur plusieurs appareils, tout en autorisant **un seul flux vidéo actif par compte**. Une nouvelle lecture ne doit pas fermer les autres sessions de connexion.

Ce document décrit une architecture proposée à valider avec le développeur. Next.js/Vercel, Supabase et OVH ont été identifiés dans les informations publiques ou les ressources livrées par le site. Le logiciel vidéo, le protocole de diffusion et les possibilités de contrôle offertes par le serveur OVH restent à confirmer.

## Les composants et leurs rôles

Pour éviter de croiser les flux, les mêmes composants sont présentés en deux étapes. Le lecteur représente aussi bien l'appareil A que l'appareil B.

**1. Connexion et réservation**

```mermaid
flowchart LR
    L["Lecteur sur un appareil"] --> WEB["Application Next.js<br/>sur Vercel"]
    WEB --> AUTH["Supabase Auth<br/>sessions de connexion"]
    WEB --> API["API serveur<br/>acquisition et renouvellement"]
    API --> DB["Supabase Database<br/>réservation de lecture"]
```

**2. Accès au flux vidéo**

```mermaid
flowchart LR
    L["Lecteur sur un appareil"] -->|"demande le flux"| VIDEO["Serveur vidéo OVH"]
    VIDEO -->|"vérifie l'autorisation"| API["API serveur"]
    API -->|"vérifie le lease"| DB["Supabase Database"]
```

Si l'autorisation est valide, le serveur vidéo diffuse le flux directement au lecteur.

| Composant | Responsabilité |
|---|---|
| Application Next.js sur Vercel et lecteur | Afficher le site et demander le démarrage, le renouvellement ou la libération de la réservation. L'interface seule ne peut pas faire respecter la limite. |
| Supabase Auth | Authentifier le membre et conserver ses sessions de connexion. Une limite de lecture ne devrait pas invalider ces sessions. |
| Supabase Database | Conserver l'état de la lecture active par compte, avec son identifiant et son échéance. |
| API serveur / fonction serveur | Vérifier l'identité, acquérir ou renouveler atomiquement la réservation et délivrer une autorisation de lecture. Son emplacement exact (application ou fonction dédiée) reste à confirmer. |
| Serveur vidéo OVH | Vérifier l'autorisation et refuser le flux si la réservation n'est plus valide. C'est le point essentiel d'application de la limite. |

## Concept : session de connexion et réservation de lecture

Ces deux états sont distincts :

```mermaid
flowchart TB
    LOGIN["Session de connexion<br/>« Qui est connecté ? »"]
    LEASE["Réservation de lecture (lease)<br/>« Quel lecteur peut lire maintenant ? »"]
    STREAM["Flux vidéo autorisé"]

    LOGIN -->|"autorise la demande"| LEASE
    LEASE -->|"autorisation valide"| STREAM
    LOGIN -. "peut rester active<br/>sur plusieurs appareils" .-> OTHER["Autres sessions de connexion"]
```

- **Session de connexion** : permet d'utiliser le compte et peut exister sur plusieurs appareils.
- **Lease / réservation** : droit temporaire d'occuper l'unique place de lecture du compte.
- Le lease est limité dans le temps. Le lecteur le renouvelle pendant la lecture; s'il disparaît sans prévenir, la réservation expire.
- Un identifiant de lecture distinct permet de renouveler ou libérer uniquement la réservation du lecteur concerné.

## Déroulement normal d'une lecture

```mermaid
sequenceDiagram
    autonumber
    actor M as Membre
    participant L as Lecteur web
    participant A as API serveur
    participant D as Supabase DB
    participant V as Serveur vidéo OVH

    M->>L: Démarrer une vidéo
    L->>A: Demander une réservation (identité + lecture)
    A->>D: Acquérir atomiquement le lease du compte
    D-->>A: Lease accordé + échéance
    A-->>L: Autorisation de lecture courte durée
    L->>V: Ouvrir le flux avec l'autorisation
    V->>A: Vérifier l'autorisation / le lease
    A-->>V: Valide
    V-->>L: Servir le flux

    loop Pendant la lecture
        L->>A: Renouveler le lease
        A->>D: Prolonger l'échéance si le lecteur détient toujours le lease
        D-->>A: Renouvellement accepté
        A-->>L: Nouvelle échéance / autorisation
    end

    M->>L: Arrêter la vidéo
    L->>A: Libérer le lease
    A->>D: Libérer si l'identifiant correspond
    D-->>A: Lease libéré
```

L'acquisition doit être **atomique** : si deux appareils demandent la lecture presque simultanément, un seul doit obtenir le lease. Une vérification puis une écriture séparées pourraient laisser les deux demandes réussir.

## Deuxième appareil et expiration

Politique proposée : **refuser la deuxième lecture**, avec un message indiquant qu'une lecture est déjà active. Une option explicite de transfert peut être ajoutée plus tard; elle ne doit pas déconnecter le compte.

```mermaid
sequenceDiagram
    autonumber
    actor B as Appareil B
    participant A as API serveur
    participant D as Supabase DB
    participant V as Serveur vidéo OVH
    participant X as Lecteur A déjà actif

    B->>A: Demander un lease pour le même compte
    A->>D: Tenter l'acquisition atomique
    D-->>A: Refusé : lease A encore valide
    A-->>B: Lecture refusée, session de connexion conservée

    Note over X,D: Si le lecteur A disparaît, ses renouvellements cessent.
    Note over D: À l'échéance, le lease devient expiré et peut être repris.
    B->>A: Réessayer après expiration
    A->>D: Tenter l'acquisition atomique
    D-->>A: Nouveau lease accordé à B
    A-->>B: Autorisation de lecture
    B->>V: Ouvrir le flux
```

L'expiration doit être décidée et vérifiée côté serveur. Un bouton « arrêter » est utile pour libérer rapidement le lease, mais ne suffit pas : le navigateur peut se fermer, perdre le réseau ou planter.

## Règles importantes

1. **Ne pas confondre connexion et lecture.** Plusieurs sessions de connexion peuvent rester actives; le lease, lui, limite les lectures.
2. **Appliquer la règle côté serveur vidéo.** Si le flux OVH reste accessible sans autorisation vérifiée, une réservation dans Supabase ne peut pas empêcher un client de continuer à lire.
3. **Protéger l'acquisition contre la concurrence.** Une seule opération transactionnelle doit attribuer la place de lecture.
4. **Renouveler avec une échéance.** Le renouvellement n'est accepté que pour le détenteur actuel du lease; une lecture perdue finit par expirer.
5. **Ne jamais faire confiance à un identifiant fourni seul par le navigateur.** L'API doit vérifier l'utilisateur authentifié et relier le lease au compte.
6. **Éviter les autorisations longues.** Le jeton ou mécanisme transmis au serveur vidéo doit expirer rapidement ou permettre une révocation effective.
7. **Décider le comportement en cas d'indisponibilité.** Si l'API de contrôle ou Supabase ne répond pas, le serveur vidéo doit appliquer une politique explicite; ne pas autoriser silencieusement un flux non vérifié.
8. **Notifier l'ancien lecteur en option.** Supabase Realtime peut signaler une révocation ou un transfert pour arrêter proprement l'interface, mais cette notification ne remplace jamais le contrôle d'accès du serveur vidéo.

## Points à confirmer avec le développeur

- Quel serveur ou logiciel diffuse la vidéo sur l'infrastructure OVH?
- Quel protocole est utilisé (par exemple HLS), et où sont servis les segments vidéo?
- Le serveur vidéo peut-il vérifier un jeton, une URL signée ou appeler un service d'autorisation?
- La vérification se fait-elle à l'ouverture du flux seulement, ou aussi lors du renouvellement / de l'accès aux segments?
- Comment les connexions vidéo déjà ouvertes sont-elles arrêtées ou révoquées?
- Quelle durée d'expiration et quelle fréquence de renouvellement conviennent à la latence et au lecteur utilisés?
- En cas de transfert, faut-il arrêter l'ancien flux automatiquement ou demander une confirmation?

## Résumé

**Supabase ou l'API serveur attribue et suit le lease; le serveur vidéo OVH doit faire respecter ce lease.** Les sessions de connexion restent indépendantes et peuvent rester ouvertes sur plusieurs appareils. Sans intégration entre le contrôle du lease et la diffusion OVH, la limite serait seulement indicative.

## Cas concrets couverts et limites

La limite proposée est d'**une lecture active par compte**, et non d'un seul utilisateur sur l'ensemble du site.

| Situation | Comportement attendu |
|---|---|
| Deux appareils utilisent le même compte | Si une lecture est déjà active sur l'un, la demande de lecture sur l'autre est refusée. |
| Deux fenêtres ou onglets du même navigateur utilisent le même compte sur un seul ordinateur | Chaque lecteur demande sa propre réservation. Si l'un lit déjà, la lecture est refusée dans l'autre. |
| Le même compte est connecté sur plusieurs appareils ou fenêtres | Les connexions restent actives; seule une deuxième lecture simultanée est refusée. |
| Le lecteur actif arrête la vidéo | Il libère sa réservation; une autre fenêtre ou un autre appareil peut alors demander la lecture. |
| Le navigateur se ferme ou perd le réseau sans libérer la réservation | La place redevient disponible après l'expiration du lease; une courte attente est donc possible. |
| Plusieurs comptes différents regardent chacun une vidéo | Chaque compte possède sa propre place de lecture; ils peuvent lire en même temps. |

Pour distinguer deux lecteurs, y compris sur le même appareil, chacun doit avoir un **identifiant de lecture distinct**. Une session de connexion ou un identifiant d'appareil partagé ne suffit pas à les différencier. L'acquisition du lease doit rester atomique, même lorsque les deux lectures démarrent en même temps.

Cette protection limite les lectures simultanées, mais **n'empêche pas à elle seule le partage d'un compte à des moments différents**. Son efficacité dépend aussi du contrôle des autorisations par le serveur vidéo et de la durée pendant laquelle un flux ou une autorisation déjà délivrée reste utilisable après l'expiration ou la révocation d'un lease.
