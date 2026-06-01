# LAB10 - Laboratoire de Sécurité Android (Instrumentation Frida)

# Objectifs du lab
Installer et vérifier Frida (client, Python et CLI) sur Windows, macOS et Linux.
Déployer et lancer frida-server sur un appareil Android (et options iOS si pertinent).
Établir une connexion et injecter un script minimal pour valider l’environnement.
Diagnostiquer les problèmes courants d’installation.

analyste: chemrari maroua 

## Étape 1 : Installation du client Frida

Le « client » regroupe les outils installés sur votre ordinateur (frida-tools et bibliothèque Python). Il sert à envoyer des scripts d’instrumentation vers l’application cible.

### 1.1. Préparer Python et pip

<img width="592" height="79" alt="Préparation de Python/pip" src="https://github.com/user-attachments/assets/e0623572-1e09-41e5-8e59-4f87f5642dfe" />

*Description de l’image : capture de l’environnement Python/pip prêt à recevoir l’installation de Frida.*

### 1.2. Installer frida et frida-tools

<img width="890" height="455" alt="Installation de frida et frida-tools" src="https://github.com/user-attachments/assets/0328bbf4-396e-44a7-819b-cd27f1c666de" />

*Description de l’image : commandes d’installation de Frida et des outils associés (frida-tools).* 

- Vérifications CLI:

  <img width="379" height="491" alt="Vérification via la CLI Frida" src="https://github.com/user-attachments/assets/552cd10c-035f-46c7-9121-97bb8507fe78" />

  *Description de l’image : vérification que les commandes CLI de Frida fonctionnent correctement.*
  

##  Étape 2 : Installation des outils Android (ADB)

Pour que Frida puisse communiquer avec l’application `LAB10SEC`, il faut configurer le pont de débogage Android (**ADB**).

<img width="419" height="125" alt="Configuration ADB" src="https://github.com/user-attachments/assets/91d44cb2-b80b-4756-9e7e-11ba6c35a1f3" />

*Description de l’image : étape de configuration/validation d’ADB afin de rendre l’appareil accessible depuis le PC.*

## Étape 3 — Récupérer et déployer frida-server (Android)

### 3.1. Identifier l’architecture CPU de l’appareil

<img width="281" height="31" alt="Architecture CPU" src="https://github.com/user-attachments/assets/62c079fc-59d9-4a99-86be-7032e5f39922" />

*Description de l’image : commande permettant d’identifier l’architecture (CPU ABI) utilisée par le téléphone.*

### 3.2. Télécharger frida-server compatible

 -frida-server-17.9.1-android-x86_64.xz
 
### 3.3. Décompresser l’archive téléchargée

<img width="182" height="128" alt="Décompression frida-server" src="https://github.com/user-attachments/assets/f147b808-4c72-45c0-a636-bfdecb02e46d" />

*Description de l’image : extraction de l’archive `.xz` afin d’obtenir le binaire `frida-server`.*

### 3.4. Copier frida-server vers l’appareil Android

<img width="451" height="31" alt="Copie frida-server via ADB" src="https://github.com/user-attachments/assets/c778a346-a781-4b4c-ba95-513c95570e1e" />

*Description de l’image : transfert du binaire frida-server sur le téléphone via ADB.*

### 3.5. Rendre le fichier exécutable

<img width="403" height="38" alt="chmod +x frida-server" src="https://github.com/user-attachments/assets/3a7184c8-1eed-430f-867e-b4e509014936" />

*Description de l’image : commande `chmod` pour rendre frida-server exécutable sur Android.*

### 3.6. Lancer frida-server

<img width="554" height="73" alt="Démarrage frida-server" src="https://github.com/user-attachments/assets/463433d8-7869-4797-a735-273873138762" />

*Description de l’image : lancement de frida-server sur l’appareil Android.*

### 3.7. Vérifier que frida-server est bien actif

<img width="415" height="490" alt="Vérification frida-server" src="https://github.com/user-attachments/assets/e9f5c29f-59fd-4bbc-b4ce-1c51924b68f7" />

*Description de l’image : vérification que le serveur est en cours d’exécution (sortie/état attendu).* 


<img width="550" height="478" alt="Statut de frida-server" src="https://github.com/user-attachments/assets/be534285-ba95-4fb3-a2dd-bef23790e316" />

*Description de l’image : confirmation supplémentaire que le service répond correctement.*


<img width="497" height="32" alt="Contexte de connexion" src="https://github.com/user-attachments/assets/c6dd87d9-f0fa-483c-9039-ee30a8b3589f" />

*Description de l’image : derniers éléments de validation côté appareil/connexion.*


### 3.8. Configurer la redirection de ports ADB

<img width="345" height="72" alt="Redirection de ports ADB" src="https://github.com/user-attachments/assets/942fa00f-dfd5-4c9d-866d-49656c0b0f1c" />

*Description de l’image : configuration du forward TCP pour joindre frida-server depuis le PC.*

## Étape 4 — Test de connexion depuis le PC

<img width="359" height="494" alt="Test connexion Frida" src="https://github.com/user-attachments/assets/895d3fac-17c7-4e7d-8270-df8fee04e0bb" />

*Description de l’image : commande côté PC pour vérifier la connexion à frida-server.*

<img width="371" height="317" alt="Appareil détecté" src="https://github.com/user-attachments/assets/69354a73-7079-48ef-8348-6256931f1b2e" />

*Description de l’image : résultat indiquant que l’appareil cible est bien détecté.*

## Étape 5 — Injection minimale pour valider

### 5.1 Test simple avec l’API Java

<img width="569" height="91" alt="Hook via API Java" src="https://github.com/user-attachments/assets/c7a7c2c6-69a0-40b8-8d82-6fb07e699045" />

*Description de l’image : script Frida utilisant l’API Java pour valider l’injection.*


<img width="289" height="184" alt="Résultat injection Java" src="https://github.com/user-attachments/assets/27ef0652-64ae-491e-b774-9b1c2796a421" />

*Description de l’image : sortie attendue confirmant que le hook Java est actif.*


### 5.2 Test simple avec un hook natif

<img width="256" height="137" alt="Hook natif" src="https://github.com/user-attachments/assets/d76dfed2-e7b3-460a-aa33-16fdc1d228b1" />

*Description de l’image : exemple de hook natif pour valider la partie instrumentation C/C++.*

## Etape 6 : - Explorer la console interactive Frida dans un contexte de sécurité

### 6.1 Vérifier l’architecture du processus

<img width="561" height="49" alt="Architecture du processus" src="https://github.com/user-attachments/assets/a9dfc69c-f50a-4cbd-9625-f245c13f2e50" />

*Description de l’image : commande pour déterminer l’architecture du processus cible (utile pour choisir les bons hooks).* 

### 6.2 Identifier le module principal de l’application

<img width="627" height="198" alt="Module principal" src="https://github.com/user-attachments/assets/a0423212-fd97-4da7-9cab-0679f4a37c40" />

*Description de l’image : identification du module principal chargé par l’application.*

### 6.3 Inspecter une bibliothèque système critique

<img width="798" height="196" alt="Bibliothèque système" src="https://github.com/user-attachments/assets/6cadba61-f744-4646-b942-c158fbe409e6" />

*Description de l’image : inspection d’une bibliothèque système (pour repérer des fonctions/exports exploitables).* 

### 6.4 Vérifier la présence d’une fonction sensible

<img width="925" height="364" alt="Recherche fonction sensible" src="https://github.com/user-attachments/assets/c1915a87-3039-4c0d-94cf-02300e4700a0" />

*Description de l’image : recherche confirmant l’existence d’une fonction critique (ex. API potentiellement sensible).* 

### 6.5 Lister les bibliothèques chargées

<img width="712" height="946" alt="Bibliothèques chargées" src="https://github.com/user-attachments/assets/e55f2596-10d8-4752-bc7f-39ec8b4cc383" />

*Description de l’image : liste des modules/bibliothèques chargées par le processus au moment de l’analyse.*

### 6.6 Lister les threads actifs

<img width="718" height="64" alt="Threads actifs" src="https://github.com/user-attachments/assets/3bb7e3ce-e603-4be2-a8e5-802544377f34" />

*Description de l’image : état des threads en cours d’exécution (utile pour le ciblage et la synchronisation des hooks).* 

## Étape 7 - Observer les bibliothèques de chiffrement, le stockage local et les appels réseau sensibles

#### 7.1 Repérer les bibliothèques liées au chiffrement

<img width="930" height="964" alt="Bibliothèques de chiffrement" src="https://github.com/user-attachments/assets/1549171e-5b76-4ebc-b0bb-0f24208ed722" />

*Description de l’image : repérage des bibliothèques susceptibles d’implémenter le chiffrement (crypto).* 

### 7.2 Vérifier la présence d’une fonction réseau sensible

<img width="925" height="82" alt="Fonction réseau sensible" src="https://github.com/user-attachments/assets/38978ae2-771e-46e4-bc3f-076a9ce5f600" />

*Description de l’image : confirmation de la disponibilité d’une API réseau à surveiller/hooker.*

### 7.3 Installer un hook sur connect

<img width="404" height="173" alt="Hook connect" src="https://github.com/user-attachments/assets/c7bad424-f1da-457f-90cd-b2e0b91ba9ce" />

*Description de l’image : script/hook permettant d’observer l’appel système `connect` lors des connexions réseau.* 

### 7.4 Installer un hook sur send et recv

<img width="413" height="332" alt="Hook send/recv" src="https://github.com/user-attachments/assets/337a964c-bed1-4b07-8e7e-81e978d37de6" />

*Description de l’image : instrumentation de `send` et `recv` pour observer les flux de données réseau (émission/réception).*



