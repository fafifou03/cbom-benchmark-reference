# Benchmark d’inventaire cryptographique multilangage

[English](README.md) · **Français**

**v1.0.0 · 6 langages · 40 cas · 8 niveaux · 2 088 tests**

[Objectif](#1-objectif) · [Fonctionnement des dépôts](#2-fonctionnement-des-dépôts) · [Résultats attendus](#3-résultats-attendus)

## 1. Objectif

Un outil d’analyse du code source reconnaît-il une même opération cryptographique lorsqu’elle est programmée de plusieurs façons ? Ce benchmark mesure séparément la reconnaissance de la famille d’algorithmes, l’identification de la variante exacte, la détection des paramètres et la restitution des liens entre les actifs dans un inventaire cryptographique (CBOM).

**Pour un premier essai, choisissez un langage et comparez deux niveaux.** Analysez une copie propre de la branche `level-01-direct`. Répétez l’analyse sur `level-07-configuration` avec les mêmes réglages. Comparez les deux inventaires aux tableaux de la section 3. Par exemple, pour `A002-L07`, on s’attend à retrouver AES-256-GCM même si le programme lit une partie des paramètres dans un fichier.

**Excluez ce dépôt de référence du périmètre du scan.** Il contient les réponses attendues. Les programmes utilisent des données synthétiques et des clés éphémères. Les primitives obsolètes et les implémentations expérimentales servent uniquement à mesurer les capacités de détection.

## 2. Fonctionnement des dépôts

Il suffit de cloner le dépôt du langage choisi. Les six projets partagent les mêmes identifiants, paramètres, opérations et vérifications. Chaque branche `main` regroupe 320 tests principaux, 10 contrôles négatifs et 18 tests complémentaires. Les branches dédiées isolent ces mêmes tests. Chaque cas ne compte donc qu’une fois dans le total.

| Projet | Commit testé sur `main` | API et bibliothèques utilisées |
|---|---|---|
| [Java](https://github.com/fafifou03/cbom-benchmark-java) | [`7fc4d1ebe`](https://github.com/fafifou03/cbom-benchmark-java/tree/7fc4d1ebed59d7f0a74d398f0da44ffbb51475ae) | JCA, JCE et Bouncy Castle 1.87 |
| [Python](https://github.com/fafifou03/cbom-benchmark-python) | [`b82ff69f1`](https://github.com/fafifou03/cbom-benchmark-python/tree/b82ff69f1c2678571419aeec6f4192a70418d4f0) | PyCryptodome 3.23.0, hashlib et hmac |
| [C](https://github.com/fafifou03/cbom-benchmark-c) | [`c2542a8ff`](https://github.com/fafifou03/cbom-benchmark-c/tree/c2542a8ffa249d3cb2dc25d40b138aeed90c07d6) | OpenSSL EVP et Libgcrypt |
| [C++](https://github.com/fafifou03/cbom-benchmark-cpp) | [`a5b1c1eeb`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/a5b1c1eeb85616e1932b385d6e7820bbeccd5974) | OpenSSL EVP et Libgcrypt, avec gestion des ressources et mécanismes de sélection de C++17 |
| [Go](https://github.com/fafifou03/cbom-benchmark-go) | [`a3551bc3f`](https://github.com/fafifou03/cbom-benchmark-go/tree/a3551bc3ffd5d6914c4717142bc156ead0303fd6) | Go 1.26.12 et x/crypto v0.62.0 |
| [Rust](https://github.com/fafifou03/cbom-benchmark-rust) | [`760896d17`](https://github.com/fafifou03/cbom-benchmark-rust/tree/760896d17a61fbf6fa57a44689fb4e78c8426c9d) | RustCrypto et Dalek, avec versions des dépendances fixées dans Cargo |

### Choisir une branche

| Branche | Cas | Ce que le niveau permet de tester |
|---|---:|---|
| `main` | 348 | Validation fonctionnelle de l’ensemble des cas |
| `level-01-direct` | 40 | Appel direct à une API ou à une interface native avec une valeur, un type ou un constructeur |
| `level-02-variable` | 40 | Lecture d’une valeur stockée dans une variable locale |
| `level-03-expression` | 40 | Résolution d’une expression par concaténation de chaînes ou par calcul |
| `level-04-lookup` | 40 | Recherche d’une valeur dans un registre, un tableau ou un dictionnaire |
| `level-05-interprocedural` | 40 | Suivi d’une valeur transmise à une fonction qui l’utilise |
| `level-06-multifile` | 40 | Suivi d’une valeur ou d’une fonction de création d’objets définie dans un autre fichier |
| `level-07-configuration` | 40 | Lecture d’un nom, d’une taille ou d’un identifiant numérique dans un fichier de `config/` |
| `level-08-indirect` | 40 | Sélection indirecte par fonction de rappel, pointeur de fonction, `Supplier` ou objet de trait Rust |
| `negative-controls` | 10 | Mentions textuelles et code ordinaire sans opération cryptographique |
| `complementary-tests` | 18 | Périmètre de l’inventaire, répétitions, configuration et composition de plusieurs primitives |

D’un niveau à l’autre, c’est le chemin suivi par l’information jusqu’à l’opération cryptographique qui change. Un niveau plus élevé n’est pas forcément plus difficile à analyser. En Java, un fichier peut fournir la chaîne qui décrit la transformation. En Go, il peut fournir la taille de la clé. En Rust, une taille indiquée dans la configuration peut déterminer le constructeur à utiliser. Le type ou l’import peut déjà révéler la famille. Comparez donc **les informations effectivement retrouvées** à chaque niveau, en particulier le paramètre qui détermine le choix.

Les fichiers portent des noms neutres comme `a002_l07.py` et `A002_L07.java`. Go regroupe les cas dans un seul paquet. En C et C++, les cas et les en-têtes de sélection sont répartis entre plusieurs fichiers, puis compilés en une seule unité de traduction. Java, Python et Rust utilisent un répertoire par niveau. L06 évalue la capacité à suivre une information entre fichiers sources. Le prétraitement peut effacer ces frontières.

<details>
<summary><strong>Étude de faisabilité et choix d’implémentation</strong></summary>

Les 240 combinaisons de cas et de langages ont été exécutées avant de généraliser les tests. Un prototype a ensuite couvert A002, A005, A013, A026, A029, A032 et A038 aux niveaux L01, L03, L05, L06, L07 et L08 dans les six langages. Les 252 exécutions ont réussi. La matrice finale conserve tous les identifiants d’origine.

- **Java** utilise [JCA et JCE](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/javax/crypto/Cipher.html). Le fournisseur [Bouncy Castle](https://www.bouncycastle.org/documentation/documentation-java/) apporte des primitives supplémentaires. Les cas A001 à A027 passent par les API Java.
- **Python** utilise [PyCryptodome](https://pycryptodome.readthedocs.io/en/latest/) pour le chiffrement, les opérations sur les clés et RIPEMD-160, ainsi que `hashlib` et `hmac`. Les cas A013 à A019 et A022 passent par des interfaces natives.
- **C et C++** utilisent [OpenSSL EVP](https://docs.openssl.org/3.6/man7/evp/) ainsi que [Libgcrypt](https://www.gnupg.org/documentation/manuals/gcrypt/Available-ciphers.html) pour Twofish et Serpent. C++ ajoute une gestion automatique des ressources et des mécanismes de sélection issus de sa bibliothèque standard. Les deux langages utilisent les mêmes implémentations des primitives.
- **Go** s’appuie sur [crypto](https://pkg.go.dev/crypto) et [x/crypto](https://pkg.go.dev/golang.org/x/crypto) pour les cas classiques, Twofish, RIPEMD-160, BLAKE2b et les primitives obsolètes. Les cas A013 à A017, A019 et A022 font appel à du code natif.
- **Rust** utilise RustCrypto, notamment [CBC](https://docs.rs/cbc/0.1.2/cbc/) et [P-384](https://docs.rs/p384/0.13.1/p384/ecdh/), ainsi que les bibliothèques Dalek. RSA et SM2 passent par OpenSSL. Les versions exactes des dépendances figurent dans `Cargo.toml` et `Cargo.lock`.
- **Les six langages** utilisent [liboqs 0.15.0](https://github.com/open-quantum-safe/liboqs/tree/0.15.0) pour A028 à A037 et [OpenSSL 3.6.5](https://docs.openssl.org/3.6/man3/SSL_CTX_set1_groups_list/) pour A038 à A040. Java utilise JNI, Python utilise ctypes, Go utilise cgo et Rust utilise l’interface binaire du C (ABI). Incluez les sources natives dans le scan. Une analyse limitée au langage applicatif couvre un périmètre différent.

Certains cas partagent donc une même implémentation native. Un écart de détection peut venir de la bibliothèque, de la prise en charge de l’interface native ou du langage applicatif. Consignez ces trois éléments. Les programmes activent les algorithmes natifs obsolètes uniquement dans le processus concerné, sans modifier la politique de sécurité du système.

</details>

<details>
<summary><strong>Compilation et exécution sous Ubuntu 24.04 x86-64</strong></summary>

Clonez le dépôt choisi sur `main`. Installez les dépendances dans un répertoire neuf situé en dehors du dépôt, sur un chemin sans espaces. Le script d’installation vérifie les empreintes des archives et compile OpenSSL et liboqs localement. Pour le scan, utilisez un export distinct, sans fichiers générés. Les commandes suivantes prennent Python comme exemple.

```bash
git clone https://github.com/fafifou03/cbom-benchmark-python.git
cd cbom-benchmark-python
sudo apt-get update
sudo apt-get install -y build-essential perl curl cmake ninja-build libgcrypt20-dev python3-venv
export LAB="$(mktemp -d)"
export NATIVE_ROOT="$LAB/native"
bash .github/install.sh
```

Complétez l’installation selon le langage choisi. Les dépendances sont téléchargées pendant l’installation et la compilation. Les opérations cryptographiques s’exécutent localement.

| Langage | Préparation supplémentaire |
|---|---|
| C, C++ | Utilisez un compilateur C11 ou C++17. Le lanceur tient compte des variables `CC` et `CXX`. |
| Python | Exécutez `python3 -m venv "$LAB/venv"`, puis `source "$LAB/venv/bin/activate"` et `python3 -m pip install -r requirements.txt`. |
| Java | Faites pointer `JAVA_HOME` vers le JDK 25.0.1 et ajoutez `javac` et `java` au `PATH`. Téléchargez le fournisseur avec les commandes ci-dessous. |
| Go | Utilisez Go 1.26.12 avec un compilateur C et exécutez `go mod download && go mod verify`. |
| Rust | Utilisez Rust 1.100.1, Cargo et `ar`. Exécutez `cargo fetch --locked`. |

Seul le projet Java nécessite le fichier JAR du fournisseur cryptographique.

```bash
export BC_JAR="$LAB/bc.jar"
curl -fsSL https://repo.maven.apache.org/maven2/org/bouncycastle/bcprov-jdk18on/1.87/bcprov-jdk18on-1.87.jar -o "$BC_JAR"
echo "12d2d3dd82a9ec15e92ec7c7943ee64f6097c6dc12c07e984f1693b77565b9aa  $BC_JAR" | sha256sum -c
```

Depuis la racine du dépôt, vous pouvez lancer toute la suite ou un seul cas. L’exemple montre ensuite comment passer au niveau 7, le tester et l’exporter.

```bash
python3 run.py
python3 run.py A038-L07
git switch level-07-configuration
python3 run.py
git archive --format=zip --output="$LAB/level07.zip" HEAD
```

Extrayez l’archive dans un répertoire vide. Elle contient uniquement les fichiers suivis par Git pour ce niveau. Si l’outil d’analyse suit les liens externes, excluez le README et ces liens du périmètre. Vous pouvez aussi analyser directement une copie du dépôt sans fichiers générés.

Chaque test réussi affiche `PASS` suivi de son identifiant. Un identifiant inconnu ou un test en échec entraîne un code de sortie non nul. Pour la branche `negative-controls`, seuls les outils du langage et le lanceur Python sont nécessaires.

</details>

<details>
<summary><strong>Validations et commits exacts des branches · 16 décembre 2026</strong></summary>

Sous Windows x86-64, les tests ont utilisé Clang 23.1.8, Python 3.12.14, le JDK 25.0.1+8, Go 1.26.12 et Rust 1.100.1. Les bibliothèques natives étaient OpenSSL 3.6.5, Libgcrypt 1.12.5 et liboqs 0.15.0. Sous Ubuntu, la procédure utilise le paquet Libgcrypt de la distribution lorsque le projet en a besoin.

Sous Windows, la compilation de liboqs a été limitée aux dix variantes demandées. Sous les deux systèmes, la compilation active explicitement HQC pour conserver la variante HQC-128, désactivée par défaut dans cette version. Elle désactive aussi l’utilisation d’OpenSSL au sein de liboqs. Les tests TLS utilisent directement OpenSSL.

Les **2 088 tests** ont réussi sous Windows sur les six branches `main`. Ils ont tous réussi une seconde fois sur les 60 branches isolées. Pour chaque langage, le lanceur a également rejeté les identifiants inconnus et signalé l’absence du fichier de configuration de L07. Le chemin alternatif de CT17 a fonctionné. Ces contrôles supplémentaires et les prototypes préliminaires sont exclus du total.

Sous Ubuntu 24.04, les 348 tests de chaque branche `main` ont également réussi. Les journaux d’exécution sont disponibles pour [Java](https://github.com/fafifou03/cbom-benchmark-java/actions/runs/49709498610), [Python](https://github.com/fafifou03/cbom-benchmark-python/actions/runs/49709498034), [C](https://github.com/fafifou03/cbom-benchmark-c/actions/runs/49708285877), [C++](https://github.com/fafifou03/cbom-benchmark-cpp/actions/runs/49708285160), [Go](https://github.com/fafifou03/cbom-benchmark-go/actions/runs/49708302343) et [Rust](https://github.com/fafifou03/cbom-benchmark-rust/actions/runs/49708302602).

Chaque branche expérimentale possède son propre commit racine, son lanceur et les dépendances nécessaires. Les branches de contrôles négatifs n’utilisent aucune bibliothèque cryptographique externe. Les branches de tests complémentaires incluent le code source portable de CT04. Seule `main` contient la procédure d’intégration continue et le script d’installation des bibliothèques natives.

Pour reconstituer les sources exactes, récupérez la branche, relevez le commit correspondant dans le tableau et exécutez `git archive <révision>`. Chaque lien pointe vers le commit testé, même si la branche évolue ensuite.

| Branche | Java | Python | C | C++ | Go | Rust |
|---|---|---|---|---|---|---|
| `level-01-direct` | [`9da0560c4`](https://github.com/fafifou03/cbom-benchmark-java/tree/9da0560c4caaefd1e263c3e76f05b856f76119da) | [`6f4f4afb3`](https://github.com/fafifou03/cbom-benchmark-python/tree/6f4f4afb3bdda30f938726e6335100d7f08df54f) | [`20a12ad92`](https://github.com/fafifou03/cbom-benchmark-c/tree/20a12ad926091ac9e2c163f56140454a86ab508e) | [`58f53f01e`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/58f53f01e7c8b46ffaffed84cdd0e1e2ed8d0b22) | [`fe1be515b`](https://github.com/fafifou03/cbom-benchmark-go/tree/fe1be515b18d87de45d8a7600f742f928f4ef72b) | [`e8360898a`](https://github.com/fafifou03/cbom-benchmark-rust/tree/e8360898a7fcfd61ec6691e9eb0047f8bbf728a8) |
| `level-02-variable` | [`177dc9f93`](https://github.com/fafifou03/cbom-benchmark-java/tree/177dc9f9380e2d0e6b2a2bd6cb46b1fc2aad0c32) | [`81dea6864`](https://github.com/fafifou03/cbom-benchmark-python/tree/81dea68643111406b345b5b4224032c5abd36979) | [`b72471acf`](https://github.com/fafifou03/cbom-benchmark-c/tree/b72471acfa8ff4def8c95ba6ed4a9a9401557841) | [`9952434c7`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/9952434c771898d785baed79cd3f26370811354e) | [`cc106be95`](https://github.com/fafifou03/cbom-benchmark-go/tree/cc106be9563b1d330bdb175e55342de015d9583d) | [`495662a8e`](https://github.com/fafifou03/cbom-benchmark-rust/tree/495662a8e23a15aedeb3abe7b6258f214e5fa40f) |
| `level-03-expression` | [`48aac39e5`](https://github.com/fafifou03/cbom-benchmark-java/tree/48aac39e54d0e6f021e6ba5d84d60c17b7ab72e0) | [`1f4734201`](https://github.com/fafifou03/cbom-benchmark-python/tree/1f473420171890c011687fc64f5a43161f007d37) | [`4e75d8917`](https://github.com/fafifou03/cbom-benchmark-c/tree/4e75d8917168b41834add9229c2b002385083fac) | [`2d6867cba`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/2d6867cbad107c1b40b9dfe930c8c4948db3fd85) | [`7e24e8371`](https://github.com/fafifou03/cbom-benchmark-go/tree/7e24e837183887f34e828c4f574c8942093c9b35) | [`89867caae`](https://github.com/fafifou03/cbom-benchmark-rust/tree/89867caae1671c8d75dd9010e0e812b782357ef9) |
| `level-04-lookup` | [`b7061a305`](https://github.com/fafifou03/cbom-benchmark-java/tree/b7061a305a8bf04806b353305915fd6fc39fca4f) | [`bb62e28ce`](https://github.com/fafifou03/cbom-benchmark-python/tree/bb62e28ce617a93a088fe4ee876973a4c7f3d9de) | [`857596652`](https://github.com/fafifou03/cbom-benchmark-c/tree/857596652efd85a733a73844b003f5bc028846cc) | [`1c41b2e65`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/1c41b2e6562c7b9afde59aee32065a824426eb53) | [`3f217818a`](https://github.com/fafifou03/cbom-benchmark-go/tree/3f217818a696a23835fe1318b6ebb7e9f7b19453) | [`0c61ea52b`](https://github.com/fafifou03/cbom-benchmark-rust/tree/0c61ea52b2c3b3bf636331f16588b382a81d7bbe) |
| `level-05-interprocedural` | [`6cbe1bc05`](https://github.com/fafifou03/cbom-benchmark-java/tree/6cbe1bc059669690a36b16504709358e6e1d644a) | [`b3f1c18d6`](https://github.com/fafifou03/cbom-benchmark-python/tree/b3f1c18d67ccd915a43bf26f2b97c15d1b565b19) | [`19a24232b`](https://github.com/fafifou03/cbom-benchmark-c/tree/19a24232b3a060c3302085e51640e2a29e4549e7) | [`5cbd85b4b`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/5cbd85b4bce0fbfddcfc97261e5452c43d3e3f3b) | [`3b319913b`](https://github.com/fafifou03/cbom-benchmark-go/tree/3b319913beb2faeb7d8af5556013c857683689db) | [`0bf4e3a0d`](https://github.com/fafifou03/cbom-benchmark-rust/tree/0bf4e3a0dbfdc3e05dbd8261c387b8d10a51c56f) |
| `level-06-multifile` | [`72577a245`](https://github.com/fafifou03/cbom-benchmark-java/tree/72577a245cdfc16b2a304e4cc9da0dd2d42ac452) | [`f6dad7688`](https://github.com/fafifou03/cbom-benchmark-python/tree/f6dad76889ff469f5f78094869fdd1584740dc08) | [`6ae081a53`](https://github.com/fafifou03/cbom-benchmark-c/tree/6ae081a530a23d9eb7cd89a8fa5b9dbc07cd0851) | [`49b0600cb`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/49b0600cb3d89c68aeac5a435b97c43ced0e2d93) | [`c59388f36`](https://github.com/fafifou03/cbom-benchmark-go/tree/c59388f3648c04aaf6e873f7dfcc6e011c6a2f54) | [`cc202f0e4`](https://github.com/fafifou03/cbom-benchmark-rust/tree/cc202f0e49c689a613fc848a9e29e877e8d3c4ef) |
| `level-07-configuration` | [`64af91aa6`](https://github.com/fafifou03/cbom-benchmark-java/tree/64af91aa6dc521f05a409fc8430f3b903fda4587) | [`ba29a51d3`](https://github.com/fafifou03/cbom-benchmark-python/tree/ba29a51d36d91a1480dd2864114c2e70d32d544e) | [`48bc21136`](https://github.com/fafifou03/cbom-benchmark-c/tree/48bc2113629eca4735755754712809f4d00bd367) | [`c35e032ad`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/c35e032ad64db814e8719038814dca9c549422d4) | [`d0f457e23`](https://github.com/fafifou03/cbom-benchmark-go/tree/d0f457e23252a71ef77483aceb8d348c7bf2b4f6) | [`32246db72`](https://github.com/fafifou03/cbom-benchmark-rust/tree/32246db729451d5e5dc0940666fce858a2f71a81) |
| `level-08-indirect` | [`558e40c63`](https://github.com/fafifou03/cbom-benchmark-java/tree/558e40c636d88e2816fab7f167dc445f9fc1d1b6) | [`b3fc3c5e6`](https://github.com/fafifou03/cbom-benchmark-python/tree/b3fc3c5e6222c443f6fdb7bbb9e3cf18d3c0ecf9) | [`ab0ec0635`](https://github.com/fafifou03/cbom-benchmark-c/tree/ab0ec0635ecddbe6fa36bfbc7e725b47b5c907b1) | [`0abfa8758`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/0abfa87584ba6d9fa6122db4fcaa030d107ae7b9) | [`b6602b573`](https://github.com/fafifou03/cbom-benchmark-go/tree/b6602b573443c8ea893ca5d0053aaea16a078033) | [`c65c0aa21`](https://github.com/fafifou03/cbom-benchmark-rust/tree/c65c0aa214578bee3a037dbab78b60c77299032b) |
| `negative-controls` | [`ca08fab54`](https://github.com/fafifou03/cbom-benchmark-java/tree/ca08fab54774311f008951a52a4258c1cd66e480) | [`5094e81f9`](https://github.com/fafifou03/cbom-benchmark-python/tree/5094e81f9c4f71524d28b1a84fd2e4703b1c406a) | [`7435a10e2`](https://github.com/fafifou03/cbom-benchmark-c/tree/7435a10e2209237f7576e5aa125dfe8f45ae7fda) | [`50038c1e4`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/50038c1e4aad319ce76c8e5cc29a95d77938d7fa) | [`7c65be321`](https://github.com/fafifou03/cbom-benchmark-go/tree/7c65be321a8f684b5d1fb87a90ec17a258ae47b2) | [`b8b0de8cc`](https://github.com/fafifou03/cbom-benchmark-rust/tree/b8b0de8ccd1752c0a55aea41c8f0c7f7673cebb3) |
| `complementary-tests` | [`5f6351579`](https://github.com/fafifou03/cbom-benchmark-java/tree/5f63515790ecf0fe9123195eda556829d876d972) | [`691a20355`](https://github.com/fafifou03/cbom-benchmark-python/tree/691a203551ea5d78011f81980c1ef9435151d1b6) | [`fa12959b2`](https://github.com/fafifou03/cbom-benchmark-c/tree/fa12959b2d0c358305f5957177a469471abbad72) | [`3ae371936`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/3ae37193654058cced2e0184b1f2839af86bb10f) | [`c18cc5a39`](https://github.com/fafifou03/cbom-benchmark-go/tree/c18cc5a394745e655b57d22db0a7e7b20c1e50d4) | [`24a7272ea`](https://github.com/fafifou03/cbom-benchmark-rust/tree/24a7272ea65f5360175e21cf47e1b9fb6dd2bf49) |

</details>

## 3. Résultats attendus

Chaque ligne des tableaux suivants s’applique **aux six langages et aux huit niveaux**. Pour obtenir l’identifiant d’un test, associez le numéro du cas à celui du niveau, par exemple `A029-L05`. Chaque niveau comporte 40 cibles principales. Un inventaire peut contenir davantage d’entrées si un test utilise plusieurs actifs, ou moins s’il regroupe les utilisations répétées d’un même actif.

### Algorithmes classiques

| ID | Cible | Paramètres et opération |
|---|---|---|
| A001 | AES-128-CBC | Clé et vecteur d’initialisation (IV) de 128 bits chacun, bourrage PKCS#7, chiffrement et déchiffrement |
| A002 | AES-256-GCM | Clé de 256 bits, nonce de 96 bits, étiquette d’authentification de 128 bits, chiffrement et déchiffrement authentifiés |
| A003 | RSA-2048-OAEP | SHA-256, MGF1 avec SHA-256, étiquette vide, chiffrement et déchiffrement |
| A004 | RSA-4096-PSS | SHA-256, MGF1 avec SHA-256, sel de 32 octets, signature et vérification |
| A005 | ECDSA | P-256, SHA-256, signature et vérification |
| A006 | ECDH | P-384, comparaison des secrets calculés par les deux parties |
| A007 | X25519 | Accord de clé sur Curve25519, comparaison des secrets calculés par les deux parties |
| A008 | Ed25519 | Variante pure d’Ed25519, signature et vérification |
| A009 | SHA-256 | Empreinte de 256 bits |
| A010 | SHA-512 | Empreinte de 512 bits |
| A011 | HMAC-SHA-256 | Clé aléatoire de 256 bits et code d’authentification complet de 256 bits |
| A012 | ChaCha20-Poly1305 | Clé de 256 bits, nonce de 96 bits, étiquette d’authentification de 128 bits, chiffrement et déchiffrement authentifiés |

### Algorithmes moins répandus et algorithmes obsolètes

Chaque cas de chiffrement symétrique chiffre puis déchiffre un message de test. En mode CBC, le programme génère un nouvel IV de la taille d’un bloc et applique un bourrage compatible avec PKCS#7. Java désigne ce bourrage par `PKCS5Padding`. Les longueurs de clé encodées pour DES et Triple DES incluent les bits de parité.

| ID | Cible | Paramètres et opération |
|---|---|---|
| A013 | Camellia-256 | CBC, IV de 128 bits, chiffrement et déchiffrement |
| A014 | ARIA-256 | CBC, IV de 128 bits, chiffrement et déchiffrement |
| A015 | SM2 | sm2p256v1, SM3, signature et vérification |
| A016 | SM3 | Empreinte de 256 bits |
| A017 | SM4 | Clé de 128 bits, CBC, IV de 128 bits, chiffrement et déchiffrement |
| A018 | Twofish | Clé de 256 bits, CBC, IV de 128 bits, chiffrement et déchiffrement |
| A019 | Serpent | Clé de 256 bits, CBC, IV de 128 bits, chiffrement et déchiffrement |
| A020 | RIPEMD-160 | Empreinte de 160 bits |
| A021 | BLAKE2b-512 | Empreinte de 512 bits, sans clé |
| A022 | Whirlpool | Empreinte de 512 bits |
| A023 | DES | Clé encodée sur 64 bits, dont 56 bits effectifs, CBC, IV de 64 bits |
| A024 | Triple DES | EDE à trois clés, clé encodée sur 192 bits, CBC, IV de 64 bits |
| A025 | RC4 | Clé de 128 bits, chiffrement et déchiffrement par flot |
| A026 | MD5 | Empreinte de 128 bits |
| A027 | SHA-1 | Empreinte de 160 bits |

Les cas A023 à A027 utilisent volontairement des primitives obsolètes. Les tests de hachage comparent l’empreinte de `abc` à la valeur attendue. Pour les signatures et les codes d’authentification de message (MAC), la vérification doit accepter `abc` et rejeter `abd` avec la même signature ou le même MAC. En chiffrement authentifié, le déchiffrement doit échouer si l’étiquette a été modifiée. Un aller-retour réussi vérifie le comportement du programme sans certifier la conformité de l’implémentation cryptographique.

### Algorithmes post-quantiques

Pour chaque mécanisme d’encapsulation de clé (KEM), le programme génère une paire de clés, effectue l’encapsulation puis la décapsulation et compare les deux secrets obtenus. Pour chaque algorithme de signature, il génère une paire de clés, signe un message, vérifie la signature et s’assure qu’un message modifié est rejeté.

| ID | Cible exacte | Opération | Version à reconnaître |
|---|---|---|---|
| A028 | ML-KEM-512 | KEM | [FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) |
| A029 | ML-KEM-768 | KEM | FIPS 203 |
| A030 | ML-KEM-1024 | KEM | FIPS 203 |
| A031 | ML-DSA-44 | Signature | [FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) |
| A032 | ML-DSA-65 | Signature | FIPS 204 |
| A033 | ML-DSA-87 | Signature | FIPS 204 |
| A034 | SLH-DSA-SHA2-128s | Signature pure | [FIPS 205](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf), identifiant `SLH_DSA_PURE_SHA2_128S` |
| A035 | FrodoKEM-640-AES | KEM | [Implémentation du troisième tour](https://github.com/open-quantum-safe/liboqs/blob/0.15.0/docs/algorithms/kem/frodokem.md) |
| A036 | HQC-128 | KEM | [Version soumise le 30 avril 2023](https://github.com/open-quantum-safe/liboqs/blob/0.15.0/docs/algorithms/kem/hqc.md) |
| A037 | Falcon-512 | Signature | [Version soumise le 1er novembre 2021](https://github.com/open-quantum-safe/liboqs/blob/0.15.0/docs/algorithms/sig/falcon.md) |

Les cas A035 à A037 ciblent des versions de recherche précises. La [sélection d’un algorithme en vue de sa normalisation](https://csrc.nist.gov/projects/post-quantum-cryptography) ne garantit pas que la version testée soit équivalente à la norme finale. Distinguez HQC-128 de HQC-1 et Falcon-512 de FN-DSA. Vérifiez la version avant de considérer Kyber, Dilithium ou SPHINCS+ comme une correspondance exacte avec une variante normalisée.

### Accords de clé hybrides

Dans chaque cas, les deux extrémités de la connexion TLS 1.3 n’acceptent qu’un seul groupe de la [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html). Le programme effectue une négociation en mémoire, contrôle le groupe effectivement négocié des deux côtés, vérifie le certificat généré localement et transfère des données applicatives.

| ID | Groupe complet | Composant classique | Composant post-quantique |
|---|---|---|---|
| A038 | `X25519MLKEM768` | X25519 | ML-KEM-768 |
| A039 | `SecP256r1MLKEM768` | ECDHE sur P-256 | ML-KEM-768 |
| A040 | `SecP384r1MLKEM1024` | ECDHE sur P-384 | ML-KEM-1024 |

L’implémentation TLS combine les deux secrets partagés dans l’ordre défini pour le groupe, puis utilise le résultat pour dériver les clés de TLS 1.3. La suite `TLS_AES_128_GCM_SHA256`, la clé éphémère Ed25519 du certificat et la signature X.509 sont des actifs auxiliaires que le scan peut aussi relever.

Distinguez quatre résultats possibles lorsqu’au moins un composant est détecté.

1. Détection du **composant classique seul**.
2. Détection du **composant post-quantique seul**.
3. Détection des **deux composants sans lien identifié** entre eux.
4. Reconnaissance du **groupe hybride complet**.

Si le cas est évaluable et qu’aucun des deux composants n’est retrouvé, consignez une absence de détection.

### Contrôles négatifs et tests complémentaires

Sur la branche `negative-controls`, le résultat attendu est **zéro opération cryptographique dans le code applicatif**. Comptez un faux positif si l’outil présente un simple indice textuel comme une utilisation réelle de la cryptographie.

| ID | Indice introduit volontairement | ID | Indice introduit volontairement |
|---|---|---|---|
| FP01 | Commentaire mentionnant AES-256-GCM | FP06 | Documentation mentionnant ML-KEM-768 |
| FP02 | Chaîne SHA-512 inutilisée | FP07 | Simple calcul arithmétique |
| FP03 | Structure ordinaire dont le nom évoque RSA | FP08 | Identifiant ordinaire contenant un fragment de nom d’algorithme |
| FP04 | Fonction dont le nom évoque le chiffrement, mais qui ajoute 1 à un entier | FP09 | Compteur ordinaire dont le nom évoque SHA-256 |
| FP05 | Nom d’algorithme fictif | FP10 | Paramètres déclarés mais jamais utilisés |

Analysez la branche `complementary-tests` séparément. Un inventaire du code source peut légitimement inclure du code inutilisé ou une dépendance transitive. Précisez le périmètre de l’inventaire avant d’interpréter les résultats.

| ID | Observation attendue |
|---|---|
| CT01 | Import ou en-tête inutilisé. Go utilise un import anonyme. Aucune opération cryptographique ciblée n’est exécutée. |
| CT02 | Appel à SHA-256 dans une fonction qui n’est jamais invoquée. |
| CT03 | Un contexte TLS dépend de libcrypto par l’intermédiaire de libssl. D’autres cas utilisent aussi libcrypto directement. Rattachez cette dépendance transitive au composant concerné. Aucune négociation TLS n’a lieu ici. |
| CT04 | Implémentation autonome de SHA-256 vérifiée sur une empreinte connue. Pour ce seul contrôle, les six projets utilisent une adaptation en C du [code de Brad Conte placé dans le domaine public](https://github.com/B-Con/crypto-algorithms/tree/cfbde48414baacf51fc7c74f275190881f037d32). |
| CT05 | Deux implémentations de SHA-256 produisent la même empreinte. Java utilise deux fournisseurs, Python compare hashlib à PyCryptodome et les quatre autres projets comparent OpenSSL à Libgcrypt. |
| CT06 | SHA-256 désigné par un alias, une autre orthographe ou un identifiant d’API. |
| CT07 | AES-128-CBC avec une taille de clé de 16 octets définie séparément. |
| CT08 | AES-128-CBC avec un mode défini séparément. |
| CT09 | AES-128-CBC avec un bourrage défini séparément. |
| CT10 | Utilisations indépendantes de X25519 et ML-KEM-768, sans hybridation. |
| CT11 | Négociation du groupe hybride X25519MLKEM768. |
| CT12 | SHA-256 et SHA-512 dans un même fichier. |
| CT13 | SHA-256 appelé à deux endroits distincts. |
| CT14 | Sélection de SHA-256 par un fichier de configuration. |
| CT15 | Code SHA-512 désactivé et jamais exécuté. |
| CT16 | L’empreinte SHA-256 sert d’entrée à SHA-512. |
| CT17 | SHA-256 par défaut. Définissez `CT17_WIDE=1` pour sélectionner SHA-512. Les deux chemins existent dans le code source. |
| CT18 | SHA-256 encapsulé dans une fonction applicative. |

### Interpréter un inventaire

1. **Consignez le contexte du scan.** Notez le dépôt, le commit, le niveau, les réglages de l’analyse et l’inclusion éventuelle des dépendances et des sources natives.
2. **Conservez la valeur d’origine.** Regroupez les alias dont l’équivalence est établie, comme `prime256v1`, `secp256r1` et P-256. Distinguez la variante exacte, la famille seule, les paramètres incomplets, les paramètres incorrects et les absences de détection.
3. **Vérifiez chaque paramètre.** Pour A002, `AES` indique la famille, `AES-GCM` précise le mode et `AES-256-GCM` identifie la variante. Vérifiez séparément les longueurs du nonce et de l’étiquette d’authentification. Pour A029, la seule mention de `ML-KEM` ne précise pas le jeu de paramètres.
4. **Tenez compte de la précision des résultats.** Attribuez une détection à un cas uniquement si les emplacements dans le code ou des éléments équivalents le permettent. Une entrée dédupliquée ne prouve pas que toutes les occurrences ont été trouvées. Si l’information manque, classez la mesure comme **non évaluable**. Excluez du dénominateur les exécutions invalides et les cas non évaluables pour la mesure considérée.
5. **Distinguez les types de résultats.** Séparez les dépendances, les primitives auxiliaires, les appels possibles, les appels réellement exécutés et les mentions textuelles. Comparez CT10 et CT11 avant de conclure que l’outil a reconnu une hybridation.

Ces tableaux décrivent les résultats attendus. Seuls des scans externes permettent de mesurer les taux de détection réels.
