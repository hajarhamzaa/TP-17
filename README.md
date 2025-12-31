# TP 17 : Comparaison JSON, XML et Protobuf avec Node.js

Ce projet Node.js illustre la sérialisation et la désérialisation de données en utilisant trois formats différents : JSON, XML et Protocol Buffers (Protobuf). L'objectif est de comparer la taille des fichiers générés et les performances (temps d'encodage/décodage) de chaque format.

## Objectifs Pédagogiques

À travers ce laboratoire, vous êtes capable de :
*   Mettre en place un projet Node.js pour des tests de sérialisation.
*   Utiliser `JSON.stringify` et `JSON.parse` pour le format JSON.
*   Utiliser la bibliothèque `xml-js` pour la conversion JSON ↔ XML.
*   Définir un schéma Protobuf (`.proto`).
*   Utiliser `protobufjs` pour encoder et décoder des données Protobuf.
*   Comparer les tailles de fichiers et les performances de chaque format.

## Prérequis

*   Node.js (v14+ recommandé)
*   Un éditeur de code

## Installation

1.  **Cloner ou télécharger** ce dépôt (ou créer les fichiers manuellement comme détaillé dans le TP).
2.  **Naviguez** dans le répertoire du projet depuis votre terminal :
    ```bash
    cd C:\Users\hajar\Desktop\TP 17  Comparer JSON, XML et Protobuf avec Node.js
    ```
    (Vérifiez ce chemin d'accès, il peut varier si vous avez déplacé le dossier.)
3.  **Installez les dépendances** nécessaires :
    ```bash
    npm install xml-js protobufjs
    ```

## Structure du Projet

*   `employee.proto`: Définit le schéma des données pour Protobuf (messages `Employee` et `Employees`).
*   `index.js`: Le script principal qui effectue la sérialisation, la désérialisation, l'écriture des fichiers et la mesure des performances.
*   `package.json`: Fichier de configuration du projet Node.js.
*   `node_modules/`: Dossier contenant les dépendances installées.
*   `data.json`: Fichier de sortie au format JSON.
*   `data.xml`: Fichier de sortie au format XML.
*   `data.proto`: Fichier de sortie au format binaire Protobuf.

## Exécution

Pour exécuter le laboratoire et voir les résultats :

1.  Assurez-vous d'être dans le répertoire racine du projet dans votre terminal.
2.  Exécutez le script Node.js :
    ```bash
    node index.js
    ```

## Résultats Attendus

Le script affichera dans la console les temps d'encodage/décodage pour chaque format ainsi que la taille des fichiers générés. Voici un exemple de sortie :

```
JSON encode: X.XXXms
JSON decode: Y.YYYms
XML encode: Z.ZZZms
XML decode: A.AAAms
Protobuf encode: B.BBBms
Protobuf decode: C.CCCms
Taille de 'data.json' : 127 octets
Taille de 'data.xml'  : 224 octets
Taille de 'data.proto': 41 octets
```

**Interprétation :**

*   **Taille des fichiers :** Protobuf sera le format le plus compact, suivi de JSON, puis de XML (le plus verbeux).
*   **Performance :** JSON et Protobuf affichent généralement des temps d'encodage et de décodage très rapides, avec Protobuf souvent optimisé pour des performances binaires. XML est généralement plus lent.

Ces observations mettent en évidence l'intérêt de Protobuf pour les communications réseau à haute performance et à faible latence, notamment dans le contexte de gRPC.

