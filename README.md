# lab3
proxy


<img width="808" height="163" alt="Capture d&#39;écran 2026-02-18 213139" src="https://github.com/user-attachments/assets/b54f5123-1878-4f38-90a2-8d2d54a1e873" />

Observation :
La machine hôte possède l’adresse IPv4 192.168.100.233 sur le réseau local avec passerelle 192.168.100.1.

Interprétation :
Cette adresse sera utilisée par l’émulateur Android pour envoyer son trafic vers Burp Suite via un proxy manuel.

Risque potentiel :
Aucun — information de configuration réseau uniquement.
Cependant, une mauvaise IP empêcherait l’interception du trafic.

<img width="1343" height="731" alt="Capture d&#39;écran 2026-02-18 211816" src="https://github.com/user-attachments/assets/d2e54ef4-5461-44c0-9643-a2a6b9dc721e" />

Observation :
Burp Suite écoute sur :

127.0.0.1:8080

0.0.0.0:8081 (accessible depuis le réseau)

Interprétation :
Le port 8081 permet à l’émulateur (machine différente logiquement) d’envoyer ses requêtes vers Burp.

Risque potentiel :
Si ce port est exposé sur un vrai réseau → interception possible par un tiers (proxy ouvert).

<img width="384" height="588" alt="Capture d&#39;écran 2026-02-18 212550" src="https://github.com/user-attachments/assets/4889c9eb-ca20-4a14-84e5-bed12d46869b" />

Observation :
Le Wi-Fi Android est configuré en proxy manuel :

Host : 192.168.100.233

Port : 8081

Interprétation :
Tout le trafic HTTP/HTTPS du navigateur passe désormais par Burp Suite.

Risque potentiel :
Un utilisateur connecté à un faux Wi-Fi configuré de la même manière pourrait subir une attaque Man-in-the-Middle.

<img width="368" height="822" alt="Capture d&#39;écran 2026-02-18 212012" src="https://github.com/user-attachments/assets/a050713e-0e1b-4794-bb21-67e9f799edf6" />

Observation :
Un certificat CA utilisateur est installé dans Android.

Interprétation :
Android autorise maintenant Burp à déchiffrer les connexions HTTPS (inspection TLS).

Risque potentiel :
Toute application sans certificate pinning devient interceptable → compromission possible des données chiffrées.

<img width="1581" height="883" alt="Capture d&#39;écran 2026-02-18 211655" src="https://github.com/user-attachments/assets/7cef0189-a2b4-4e55-a30f-bde0861be091" />

Observation :
Plusieurs requêtes HTTP/HTTPS sont visibles (Google, YouTube).
Méthode : GET
Headers visibles : User-Agent, Accept, Host

Interprétation :
Le proxy intercepte correctement le trafic du navigateur Android.

Risque potentiel :
Un attaquant pourrait analyser :

navigation utilisateur

fingerprint appareil

comportement réseau

<img width="1217" height="252" alt="Capture d&#39;écran 2026-02-18 213600" src="https://github.com/user-attachments/assets/084b478e-2a4d-46ae-aed6-ceeecdb01d0c" />

Observation :
Une requête POST contient un paramètre key=AIza... directement dans l’URL.

Interprétation :
Une clé API est transmise côté client et visible en clair dans la requête.

Risque potentiel :

Vol de clé API

Abus de service

Facturation frauduleuse

Reverse engineering facilité

<img width="366" height="728" alt="Capture d&#39;écran 2026-02-18 213107" src="https://github.com/user-attachments/assets/10402e6f-3625-435a-8764-bc93042ff5e9" />

Observation :
Le certificat CA Burp précédemment installé a été supprimé du magasin de certificats utilisateur Android.

Interprétation :
L’appareil ne fait plus confiance à l’autorité de certification contrôlée par l’attaquant (proxy).
Les connexions HTTPS ne peuvent plus être déchiffrées par Burp.

Risque réduit :

Empêche l’interception TLS

Bloque les attaques Man-in-the-Middle basées sur un CA malveillant

Restaure la chaîne de confiance standard Android

Point de sécurité :
La suppression d’un certificat utilisateur inconnu est une bonne pratique après un test ou lors d’une connexion à un réseau non fiable.


<img width="367" height="820" alt="Capture d&#39;écran 2026-02-18 213118" src="https://github.com/user-attachments/assets/59e18600-af95-4807-b993-6bbf983a56c0" />

