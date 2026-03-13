Étape 1 — Préparer Burp Suite (projet et mode Proxy)
Lancer Burp Suite Community, créer un projet temporaire avec les options par défaut.

Étape 2 — Vérifier le Proxy Listener (adresse et port)
Paramètre	Valeur
<IP_HOTE>	10.203.191.248
<PORT_PROXY>	8080
Listener Burp	0.0.0.0:8080 (All interfaces)
Version Android	Android 16

Étape 3 — Identifier l’adresse réseau de la machine hôte
ipconfig

Étape 4 — Configurer le proxy côté Android Emulator
About emulated device pour noter la version Android.

Étape 5 — Premier test : capturer du HTTP (validation de base)
 Options avancées, définir le proxy en mode Manual avec l'IP hôte et le port Burp.
 
Étape 6 — Lire une requête comme un analyste (sans modification)
HTTP history que les requêtes apparaissent bien

Étape 7 — Interception contrôlée (mode pédagogique)
 Ce qui fonctionne correctement
✔️ Le proxy intercepte bien le trafic
✔️ Les deux ports (8080/8081) capturent les données
✔️ La cible testphp.vulnweb.com est accessible
✔️ Les filtres sont appliqués (CSS/images masqués)
Étape 8 — HTTPS en laboratoire : principe du certificat CA (sans contournement)
observer la requête bloquée dans Burp, puis cliquer Forward et désactiver l'interception.

Étape 9 — Produire un mini-rapport (preuve + contexte)
 Install a certificate, observer les types de certificats disponibles sans en installer.



Élément	Valeur	Observation
Méthode	GET	Page d'accueil
Protocole	HTTPS	Trafic chiffré (cadenas dans Host)
User-Agent	Chrome/145.0.0.0	Navigateur récent sous Windows
Langue	fr-FR,fr;q=0.9	Préférence français
Cookies	Aucun	Pas de session active
IP serveur	44.228.249.3	Résolution DNS réussie
