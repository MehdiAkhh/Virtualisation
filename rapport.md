# Rapport — Déploiement d'une Application Web dans un cluster de 3 serveurs

**Nom :** o22507893  
**Date :** 2026-04-03

---

## Phase 1 : Préparation de l'Infrastructure et Docker Registre

### Étape 1 : Connexion aux VM

> *Capture d'écran : résultat de `ssh manager1` et `ssh worker1` et `ssh worker2`*

<!-- insérez vos captures ici -->

### Étape 2 : Construction de l'image Docker

> *Capture d'écran : `docker image build` et `docker run web_api_application` + `curl` de test*

<!-- insérez vos captures ici -->

**Question : Est-ce que l'application est dans les workers, pourquoi ? Est-ce que l'application est accessible depuis les workers ? Comment ?**

> L'application n'est pas dans les workers car on l'a lancée manuellement sur manager1 uniquement (`docker run`). Elle est accessible depuis les workers via l'IP de manager1 et le port 8000 exposé, car Docker publie le port sur l'interface réseau de l'hôte.

### Étape 3 : Création d'un Registre Privé

> *Capture d'écran : `docker push` + `curl http://<manager1-ip>:5000/v2/_catalog`*

<!-- insérez vos captures ici -->

**Question : Ca sert à quoi un registre privé ? Pourquoi est-il important dans un environnement de production ?**

> Un registre privé stocke et distribue les images Docker en interne, sans dépendre du Docker Hub public. En production, il est essentiel pour contrôler les versions des images, éviter la dépendance à Internet, garantir la confidentialité du code et distribuer rapidement les images sur tous les nœuds du cluster.

---

## Phase 2 : Déployer l'Application sur Swarm

### Étape 1 : Initialisation de Swarm

> *Capture d'écran : `docker swarm init` + `docker node ls`*

<!-- insérez vos captures ici -->

### Étape 2 : Réseau overlay et volume Redis

> *Capture d'écran : `docker network ls` + `docker volume ls`*

<!-- insérez vos captures ici -->

**Question : Pourquoi est-il important d'utiliser un réseau overlay pour les services de l'application ? Quels sont les avantages par rapport à un réseau bridge ?**

> Un réseau overlay s'étend sur plusieurs hôtes Docker d'un Swarm, permettant aux containers de communiquer entre nœuds de manière transparente et chiffrée. Un réseau bridge est limité à un seul hôte ; il ne peut pas relier des containers sur des machines différentes.

### Étape 3 : Déploiement sur Swarm

> *Capture d'écran : `docker service ls` + `docker service ps flask-app` + `curl` de test*

<!-- insérez vos captures ici -->

**Question : Pourquoi on a besoin de scaler l'application Flask ? Quels sont les avantages de l'équilibrage de charge ?**

> Scaler l'application Flask permet de répartir le trafic sur plusieurs containers (load balancing), d'augmenter la disponibilité (haute disponibilité) et de gérer plus de requêtes simultanées. L'équilibrage de charge assure qu'aucun nœud n'est surchargé.

**Question : Pourquoi on démarre Redis sur un seul nœud avec replica=1 ?**

> Redis est un store clé-valeur avec état. Si on démarrait plusieurs réplicas Redis indépendants, les données ne seraient pas synchronisées entre eux, ce qui causerait des incohérences. Avec replica=1, il y a une seule instance de vérité. La persistance est assurée via un volume Docker.

**Question (finale) : Quels sont les avantages d'utiliser un cluster de plusieurs machines pour déployer votre application ? Quels sont les inconvénients ?**

> **Avantages :** haute disponibilité (tolérance aux pannes d'un nœud), scalabilité horizontale, distribution du trafic.  
> **Inconvénients :** configuration plus complexe, synchronisation d'état plus difficile (ex: Redis), coût infrastructure plus élevé.

---

## Étape finale : Docker Compose

> *Capture d'écran : `docker stack deploy` + `docker service ls` + `curl` de test depuis chaque nœud*

<!-- insérez vos captures ici -->
