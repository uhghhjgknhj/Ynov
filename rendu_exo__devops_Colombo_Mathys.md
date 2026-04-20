Compte rendu - Mathys COLOMBO - B3 INFRA
### Exercices Docker — Formation pratique


## Partie 1 — Les bases (Exercices 1 à 5) 

# Exercice 1 — Premier contact avec Docker

1.3 : docker ps 

1.4 : On tombe sur la page "Welcome to nginx!", celle par défaut (« Welcome to nginx! »).

1.6 : docker ps montre seulement ce qui tourne. docker ps -a affiche aussi les conteneurs arrêtés. Du coup on voit bien mon-nginx en statut Exited après le stop. 

1.8 : docker run -d --rm --name mon-nginx -p 8080:80 nginx:alpine
Avec --rm, le conteneur est supprimé tout seul dès qu'il s'arrête. 

# Exercice 2 — Construire sa première image avec un Dockerfile

2.5 : La taille de mon-site:v1 est presque la même que nginx:alpine. Normal, j'ai juste rajouté un petit fichier HTML par-dessus. L'écart fait quelques Ko, pas plus.

2.6 : Par rapport à l'image de base, il y a 2 layers en plus : un pour le COPY, un pour le EXPOSE.

2.7 : Quand je rebuild après avoir modifié index.html :
FROM nginx:alpine → pris dans le cache rien n'a changé
COPY index.html ... → refait, parce que le fichier est différent
EXPOSE 80 → refait aussi mais c'est instantané

# Exercice 3 — Volumes et persistance des données 

3.1 : Le fichier test.txt n'existe plus dans le deuxième conteneur. C'est logique : avec --rm, le premier conteneur a été détruit avec tout son filesystem. Le deuxième part d'une image neuve, donc rien à l'intérieur.

3.2 : Je modifie index.html sur ma machine, je rafraîchis le navigateur, et hop, le changement apparaît direct. Pas besoin de redémarrer le conteneur. Le bind mount relie le dossier de l'hôte au dossier du conteneur en temps réel.

3.5 : Le fichier persistant.txt est toujours là dans le deuxième conteneur. Ça prouve que les volumes nommés ont leur propre cycle de vie. Le conteneur qui a écrit dedans peut être supprimé, les données restent dans le volume.

3.6 : Sous Linux, Docker range le volume dans /var/lib/docker/volumes/mes-donnees/_data. Sous Docker Desktop (Mac ou Windows), c'est dans la VM Linux interne de Docker, donc pas accessible aussi facilement.

3.7 : Avant de supprimer : vérifier qu'aucun conteneur ne l'utilise, même arrêté, sinon Docker refuse. Et surtout, sauvegarder ce qui est important parce qu'une fois que c'est supprimé, c'est mort.

# Exercice 4 — Réseaux Docker

4.1 : 
docker network ls


NETWORK ID      NAME            DRIVER           SCOPE
fbab7dc7520e    bridge          bridge           local
86c06605be2e    host            host             local
04884b374642    none            null             local


4.4 : wget me ramène la page d'accueil Nginx. Si ça marche avec le nom serveur-web au lieu d'une IP, c'est parce que sur un réseau bridge custom, Docker fait la résolution DNS tout seul entre conteneurs. Chaque conteneur connecté au réseau peut appeler les autres par leur nom.

4.5 : Ça échoue, wget me sort un "bad address". Deux raisons : d'abord, le réseau bridge par défaut ne fait pas la résolution DNS par nom. Ensuite, de toute façon, client-externe n'est même pas sur mon-reseau, donc il ne peut pas atteindre serveur-web.

4.6 : docker network connect mon-reseau client-externe

# Exercice 5 — Containeriser un serveur Flask 

5.3 : Docker met en cache chaque étape du build. Dès qu'une étape change, toutes celles d'après sont refaites. Donc si on fait COPY avant pip install, la moindre modif du code force à réinstaller toutes les dépendances. En copiant juste requirements.txt en premier, le cache de pip install tient tant que les dépendances n'ont pas bougé. Sur un gros projet ça se sent au build.


5.6 : La valeur affichée est "développement". Ça vient du fallback codé dans app.py : os.environ.get("APP_ENV", "développement"). Si la variable n'est pas définie au lancement du conteneur, Python prend la valeur par défaut du .get().

5.7 : L'image python:3.12-slim fait dans les 130 Mo. Avec Flask dessus, on monte à 150-160 Mo environ.
Deux idées pour faire plus léger :

Partir de python:3.12-alpine à la place, ça tombe vers 50 Mo. Attention quand même, Alpine utilise musl libc au lieu de glibc, certaines libs Python avec du code compilé peuvent refuser de s'installer.
Faire un multi-stage build : une première étape pour installer les dépendances, une deuxième qui ne copie que ce qu'il faut pour faire tourner l'app. Ça permet de ne pas embarquer pip et tout le bazar de compilation dans l'image finale.
J'ai aussi vu passer distroless et pip wheel, mais je n'ai pas testé.



COLOMBO Mathys 
