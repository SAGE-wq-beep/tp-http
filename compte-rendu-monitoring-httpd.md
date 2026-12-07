# Compte rendu — Observation et analyse du trafic HTTP

## 1. Objectif du TP

L'objectif de ce TP est d'observer et d'analyser les échanges HTTP entre un navigateur web et un serveur à l'aide des outils de développement du navigateur et de Wireshark.

Nous avons également étudié les requêtes DNS et les communications HTTPS/TLS.

## 2. Observation HTTP avec les outils de développement du navigateur

### 2.1. Requête GET

Nous avons utilisé le fichier `formulaire.php` pour envoyer une requête GET avec le nom Salif.

Résultats observés :
- Méthode : GET
- URL : `http://localhost/tp-http/formulaire.php?nom=Salif`
- Code de statut : 200 OK
- Adresse distante : `[::1]:80`
- Temps mesuré : 20,98 ms

La méthode GET transmet les paramètres dans l'URL.
**Tableau 1 — Observation de la requête GET**

| Élément à relever | Valeur observée |
|---|---|
| Méthode | GET |
| URL complète | http://localhost/tp-http/formulaire.php?nom=Salif |
| Code de statut | 200 OK |
| Host | localhost |
| User-Agent | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 |
| Content-Type (réponse) | text/html; charset=UTF-8 |
| Content-Length | 438 |
| Server | Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12 |
| Durée totale | 20,98 ms |
### 2.2. Requête POST

Nous avons ensuite utilisé le formulaire POST.

Résultats observés :
- Méthode : POST
- Ressource : `/tp-http/formulaire.php`
- Code de réponse : 200 OK
- Type de contenu : `application/x-www-form-urlencoded`
- Donnée transmise : `nom=Salif`

Contrairement à GET, les données du formulaire POST sont transmises dans le corps de la requête.

### 2.3. Erreur 404

Nous avons demandé une page inexistante :

`http://localhost/tp-http/page-inexistante.php`

Le serveur a retourné le code **404 Not Found**, indiquant que la ressource demandée n'existe pas.

### 2.4. Redirection HTTP

Nous avons créé le fichier `redirige.php` avec une redirection vers `formulaire.php`.

Le navigateur a reçu une réponse **302 Found**, puis a été redirigé vers la page demandée.

### 2.5. Mise en cache HTTP

Nous avons créé et testé le fichier `cache.html`.

- Premier chargement : 200 OK
- Après actualisation : 304 Not Modified

Le code 304 indique que la ressource n'a pas besoin d'être retransmise et que le navigateur peut réutiliser sa version en cache.

### 2.6. Observation d'un site réel

Nous avons visité Wikipédia et observé les informations suivantes dans l'onglet Network :

- Nombre de requêtes : 14
- Données transférées : 3,9 kB
- Ressources chargées : 600 kB
- Durée de chargement : 10,91 s
- DOMContentLoaded : 402 ms
- Protocoles observés : HTTP/2 (h2) et HTTP/3 (h3)

## 3. Analyse du trafic avec Wireshark

### 3.1. Capture HTTP

Nous avons utilisé l'interface loopback de Wireshark afin de capturer les communications locales avec le serveur XAMPP.

Le filtre de capture utilisé était :

`tcp port 80`

Le filtre d'affichage utilisé était :

`http`

Nous avons observé :
- Une requête GET vers `formulaire.php`.
- Une réponse HTTP `200 OK`.
- Une requête POST vers `formulaire.php`.
- Une réponse HTTP `200 OK`.

Dans la réponse HTTP, nous avons notamment observé le serveur Apache et PHP.

### 3.2. Observation des données POST

Wireshark nous a permis de consulter les données transmises dans le formulaire POST.

Donnée observée :
- Key : `nom`
- Value : `Salif`

Cette observation montre que les données POST peuvent être lisibles lors d'une communication HTTP non chiffrée.

### 3.3. Capture DNS

Nous avons utilisé l'interface Wi-Fi et le filtre d'affichage :

`dns`

Nous avons observé des paquets :
- Standard query
- Standard query response

Nous avons également utilisé la commande :

`nslookup www.wikipedia.org`

Résultats obtenus :
- Serveur DNS : `La_Fibre_Orange.Home`
- Adresse du serveur : `fe80::1`
- Nom résolu : `dyna.wikimedia.org`
- Adresse IPv4 : `185.15.59.224`
- Adresse IPv6 : `2a02:ec80:300:ed1a::1`

Les premières requêtes ont expiré, mais la résolution DNS a finalement abouti.

### 3.4. Capture HTTPS/TLS

Nous avons effectué une capture du trafic HTTPS sur l'interface Wi-Fi.

Le filtre d'affichage utilisé était :

`tls`

Cette capture permet d'observer les échanges du protocole TLS. Contrairement au HTTP non chiffré, le contenu des communications HTTPS est protégé par chiffrement.

### 3.5. Observation des couches dans Wireshark

| Couche | Ligne dans Wireshark | Information relevée |
|---|---|---|
| Accès réseau | Null/Loopback ou Ethernet II | Interface Loopback |
| Internet | Internet Protocol (IPv4 ou IPv6) | IPv6 — Source : ::1 ; Destination : ::1 |
| Transport | Transmission Control Protocol (TCP) | Port source et port destination : TCP — Port source : 50218 ; Port destination : 80 |
| Application | Hypertext Transfer Protocol (HTTP) | Méthode, chemin et en-têtes HTTP : HTTP — Méthode : GET ; Chemin : /tp-http/formulaire.php ; Version : HTTP/1.1 |

### 3.6. Établissement de la connexion TCPs

Client (port 50218)                 Serveur (port 80)
        |                                  |
        |------------- SYN -------------->|
        |<------------ SYN, ACK -----------|
        |------------- ACK -------------->|
        |                                  |
        |          Connexion établie       |

        ![Capture du flux TCP dans Wireshark](capture-flux-tcp.png)
. Établissement d'une connexion TCP

L'établissement d'une connexion TCP repose sur une procédure appelée *Three-Way Handshake*.

Elle comporte trois étapes :

1. SYN : le client demande l'établissement d'une connexion.
2. SYN-ACK : le serveur accepte la demande et répond.
3. ACK : le client confirme la réception de la réponse.

Cette procédure permet d'établir une connexion TCP avant l'échange des données.

## 5. Réponses aux questions

### 5.1. Pourquoi dit-on que HTTP est un protocole sans état ?

HTTP est dit sans état parce que chaque requête est traitée indépendamment. Le serveur ne conserve pas automatiquement la mémoire des requêtes précédentes d'un même client.

### 5.2. Comment un serveur peut-il reconnaître une session utilisateur ?

Un serveur peut utiliser des cookies et des identifiants de session afin de reconnaître un utilisateur entre plusieurs requêtes.

### 5.3. Quelle est la différence entre GET et POST ?

GET transmet généralement les paramètres dans l'URL, tandis que POST transmet les données dans le corps de la requête.

POST n'est pas automatiquement sécurisé : sans HTTPS, les données peuvent être interceptées et lues.

### 5.4. Pourquoi utilise-t-on HEAD ?

La méthode HEAD permet de demander les en-têtes d'une ressource sans télécharger son corps. Elle permet notamment de vérifier les informations d'une ressource sans récupérer son contenu complet.

Le test réalisé avec la commande `curl.exe -I http://localhost/tp-http/formulaire.php` a renvoyé le statut `HTTP/1.1 200 OK`. Seuls les en-têtes HTTP ont été affichés, sans le corps HTML de la page.

### 5.5. Quels sont les trois paquets du TCP Three-Way Handshake ?

Les trois paquets sont :
- SYN
- SYN-ACK
- ACK

Le rôle de chaque paquet est le suivant :

- SYN : le client demande l'établissement d'une connexion.
- SYN-ACK : le serveur accepte la demande et répond au client.
- ACK : le client confirme la réception de la réponse du serveur.

Ces trois échanges permettent d'établir la connexion TCP avant le transfert des données.

### 5.6. Quelles informations restent visibles avec HTTPS ?

Même avec HTTPS, certaines informations réseau restent observables, notamment les adresses IP, les ports et certaines métadonnées TLS.

En revanche, le contenu HTTP transmis est chiffré et ne peut normalement pas être lu directement dans une capture réseau ordinaire.

Lors de l'établissement d'une connexion TLS, le message Client Hello peut révéler le nom du serveur grâce au champ SNI (Server Name Indication), ainsi que certaines informations sur la négociation TLS. Les données Application Data restent chiffrées.

## 6. Conclusion

Ce TP nous a permis de manipuler les requêtes HTTP GET et POST, d'observer les codes de réponse HTTP, les redirections et la mise en cache.

Nous avons également utilisé Wireshark pour capturer et analyser les communications HTTP, DNS et HTTPS/TLS.

Ces manipulations nous ont permis de mieux comprendre le fonctionnement des échanges entre un navigateur, un serveur web et les différents protocoles réseau.

## 7. Fichiers de capture

Les captures réalisées pendant le TP sont :

- `capture-http.pcapng`
- `capture-dns.pcapng`
- `capture-tls.pcapng`

Les captures d'écran des manipulations sont à joindre au présent compte rendu.