# Exemple d'Authentification avec Supabase et MDBootstrap

Ce projet est une application web monopage (`single-page application`) qui démontre un flux complet d'authentification utilisateur en utilisant Supabase comme backend et MDBootstrap pour l'interface utilisateur.

## Table des matières
1. Description
2. Prérequis
3. Configuration
    - 1. Fichier `supaba.html`
    - 2. Table `profiles`
    - 3. Politiques de Sécurité (RLS)
4. Fonctionnalités
5. Explication du Code
    - Initialisation
    - Gestion de l'Interface (`updateUI`)
    - Gestion des États d'Authentification (`onAuthStateChange`)
    - Flux de Récupération de Mot de Passe
    - Interaction avec la Base de Données (`profiles`)
6. Pour Aller Plus Loin

## Description

Cette application fournit les fonctionnalités de base pour la gestion des utilisateurs :
- Inscription (Sign Up)
- Connexion (Sign In)
- Déconnexion (Sign Out)
- Affichage des informations de l'utilisateur connecté
- Modification du nom d'utilisateur
- Récupération de mot de passe

Elle est entièrement contenue dans un seul fichier HTML, ce qui en fait un excellent point de départ pour comprendre les concepts de base de Supabase Auth.

## Prérequis

Pour que ce code fonctionne, vous avez besoin de :
1.  Un projet Supabase.
2.  Les clés d'API (URL et `anon key`) de votre projet.
3.  Une table `profiles` dans votre base de données pour stocker les noms d'utilisateur.
4.  Des politiques de sécurité (Row Level Security - RLS) configurées pour la table `profiles`.

## Configuration

Suivez ces étapes pour configurer votre projet Supabase.

### 1. Fichier `supaba.html`

Ouvrez le fichier `supaba.html` et mettez à jour les constantes suivantes avec les informations de votre projet Supabase :

```javascript
const SUPABASE_URL = 'VOTRE_URL_SUPABASE'; 
const SUPABASE_ANON_KEY = 'VOTRE_CLE_ANON_SUPABASE';
```

### 2. Table `profiles`

Dans l'éditeur SQL de votre dashboard Supabase, exécutez la requête suivante pour créer la table `profiles`. Cette table stockera des informations publiques sur les utilisateurs, comme leur nom d'utilisateur.

```sql
-- Création de la table pour stocker les profils
create table profiles (
  id uuid not null references auth.users on delete cascade,
  username text unique,
  updated_at timestamp with time zone,

  primary key (id),
  unique(username),
  constraint username_length check (char_length(username) >= 3)
);

-- Activer la Row Level Security (RLS) pour la table
alter table profiles enable row level security;
```

### 3. Politiques de Sécurité (RLS)

Par défaut, personne ne peut accéder aux données de la table `profiles`. Vous devez créer des politiques pour autoriser des actions spécifiques.

Exécutez ces requêtes SQL dans votre éditeur Supabase :

**a. Autoriser les utilisateurs à lire leur propre profil :**
Cette politique est essentielle pour que l'application puisse afficher le nom d'utilisateur après la connexion.

```sql
create policy "Les utilisateurs peuvent lire leur propre profil."
  on profiles for select
  using ( auth.uid() = id );
```

**b. Autoriser les utilisateurs à créer et mettre à jour leur propre profil :**
Cette politique permet à un utilisateur de s'inscrire avec un nom d'utilisateur et de le modifier plus tard.

```sql
create policy "Les utilisateurs peuvent insérer leur propre profil."
  on profiles for insert with check ( auth.uid() = id );

create policy "Les utilisateurs peuvent mettre à jour leur propre profil."
  on profiles for update using ( auth.uid() = id );
```

## Fonctionnalités

- **Inscription** : Crée un nouvel utilisateur dans `auth.users`. Le nom d'utilisateur est stocké dans `user_metadata` et dans la table `profiles`.
- **Connexion** : Authentifie un utilisateur avec son email et son mot de passe.
- **Déconnexion** : Invalide la session de l'utilisateur.
- **Affichage du profil** : Une fois connecté, l'email et le nom d'utilisateur sont affichés.
- **Modification du nom d'utilisateur** : Permet à l'utilisateur connecté de changer son nom d'utilisateur via une boîte de dialogue `prompt()`.
- **Récupération de mot de passe** :
    1. L'utilisateur clique sur "Forgot password ?" et entre son email.
    2. Un email de réinitialisation est envoyé.
    3. En cliquant sur le lien, l'utilisateur est redirigé vers l'application où un formulaire de mise à jour de mot de passe apparaît.
    4. Après la mise à jour, l'utilisateur est déconnecté et peut se connecter avec son nouveau mot de passe.

## Explication du Code

### Initialisation
Le client Supabase est initialisé au début du script. L'écouteur `onAuthStateChange` est la seule source de vérité pour l'état de l'application et se déclenche au chargement de la page.

### Gestion de l'Interface (`updateUI`)
La fonction `updateUI(state)` est le cœur de la gestion de l'affichage. Elle prend un état en paramètre (`loggedIn`, `loggedOut`, `passwordRecovery`) et affiche ou masque les sections HTML correspondantes.

### Gestion des États d'Authentification (`onAuthStateChange`)
C'est la partie la plus importante pour la gestion de l'état. `supabaseClient.auth.onAuthStateChange` est un écouteur qui réagit à chaque événement d'authentification :
- `INITIAL_SESSION` : Déclenché au chargement de la page. Permet de savoir si un utilisateur a une session active.
- `SIGNED_IN` : Déclenché après une connexion ou une inscription réussie.
- `SIGNED_OUT` : Déclenché après une déconnexion.
- `PASSWORD_RECOVERY` : Déclenché lorsque l'utilisateur arrive sur la page via un lien de réinitialisation de mot de passe.
- `USER_UPDATED` : Déclenché après la mise à jour des informations de l'utilisateur (comme le mot de passe).

Cet écouteur centralise la logique de mise à jour de l'interface, garantissant que l'application réagit de manière cohérente aux changements d'état.

### Flux de Récupération de Mot de Passe
Le flux de récupération est géré avec une attention particulière pour éviter les conflits d'événements.
1.  Dans `onAuthStateChange`, l'événement `PASSWORD_RECOVERY` est traité en priorité absolue.
2.  Quand cet événement est détecté, l'interface affiche le formulaire de mise à jour du mot de passe et la fonction s'arrête avec un `return;` pour ne pas traiter d'autres événements (comme `SIGNED_IN`) qui pourraient être déclenchés en même temps.
3.  Après la mise à jour réussie du mot de passe, l'utilisateur est déconnecté (`signOut`), ce qui déclenche l'événement `SIGNED_OUT` et ramène l'utilisateur à l'écran de connexion.

### Interaction avec la Base de Données (`profiles`)
- **`loadUserProfile()`** : Cette fonction est appelée après une connexion. Elle utilise `supabaseClient.auth.getUser()` pour obtenir les informations de base, puis fait une requête à la table `profiles` pour récupérer le `username`.
- **Modification du nom d'utilisateur** : L'événement sur le lien de modification utilise `supabaseClient.from('profiles').upsert(...)` pour mettre à jour le nom d'utilisateur. `upsert` est pratique car il crée la ligne si elle n'existe pas ou la met à jour si elle existe.


