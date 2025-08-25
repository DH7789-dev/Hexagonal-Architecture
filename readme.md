## 🏗️ Architecture Hexagonale - Concepts Fondamentaux

### Définition et Origine

L'architecture hexagonale, ou architecture de ports et adaptateurs, est un modèle architectural utilisé dans la conception de logiciels. Elle vise à créer des systèmes basés sur des composants d'application faiblement couplés et facilement connectables à leur environnement logiciel par le biais de ports et d'adaptateurs.

L'architecture hexagonale a été créée par Alistair Cockburn. Elle permet à une application d'être pilotée de manière égale par les utilisateurs, les programmes, les tests automatisés ou les scripts de traitement par lots, et d'être développée et testée isolément de ses dispositifs d'exécution et bases de données possibles.

### Principe Fondamental

Le principe de l'architecture hexagonale est d'isoler le domaine de toute dépendance, même d'une dépendance de framework. Cela vous permet de réutiliser le domaine métier indépendamment du changement de la pile technique. Cela augmentera également la testabilité de votre domaine car vous ne le mélangez plus avec des problèmes d'intégration.

## 🔧 Structure du Projet

Le projet est organisé en **4 modules Maven** distincts, chacun ayant un rôle spécifique dans l'architecture hexagonale :

### 1. Module `domain` (Cœur Hexagonal)

- **Responsabilité :** Contient la logique métier pure
- **Contenu :**
  - Entités métier
  - Règles de gestion
  - Interfaces des ports (API et SPI)
  - Services du domaine
- **Dépendances :** Aucune dépendance externe (sauf pour les tests)
- **Principe :** Complètement isolé des préoccupations techniques

### 2. Module `application` (Couche Application)

- **Responsabilité :** Exposition des services via API REST
- **Contenu :**
  - Contrôleurs REST
  - DTOs (Data Transfer Objects)
  - Configuration Spring Boot
  - Adaptateurs d'entrée (Driving Adapters)
- **Dépendances :** Module `domain`

### 3. Module `infrastructure` (Couche Infrastructure)

- **Responsabilité :** Implémentation des préoccupations techniques
- **Contenu :**
  - Adaptateurs de sortie (Driven Adapters)
  - Implémentations des repositories
  - Mappers (MapStruct)
  - Configuration de base de données
  - Intégrations avec services externes
- **Dépendances :** Module `domain`

### 4. Module `ms-launcher` (Module de Lancement)

- **Responsabilité :** Point d'entrée de l'application
- **Contenu :**
  - Classe principale Spring Boot (`@SpringBootApplication`)
  - Configuration de démarrage
  - Assemblage des dépendances
- **Dépendances :** Tous les autres modules (`application`, `domain`, `infrastructure`)

## 🔄 Ports et Adaptateurs

### Types de Ports

#### API (Application Programming Interface)

- **Définition :** Interfaces pour interroger le domaine
- **Implémentation :** Par le hexagone (domaine)
- **Utilisation :** Appelées par les adaptateurs d'entrée
- **Exemple :** `BookService`, `LibraryService`

#### SPI (Service Provider Interface)

- **Définition :** Interfaces requises par le domaine pour récupérer des informations tierces
- **Implémentation :** Par les adaptateurs de sortie
- **Utilisation :** Définies dans le hexagone, implémentées à l'extérieur
- **Exemple :** `BookRepository`, `NotificationService`

### Types d'Adaptateurs

#### Adaptateurs d'Entrée (Driving Adapters)

- **Position :** Côté gauche du diagramme hexagonal
- **Rôle :** Permettent aux acteurs externes d'utiliser l'application
- **Exemples :**
  - Contrôleurs REST
  - Interfaces utilisateur
  - Clients de tests automatisés
  - Endpoints GraphQL

#### Adaptateurs de Sortie (Driven Adapters)

- **Position :** Côté droit du diagramme hexagonal
- **Rôle :** Permettent à l'application d'interagir avec des services externes
- **Exemples :**
  - Repositories de base de données
  - Clients HTTP pour APIs externes
  - Services de notification
  - Systèmes de fichiers

## 🏛️ Architecture en Couches

### Couche Domaine (Center)

```
com.library.domain
├── model/          # Entités métier
├── service/        # Services du domaine
├── port/
│   ├── in/        # Ports d'entrée (API)
│   └── out/       # Ports de sortie (SPI)
└── exception/     # Exceptions métier
```

### Couche Application

```
com.library.application
├── controller/    # Contrôleurs REST
├── dto/          # Data Transfer Objects
├── mapper/       # Mappers DTO ↔ Domain
└── config/       # Configuration Spring
```

### Couche Infrastructure

```
com.library.infrastructure
├── adapter/
│   ├── in/       # Adaptateurs d'entrée
│   └── out/      # Adaptateurs de sortie
├── repository/   # Implémentations JPA
├── entity/       # Entités JPA
└── mapper/       # Mappers JPA ↔ Domain
```

## 💡 Avantages de cette Architecture

### 1. Séparation des Préoccupations

- **Logique métier** isolée dans le domaine
- **Préoccupations techniques** reléguées aux adaptateurs
- **Faible couplage** entre les couches

### 2. Testabilité Améliorée

- Tests unitaires simples du domaine
- Mocking facile des dépendances externes
- Tests d'intégration ciblés par couche

### 3. Flexibilité et Maintenabilité

- Remplacement facile des adaptateurs
- Évolution indépendante des couches
- Réutilisabilité du domaine

### 4. Évolutivité

- Ajout de nouveaux adaptateurs sans impact sur le domaine
- Support de multiples interfaces (REST, GraphQL, CLI)
- Migration technologique facilitée

## 🔧 Technologies Utilisées

### Framework Principal

- **Spring Boot** : Framework de base
- **Spring Web** : Pour les API REST
- **Spring Data JPA** : Accès aux données

### Outils de Mapping

- **MapStruct** : Mapping automatique entre objets
- **Génération de code** à la compilation

### Base de Données

- **H2** : Base de données en mémoire pour développement
- **Scripts SQL** : Initialisation des données

### Outils de Build

- **Maven** : Gestion de projet multi-modules
- **Java 11** : Version du JDK

## 📝 Patterns et Principes Appliqués

### Domain-Driven Design (DDD)

- **Entités** : Objets avec identité
- **Value Objects** : Objets immuables sans identité
- **Aggregates** : Clusters d'entités liées
- **Repository Pattern** : Abstraction de la persistance

### SOLID Principles

- **Single Responsibility** : Chaque classe a une responsabilité unique
- **Dependency Inversion** : Dépendance vers les abstractions
- **Interface Segregation** : Interfaces spécifiques aux clients

### Clean Architecture

- **Règle de Dépendance** : Les dépendances pointent vers l'intérieur
- **Indépendance des Frameworks** : Le domaine ne dépend d'aucun framework
- **Testabilité** : Architecture favorisant les tests

## 🏃‍♂️ Flux d'Exécution Typique

### Requête Entrante (Exemple : GET /books)

1. **Contrôleur REST** reçoit la requête HTTP
2. **Mapper DTO** convertit les paramètres en objets domaine
3. **Service Application** orchestre les opérations métier
4. **Port SPI** (BookRepository) récupère les données
5. **Adaptateur Sortie** exécute la requête en base
6. **Mapper Domain** convertit les entités JPA en objets domaine
7. **Service retourne** les résultats au contrôleur
8. **Mapper DTO** convertit en DTOs de réponse
9. **Contrôleur** retourne la réponse HTTP

## ⚠️ Considérations et Défis

### Complexité Initiale

- Plus de code à écrire initialement
- Courbe d'apprentissage pour l'équipe
- Multiple mappings entre couches

### Gestion des Transactions

Une question importante se pose concernant la frontière transactionnelle : où placer l'annotation @Transactional dans l'architecture hexagonale ? 

**Solutions recommandées :**
- Placer `@Transactional` sur les services d'application
- Éviter les transactions dans le domaine pur
- Gérer les transactions dans les adaptateurs d'entrée

### Performance

- Overhead du mapping entre couches
- Indirection supplémentaire
- À évaluer selon le contexte

## 🔍 Bonnes Pratiques

### 1. Isolation du Domaine

- Aucune dépendance externe dans le domaine
- Exceptions métier spécifiques
- Validation des règles de gestion

### 2. Naming Conventions

- Suffixe "Port" pour les interfaces
- Suffixe "Adapter" pour les implémentations
- Préfixe selon le type (Driving/Driven)

### 3. Configuration

- Utilisation de `@Configuration` pour l'assemblage
- Injection de dépendance explicite
- Éviter `@Component` dans le domaine

### 4. Tests

- Tests unitaires du domaine sans dépendances
- Tests d'intégration par adaptateur
- Tests end-to-end pour les flux complets

## 📚 Ressources Complémentaires

### Articles de Référence

- [Article original d'Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [Clean Architecture par Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

### Projets Similaires

- [Netflix's Hexagonal Architecture](https://netflixtechblog.com/ready-for-changes-with-hexagonal-architecture-b315ec967749)
- [Autres implémentations Spring Boot](https://github.com/topics/hexagonal-architecture?l=java)

## Conclusion

L'architecture hexagonale, bien qu'initialement plus complexe, apporte une valeur considérable pour des projets destinés à évoluer et à être maintenus sur le long terme. Elle favorise la qualité du code, la testabilité et la flexibilité technique, des atouts essentiels pour le développement d'applications robustes et évolutives.
