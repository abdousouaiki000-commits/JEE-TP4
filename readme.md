# TP Hibernate – Gestion des Machines et des Salles

## 1. Présentation du projet

Ce projet est une application Java utilisant **Hibernate** comme framework ORM (Object Relational Mapping) et **MySQL** comme système de gestion de base de données.
L’objectif du projet est de mettre en place une architecture simple permettant de gérer la persistance de deux entités principales :

* **Salle**
* **Machine**

L’application implémente les opérations **CRUD** (Create, Read, Update, Delete) à travers une architecture organisée en plusieurs couches :

* Couche **Entities** : représente les tables de la base de données
* Couche **DAO** : définit les opérations d’accès aux données
* Couche **Services** : implémente la logique métier
* Couche **Util** : configuration et gestion de Hibernate
* Couche **Test** : permet de tester le fonctionnement de l’application

Hibernate se charge automatiquement de la création et de la mise à jour des tables dans la base de données.

---

# 2. Technologies utilisées

* **Java**
* **Hibernate ORM**
* **MySQL**
* **Maven**
* **JUnit**
* **IntelliJ IDEA**
* **XAMPP (MySQL Server)**

---

# 3. Architecture du projet

La structure finale du projet est organisée comme suit :

```
src
 ├── main
 │   ├── java
 │   │   ├── dao
 │   │   │   └── IDao.java
 │   │   │
 │   │   ├── entities
 │   │   │   ├── Machine.java
 │   │   │   └── Salle.java
 │   │   │
 │   │   ├── services
 │   │   │   ├── MachineService.java
 │   │   │   └── SalleService.java
 │   │   │
 │   │   ├── util
 │   │   │   └── HibernateUtil.java
 │   │   │
 │   │   └── test
 │   │       └── Test.java
 │   │
 │   └── resources
 │       └── hibernate.cfg.xml
 │
 └── test
     ├── MachineServiceTest.java
     └── SalleServiceTest.java
```

---

# 4. Description des composants

## 4.1 Entities

Les entités représentent les tables de la base de données.

### Salle

Cette classe représente une salle dans laquelle plusieurs machines peuvent être installées.

Attributs principaux :

* id
* code

### Machine

Cette classe représente une machine appartenant à une salle.

Attributs principaux :

* id
* ref
* dateAchat
* salle

Relation :

Une **machine appartient à une seule salle**.

---

# 4.2 DAO

L’interface **IDao** définit les opérations CRUD génériques :

* create()
* update()
* delete()
* findById()
* findAll()

Cette interface est utilisée par les classes de service.

---

# 4.3 Services

Les services implémentent la logique métier et utilisent Hibernate pour accéder à la base de données.

### SalleService

Permet de gérer les opérations liées aux salles :

* création d’une salle
* modification
* suppression
* recherche par id
* récupération de toutes les salles

### MachineService

Permet de gérer les machines :

* création d’une machine
* modification
* suppression
* recherche par id
* recherche par intervalle de date

---

# 4.4 HibernateUtil

Cette classe est responsable de :

* charger la configuration Hibernate
* créer la **SessionFactory**
* fournir les sessions pour accéder à la base de données

La configuration se trouve dans le fichier :

```
hibernate.cfg.xml
```

---

# 5. Configuration de Hibernate

Le fichier **hibernate.cfg.xml** contient les informations nécessaires pour se connecter à la base de données MySQL.

Exemple de configuration :

```
hibernate.connection.driver_class = com.mysql.cj.jdbc.Driver
hibernate.connection.url = jdbc:mysql://localhost:3306/base
hibernate.connection.username = root
hibernate.connection.password =
hibernate.dialect = org.hibernate.dialect.MySQL8Dialect
hibernate.hbm2ddl.auto = update
```

La propriété **hibernate.hbm2ddl.auto = update** permet à Hibernate de créer automatiquement les tables.

---

# 6. Base de données

La base de données utilisée est :

```
base
```

Elle doit être créée dans **phpMyAdmin** avant l’exécution du projet.

Une fois le projet exécuté, Hibernate crée automatiquement les tables :

* machine
* salle

---

# 7. Tests du projet

Le projet contient des tests unitaires utilisant **JUnit**.

### SalleServiceTest

Teste les fonctionnalités suivantes :

* création d’une salle
* recherche par id
* mise à jour
* suppression
* récupération de toutes les salles

### MachineServiceTest

Teste :

* création d’une machine
* recherche par id
* mise à jour
* suppression
* recherche des machines entre deux dates

---

# 8. Exécution du projet

Pour exécuter le projet :

1. Démarrer **MySQL dans XAMPP**
2. Créer la base de données :

```
base
```

3. Ouvrir le projet dans **IntelliJ**
4. Lancer la classe :

```
Test.java
```

ou exécuter les **tests JUnit** :

```
MachineServiceTest
SalleServiceTest
```

---

# 9. Résultat attendu

Après l’exécution :
[Screen Recording 2026-03-10 180701.mp4](../../Videos/Screen%20Recordings/Screen%20Recording%202026-03-10%20180701.mp4)
//
[Screen Recording 2026-03-10 180827.mp4](../../Videos/Screen%20Recordings/Screen%20Recording%202026-03-10%20180827.mp4)
//
[Screen Recording 2026-03-10 180920.mp4](../../Videos/Screen%20Recordings/Screen%20Recording%202026-03-10%20180920.mp4)
* Hibernate se connecte à MySQL
* Les tables sont créées automatiquement
* Les opérations CRUD fonctionnent correctement
* Les tests JUnit passent avec succès

Exemple de résultat :

```
Tests run: 10
Passed: 10
Failed: 0
```

---

# 10. Conclusion

Ce projet permet de comprendre les concepts fondamentaux de Hibernate :

* configuration de Hibernate
* mapping objet-relationnel
* gestion des entités
* implémentation des opérations CRUD
* architecture en couches (DAO / Service / Util)
* utilisation des tests unitaires

L’utilisation de Hibernate facilite la gestion de la persistance des données en évitant l’écriture de requêtes SQL complexes.
