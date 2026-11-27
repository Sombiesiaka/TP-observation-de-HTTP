# COMPTE RENDU
## TP : Observer HTTP du navigateur à Wireshark

**Nom et prénom : SOMBIE SIAKA** 
**Filière : ING 2**
**Date : 22/11/2026**

---

# 1. Objectif du TP

L'objectif de ce TP est d'observer les échanges HTTP à deux niveaux :
- Dans le navigateur avec l'outil Réseau.
- Dans Wireshark avec l'analyse des paquets réseau.

# 2. Observation HTTP dans le navigateur

##  Étape 1 — Une requête simple

| Élément à relever | Valeur observée |
|---|---|
| Méthode | GET |
| URL complète | 
http://localhost/tp-observer-http/formulaire.php |
| Code de statut | 200 OK |
| Version HTTP | HTTP/1.1 |
| Host | localhost |
| User-Agent | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/157.0.0.0 Safari/537.36 |
| Content-Type | text/html; charset=UTF-8|
| Content-Length | 387 |
| Server | Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.3.36|
| Durée totale | 8,80 ms  |

## 2.2 Étape 2 — Envoyer en GET
 
'http://localhost/tp-observer-http/formulaire.php?nom=SOMBIE' : le nom est dans l'URL, PHP le lit dans `$_GET['nom']`, la page affiche « Bonjour SOMBIE » (Content-Length passe de 387 à 393).

## 2.3 Étape 3 — Envoyer en POST


Host: localhost
Content-Length: 392
Content-Type: application/x-www-form-urlencoded


## 2.4 Étape 4 — Une erreur 404

'http://localhost/tp-observer-http/absent.php'
Code d'état : 404 Not Found 
![capture 1](image.png)


## 2.5 Étape 5 — Une redirection 

Code d'état : 302 Found
Location : formulaire.php

Le navigateur lit `Location` et fait de lui-même une **seconde requête** `GET http://localhost/tp-observer-http/formulaire.php` qui renvoie 200. Il y a donc deux allers-retours, et l'utilisateur ne voit que la page finale.

## 2.6 Étape 6 — Le cache (304)

Premier chargement de `index.html` : 200 avec `Last-Modified: Sat, 21 Nov 2026 08:41:53 GMT` et `ETag: "12c-660c55529d9fc"`. 
Rechargement avec `If-Modified-Since: Sun, 22 Nov 2026 11:25:20 GMT` → **304 Not Modified**, sans corps : le serveur confirme que la copie du navigateur est encore bonne


## 2.7 Étape 7 — Un vrai site

https://fr.wikipedia.org/wiki/Wikip%C3%A9dia:Accueil_principal

Protocole : h2
nombre de requêtes : 44 requêtes
volume transféré : 813 ko transféré(s)
temps de chargement complet : 33,38 s



# 3. Analyse avec Wireshark

## 3.1 Filtre `http` (étape 3)

![Filtre](image-1.png)

## 3.2 Lecture des couches 


| Couche | Ligne dans Wireshark | Information relevée (paquet 4) |
|---|---|---|
| Accès réseau | *Null/Loopback* | Famille IPv6 (24) |
| Internet | *Internet Protocol Version 6* | Source `::1`, destination `::1` |
| Transport | *Transmission Control Protocol* | Port source 53721, port destination 80 |
| Application | *Hypertext Transfer Protocol* | `GET /observe_http/formulaire.php HTTP/1.1`, en-têtes `Host`, `User-Agent`, `Accept`, `Cache-Control` |


## 3.3 Connexion TCP (étape 5)

![poignée de main TCP](image-2.png)

![Après la reponse](image-3.png)

![dialogue client-serveur](image-4.png)


## 3.4 Flux TCP suivi (étape 6)

![Flux TCP](image-5.png)

## 3.5 Formulaire POST en clair (étape 7)

![Formulaire POST en clair](image-6.png)


## 3.6 DNS (étape 8)

Capture sur le Wi-Fi pendant `nslookup www.wikipedia.org` :

- requête `Standard query 0x0002 A www.wikipedia.org` envoyée au résolveur (la box) ;
- réponse : `CNAME dyna.wikimedia.org`, `A 185.15.59.224` ;
- requête `AAAA` aussi, réponse `2a02:ec80:300:ed1a::1`.

C'est ce qu'affiche `nslookup` (alias `www.wikipedia.org`, nom `dyna.wikimedia.org`, deux adresses).

## 3.7 HTTPS (étape 9)## 3.6 DNS (étape 8)

Capture sur le Wi-Fi pendant `nslookup www.wikipedia.org` :

- requête `Standard query 0x0002 A www.wikipedia.org` envoyée au résolveur (la box) ;
- réponse : `CNAME dyna.wikimedia.org`, `A 185.15.59.224` ;
- requête `AAAA` aussi, réponse `2a02:ec80:300:ed1a::1`.

C'est ce qu'affiche `nslookup` (alias `www.wikipedia.org`, nom `dyna.wikimedia.org`, deux adresses).

## 3.7 HTTPS (étape 9)

Capture de `curl https://fr.wikipedia.org` (même fichier) :

- **Client Hello** : extension *server_name* = `fr.wikipedia.org` (SNI) : le nom du site reste visible ;
- ensuite *Server Hello*, puis uniquement des paquets **Application Data** (TLS 1.3) : on ne voit ni l'URL complète, ni les en-têtes, ni le contenu ;
- restent visibles : adresses IP (192.168.1.20 → 185.15.59.224), port 443, volume et rythme des échanges.

Capture de `curl https://fr.wikipedia.org` (même fichier) :

- **Client Hello** : extension *server_name* = `fr.wikipedia.org` (SNI) : le nom du site reste visible ;
- ensuite *Server Hello*, puis uniquement des paquets **Application Data** (TLS 1.3) : on ne voit ni l'URL complète, ni les en-têtes, ni le contenu ;
- restent visibles : adresses IP (192.168.1.20 → 185.15.59.224), port 443, volume et rythme des échanges.



# 4. Questions

**1. Pourquoi HTTP est-il sans état ? Comment le serveur reconnaît-il un visiteur ?**
Chaque requête est traitée indépendamment : le serveur ne garde pas de mémoire de la précédente (chaque échange du 3.1 est autonome). Pour reconnaître un visiteur, le serveur lui donne un identifiant (cookie `Set-Cookie`, par exemple `PHPSESSID`) que le navigateur renvoie à chaque requête ; l'état est stocké côté serveur (session) ou dans un jeton.

**2. Où sont les données en GET ? en POST ? L'une est-elle sûre sans HTTPS ?**
GET : dans l'URL (`?nom=Alice`, ligne de requête). POST : dans le corps de la requête. Aucune n'est sûre sans HTTPS : la capture du 3.5 montre le corps POST lisible en clair. POST évite seulement l'historique, les favoris et les journaux d'URL.

**3. Que contient la réponse à `HEAD` ?**
Seulement la ligne de statut et les en-têtes (`200 OK`, `Content-Type`, `Server`, …), **sans corps**. Test : `curl.exe -I http://localhost/observe_http/formulaire.php` → `HTTP/1.1 200 OK`, `Server: Apache/2.4.65…`, `Content-Type: text/html; charset=UTF-8`, aucun HTML. (Pour une page PHP, `Content-Length` n'est pas fourni sur HEAD.)

**4. Combien de paquets pour ouvrir une connexion TCP ?**
Trois : `SYN` (le client demande à ouvrir et propose son numéro de séquence), `SYN-ACK` (le serveur accepte et propose le sien), `ACK` (le client confirme). Voir 3.3.

**5. Que montre Wireshark pour un site HTTPS, qu'est-ce qui est caché ?**
Visible : adresses IP, ports, poignée de main TCP/TLS, nom du site (SNI), tailles et horaires des paquets, requêtes DNS. 
Caché : URL complète, méthode, en-têtes, cookies, données de formulaire, contenu des pages (Application Data chiffrées).




