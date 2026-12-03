# Derrière — PC + iPhone

Compteur : https://tocalax.github.io/compteur-derriere/

Micro iPhone : https://tocalax.github.io/compteur-derriere/phone.html

1. Sur PC, cliquer sur « Relier mon iPhone ».
2. Ouvrir la page micro dans Safari sur iPhone et saisir le code affiché sur PC.
3. Cliquer sur « Connecter au PC », puis « Activer le micro iPhone ».
4. Garder les deux pages ouvertes. Le PC conserve les statistiques et les réglages.

Les mots, le délai de combo, la langue et les options sont configurables sur le PC. Les compteurs sont enregistrés localement. Le service public PeerJS assure la signalisation WebRTC ; le navigateur de l’iPhone gère la reconnaissance vocale. Aucun enregistrement audio n’est conservé par cette application. Une connexion directe peut être bloquée par certains réseaux. L’écoute nécessite une page HTTPS, l’autorisation du micro et Safari/Siri disponibles. Les résultats vocaux peuvent manquer ou confondre des mots ; les boutons manuels permettent de corriger.

Le délai de combo est calculé à la réception des détections, la transcription pouvant arriver en bloc. L’écoute s’arrête quand l’iPhone quitte la page ; une coupure de connexion est détectée après environ 9 secondes. Aucun rattrapage des détections perdues n’est effectué.
