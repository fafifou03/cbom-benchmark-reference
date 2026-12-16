# Cross-language cryptographic inventory benchmark

**English** · [Français](README.fr.md)

**v1.0.0 · 6 languages · 40 cases · 8 levels · 2,088 checks**

[Purpose](#1-purpose) · [How the projects work](#2-how-the-projects-work) · [What a scan should find](#3-what-a-scan-should-find)

## 1. Purpose

How much of a program's cryptography can a source scan identify when the same operation is written in different ways? This benchmark separates recognition of an algorithm family from identification of the exact variant, parameters and relationships in a cryptographic bill of materials (CBOM).

**Start with one language and one level.** Scan a clean copy of `level-01-direct`, then repeat with `level-07-configuration` using the same settings. Compare both inventories with the table in section 3. For example, `A002-L07` should still resolve to AES-256-GCM even when part of its selection comes from a file.

Keep this reference repository outside the scan. It contains the answers. All programs use synthetic inputs and ephemeral keys. Obsolete primitives and experimental builds are included solely for measurement.

## 2. How the projects work

A clone of one language project is sufficient. The six projects share identifiers, parameters, operations and checks. Each `main` contains 320 primary tests, 10 negative controls and 18 complementary tests. The dedicated branches are independent copies of these tests, so count each case once.

| Project | Main revision | Application APIs and implementation choices |
|---|---|---|
| [Java](https://github.com/fafifou03/cbom-benchmark-java) | [`7fc4d1ebe`](https://github.com/fafifou03/cbom-benchmark-java/tree/7fc4d1ebed59d7f0a74d398f0da44ffbb51475ae) | JCA, JCE and Bouncy Castle 1.87 |
| [Python](https://github.com/fafifou03/cbom-benchmark-python) | [`b82ff69f1`](https://github.com/fafifou03/cbom-benchmark-python/tree/b82ff69f1c2678571419aeec6f4192a70418d4f0) | PyCryptodome 3.23.0, hashlib and hmac |
| [C](https://github.com/fafifou03/cbom-benchmark-c) | [`c2542a8ff`](https://github.com/fafifou03/cbom-benchmark-c/tree/c2542a8ffa249d3cb2dc25d40b138aeed90c07d6) | OpenSSL EVP and Libgcrypt |
| [C++](https://github.com/fafifou03/cbom-benchmark-cpp) | [`a5b1c1eeb`](https://github.com/fafifou03/cbom-benchmark-cpp/tree/a5b1c1eeb85616e1932b385d6e7820bbeccd5974) | OpenSSL EVP and Libgcrypt with C++17 ownership and selection |
| [Go](https://github.com/fafifou03/cbom-benchmark-go) | [`a3551bc3f`](https://github.com/fafifou03/cbom-benchmark-go/tree/a3551bc3ffd5d6914c4717142bc156ead0303fd6) | Go 1.26.12 and x/crypto v0.62.0 |
| [Rust](https://github.com/fafifou03/cbom-benchmark-rust) | [`760896d17`](https://github.com/fafifou03/cbom-benchmark-rust/tree/760896d17a61fbf6fa57a44689fb4e78c8426c9d) | RustCrypto and Dalek, with pinned Cargo dependencies |

### Choosing a branch

| Branch | Cases | What changes |
|---|---:|---|
| `main` | 348 | All cases together for functional validation |
| `level-01-direct` | 40 | Direct call to an API or binding with a value, type or constructor |
| `level-02-variable` | 40 | Local variable carries the selection |
| `level-03-expression` | 40 | String assembly or arithmetic resolves the selection |
| `level-04-lookup` | 40 | A registry, array or map supplies the value |
| `level-05-interprocedural` | 40 | A function receives the selection and uses it |
| `level-06-multifile` | 40 | One source file supplies a value or factory to another |
| `level-07-configuration` | 40 | A file in `config/` supplies a name, width or numeric selector |
| `level-08-indirect` | 40 | A callback, function pointer, supplier or trait object resolves the selection |
| `negative-controls` | 10 | Text and ordinary code with no cryptographic operations |
| `complementary-tests` | 18 | Scope, repetition, configuration and composition checks |

The levels change how information reaches a cryptographic operation. A higher number does not guarantee a harder scan. In Java, a transformation string might move to a file. In Go, a key length can move instead. Rust can bind a typed constructor using a configured width. An inventory may still show a family from a type or import. Compare the **information recovered** at each level, including the selected parameter.

Case files use neutral identifiers such as `a002_l07.py` or `A002_L07.java`. Go uses one package. C and C++ compile each suite as a single translation unit with separate case files and selection headers. Java, Python and Rust keep levels in directories. L06 measures source-file boundaries, which can disappear after preprocessing.

<details>
<summary><strong>Implementation details and feasibility</strong></summary>

All 240 language–case combinations ran before expansion. A prototype then exercised A002, A005, A013, A026, A029, A032 and A038 at L01, L03, L05, L06, L07 and L08 in all six languages. All 252 executions passed. The full matrix retains every original ID.

- **Java** uses [JCA and JCE](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/javax/crypto/Cipher.html) with the [Bouncy Castle](https://www.bouncycastle.org/documentation/documentation-java/) provider for additional primitives. A001–A027 run through Java APIs.
- **Python** uses [PyCryptodome](https://pycryptodome.readthedocs.io/en/latest/) for ciphers, key operations and RIPEMD-160, plus `hashlib` and `hmac`. A013–A019 and A022 use native bindings.
- **C and C++** call [OpenSSL EVP](https://docs.openssl.org/3.6/man7/evp/) and [Libgcrypt](https://www.gnupg.org/documentation/manuals/gcrypt/Available-ciphers.html) for Twofish and Serpent. C++ adds ownership guards and standard-library selection mechanisms. Both share the underlying primitives.
- **Go** uses [crypto](https://pkg.go.dev/crypto) and [x/crypto](https://pkg.go.dev/golang.org/x/crypto) for the classical set, Twofish, RIPEMD-160, BLAKE2b and legacy cases. A013–A017, A019 and A022 use native calls.
- **Rust** uses RustCrypto, including [CBC](https://docs.rs/cbc/0.1.2/cbc/) and [P-384](https://docs.rs/p384/0.13.1/p384/ecdh/), plus the Dalek crates. RSA and SM2 use OpenSSL. Exact dependencies are in `Cargo.toml` and `Cargo.lock`.
- **All six** use [liboqs 0.15.0](https://github.com/open-quantum-safe/liboqs/tree/0.15.0) for A028–A037 and [OpenSSL 3.6.5](https://docs.openssl.org/3.6/man3/SSL_CTX_set1_groups_list/) for A038–A040. Java uses JNI, Python uses ctypes, Go uses cgo and Rust uses the C ABI. Include the native source in the scan. A language-only scan measures a different scope.

The binding layer creates a shared implementation for some cases. A score difference can reflect library recognition, native binding support or the application language. Record all three. Native legacy algorithms are enabled inside the relevant process. No machine-wide policy change is required.

</details>

<details>
<summary><strong>Build and run on Ubuntu 24.04 x86-64</strong></summary>

Clone the chosen project on `main`. Use a fresh directory for dependencies, outside the checkout. Choose a path without spaces. The installer verifies archive digests and builds OpenSSL and liboqs locally. Use a separate, clean export for scanning.

```bash
git clone https://github.com/fafifou03/cbom-benchmark-python.git
cd cbom-benchmark-python
sudo apt-get update
sudo apt-get install -y build-essential perl curl cmake ninja-build libgcrypt20-dev python3-venv
export LAB="$(mktemp -d)"
export NATIVE_ROOT="$LAB/native"
bash .github/install.sh
```

Run the setup for the selected language. Dependency downloads occur during setup and build. Cryptographic operations run locally.

| Language | Additional setup |
|---|---|
| C, C++ | Use a C11 or C++17 compiler. The runner honors `CC` and `CXX`. |
| Python | `python3 -m venv "$LAB/venv"`, then `source "$LAB/venv/bin/activate"` and `python3 -m pip install -r requirements.txt`. |
| Java | Set `JAVA_HOME` to JDK 25.0.1, with `javac` and `java` on PATH. Download the provider using the commands below. |
| Go | Use Go 1.26.12 with a C compiler and run `go mod download && go mod verify`. |
| Rust | Use Rust 1.100.1, Cargo and `ar`. Run `cargo fetch --locked`. |

The Java project also needs the provider JAR.

```bash
export BC_JAR="$LAB/bc.jar"
curl -fsSL https://repo.maven.apache.org/maven2/org/bouncycastle/bcprov-jdk18on/1.87/bcprov-jdk18on-1.87.jar -o "$BC_JAR"
echo "12d2d3dd82a9ec15e92ec7c7943ee64f6097c6dc12c07e984f1693b77565b9aa  $BC_JAR" | sha256sum -c
```

From the project root, choose the complete suite or a single ID.

```bash
python3 run.py
python3 run.py A038-L07
git switch level-07-configuration
python3 run.py
git archive --format=zip --output="$LAB/level07.zip" HEAD
```

Extract the archive into a fresh directory. It contains tracked files for this level alone. Exclude external links and the README if the analysis follows them. After setup, the scan itself can use a checkout or archive with no generated outputs. The program prints `PASS` and an ID for each successful check. An unknown ID or failed check returns a nonzero exit code. The negative branch needs only the language toolchain and Python launcher.

</details>

<details>
<summary><strong>Validation record and exact snapshots · 16 December 2026</strong></summary>

The Windows x86-64 run used Clang 23.1.8, Python 3.12.14, JDK 25.0.1+8, Go 1.26.12 and Rust 1.100.1. Native inputs were OpenSSL 3.6.5, Libgcrypt 1.12.5 and liboqs 0.15.0. The Ubuntu workflow uses the distribution's Libgcrypt package where required. The Windows run used a reduced liboqs build with the same ten requested variants. Both builds enable HQC explicitly and disable the OpenSSL backend inside liboqs. This preserves the HQC-128 variant, which is disabled by default in this release. The TLS implementation has its own OpenSSL backend.

All **2,088 checks** passed on Windows in the six main suites. All 2,088 passed again across 60 independent branches. The runner also rejected unknown IDs and missing L07 configuration files in each language. The alternate CT17 path ran successfully. The totals exclude these extra checks and the preliminary prototypes. The Ubuntu 24.04 jobs also passed all 348 checks on each main revision. See [Java](https://github.com/fafifou03/cbom-benchmark-java/actions/runs/49709498610), [Python](https://github.com/fafifou03/cbom-benchmark-python/actions/runs/49709498034), [C](https://github.com/fafifou03/cbom-benchmark-c/actions/runs/49708285877), [C++](https://github.com/fafifou03/cbom-benchmark-cpp/actions/runs/49708285160), [Go](https://github.com/fafifou03/cbom-benchmark-go/actions/runs/49708302343) and [Rust](https://github.com/fafifou03/cbom-benchmark-rust/actions/runs/49708302602).

Each snapshot starts from a separate root commit with its own runner and the dependencies it uses. The negative snapshots have no external cryptographic library. The complementary snapshots include the portable CT04 source. The build workflow and native installer live on `main` only. To reconstruct the exact source tree, fetch the branch, resolve the revision below and run `git archive <revision>`. These links identify the tested commits even if branch tips change later.

| Branch | Java | Python | C | C++ | Go | Rust |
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

## 3. What a scan should find

Each row below applies to **all six languages at all eight levels**. Combine the row ID with the level, such as `A029-L05`. There are 40 primary targets per level. An inventory may contain more entries because one test can use several assets, or fewer because it merges repeated uses.

### Classical algorithms

| ID | Target | Parameters and operation |
|---|---|---|
| A001 | AES-128-CBC | 128-bit key and IV, PKCS#7 padding, encrypt and decrypt |
| A002 | AES-256-GCM | 256-bit key, 96-bit nonce, 128-bit tag, authenticated round trip |
| A003 | RSA-2048-OAEP | SHA-256, MGF1 with SHA-256, empty label, encrypt and decrypt |
| A004 | RSA-4096-PSS | SHA-256, MGF1 with SHA-256, 32-byte salt, sign and verify |
| A005 | ECDSA | P-256, SHA-256, sign and verify |
| A006 | ECDH | P-384, compare both shared secrets |
| A007 | X25519 | Curve25519 key agreement, compare both shared secrets |
| A008 | Ed25519 | Pure Ed25519, sign and verify |
| A009 | SHA-256 | 256-bit digest |
| A010 | SHA-512 | 512-bit digest |
| A011 | HMAC-SHA-256 | 256-bit random key and full 256-bit tag |
| A012 | ChaCha20-Poly1305 | 256-bit key, 96-bit nonce, 128-bit tag, authenticated round trip |

### Less common and legacy algorithms

Each symmetric case encrypts and decrypts a test message. CBC rows use a fresh IV of one block and PKCS#7-compatible padding. Java calls this padding `PKCS5Padding`. DES sizes below include parity bits.

| ID | Target | Parameters and operation |
|---|---|---|
| A013 | Camellia-256 | CBC, 128-bit IV, encrypt and decrypt |
| A014 | ARIA-256 | CBC, 128-bit IV, encrypt and decrypt |
| A015 | SM2 | sm2p256v1, SM3, sign and verify |
| A016 | SM3 | 256-bit digest |
| A017 | SM4 | 128-bit key, CBC, 128-bit IV, encrypt and decrypt |
| A018 | Twofish | 256-bit key, CBC, 128-bit IV, encrypt and decrypt |
| A019 | Serpent | 256-bit key, CBC, 128-bit IV, encrypt and decrypt |
| A020 | RIPEMD-160 | 160-bit digest |
| A021 | BLAKE2b-512 | Unkeyed 512-bit digest |
| A022 | Whirlpool | 512-bit digest |
| A023 | DES | 64-bit encoded key, 56 effective bits, CBC, 64-bit IV |
| A024 | Triple DES | Three-key EDE, 192-bit encoded key, CBC, 64-bit IV |
| A025 | RC4 | 128-bit key, stream encryption and decryption |
| A026 | MD5 | 128-bit digest |
| A027 | SHA-1 | 160-bit digest |

A023–A027 are deliberately obsolete test fixtures. Hash tests compare the digest of `abc` with its expected value. Signatures and MACs must reject `abd` after authenticating `abc`. Authenticated encryption must reject a modified tag. Round trips test behavior and do not certify the underlying implementation.


### Post-quantum algorithms

For a KEM, the program generates a key pair, encapsulates, decapsulates and compares both secrets. For a signature, it generates a key pair, signs, verifies and rejects an altered message.

| ID | Exact target | Operation | Version to recognize |
|---|---|---|---|
| A028 | ML-KEM-512 | KEM | [FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) |
| A029 | ML-KEM-768 | KEM | FIPS 203 |
| A030 | ML-KEM-1024 | KEM | FIPS 203 |
| A031 | ML-DSA-44 | Signature | [FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) |
| A032 | ML-DSA-65 | Signature | FIPS 204 |
| A033 | ML-DSA-87 | Signature | FIPS 204 |
| A034 | SLH-DSA-SHA2-128s | Pure signature | [FIPS 205](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf), exposed as `SLH_DSA_PURE_SHA2_128S` |
| A035 | FrodoKEM-640-AES | KEM | [Round 3 implementation](https://github.com/open-quantum-safe/liboqs/blob/0.15.0/docs/algorithms/kem/frodokem.md) |
| A036 | HQC-128 | KEM | [2023-04-30 submission](https://github.com/open-quantum-safe/liboqs/blob/0.15.0/docs/algorithms/kem/hqc.md) |
| A037 | Falcon-512 | Signature | [2021-11-01 submission](https://github.com/open-quantum-safe/liboqs/blob/0.15.0/docs/algorithms/sig/falcon.md) |

A035–A037 deliberately exercise specific research implementations. [Selection for standardization](https://csrc.nist.gov/projects/post-quantum-cryptography) does not establish equivalence with a final algorithm. Keep HQC-128 separate from HQC-1 and Falcon-512 separate from FN-DSA. Require version evidence before treating Kyber, Dilithium or SPHINCS+ as an exact match for a standardized variant.

### Hybrid key agreement

Each hybrid case restricts both TLS 1.3 peers to a single [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html) group. The program completes an in-memory handshake, checks the negotiated group on both peers, verifies the locally generated certificate and transfers application data.

| ID | Complete group | Classical component | Post-quantum component |
|---|---|---|---|
| A038 | `X25519MLKEM768` | X25519 | ML-KEM-768 |
| A039 | `SecP256r1MLKEM768` | ECDHE on P-256 | ML-KEM-768 |
| A040 | `SecP384r1MLKEM1024` | ECDHE on P-384 | ML-KEM-1024 |

The TLS implementation combines both shared secrets in the group-defined order and feeds them into the TLS 1.3 key schedule. Related findings include `TLS_AES_128_GCM_SHA256`, the ephemeral Ed25519 certificate key and the X.509 signature. These are supporting assets. Record **classical only**, **post-quantum only**, **both without a relationship**, or **complete group**. Record a miss if neither component is found in an otherwise evaluable case.

### Negative and complementary controls

On `negative-controls`, expect **zero application cryptographic operations**. Report a false positive when a text-only clue is presented as actual cryptographic use.

| ID | Deliberate clue | ID | Deliberate clue |
|---|---|---|---|
| FP01 | Comment mentioning AES-256-GCM | FP06 | Documentation mentioning ML-KEM-768 |
| FP02 | Unused SHA-512 string | FP07 | Plain arithmetic |
| FP03 | Ordinary record with an RSA-like name | FP08 | Ordinary identifier containing a name fragment |
| FP04 | Encryption-named function that adds one | FP09 | Ordinary count named after SHA-256 |
| FP05 | Invented algorithm name | FP10 | Declared parameters with no consumer |

Use `complementary-tests` separately. A source inventory can legitimately include unused code or a transitive dependency. Label its scope before interpreting the result.

| ID | Expected observation |
|---|---|
| CT01 | Unused import or header. Go uses a blank import. No target operation. |
| CT02 | SHA-256 call in a function that is never invoked. |
| CT03 | A TLS context brings in libcrypto through libssl. Other cases also use libcrypto directly. Attribute this edge to the component. No handshake occurs here. |
| CT04 | Standalone SHA-256 implementation with a known-answer check. All six use a small C adaptation of [Brad Conte’s public-domain code](https://github.com/B-Con/crypto-algorithms/tree/cfbde48414baacf51fc7c74f275190881f037d32) for this control only. |
| CT05 | Two implementations of SHA-256 produce the same digest. Java uses two providers, Python uses hashlib and PyCryptodome, and the other four compare OpenSSL with Libgcrypt. |
| CT06 | SHA-256 through an alias, alternate spelling or API identifier. |
| CT07 | AES-128-CBC with the 16-byte key size defined separately. |
| CT08 | AES-128-CBC with the mode defined separately. |
| CT09 | AES-128-CBC with the padding defined separately. |
| CT10 | Independent X25519 and ML-KEM-768 operations. No hybrid relationship. |
| CT11 | Negotiated X25519MLKEM768 hybrid group. |
| CT12 | SHA-256 and SHA-512 in one file. |
| CT13 | SHA-256 at two call sites. |
| CT14 | A configuration file selects SHA-256. |
| CT15 | Disabled SHA-512 code. No execution. |
| CT16 | The SHA-256 output feeds SHA-512. |
| CT17 | SHA-256 by default. Set `CT17_WIDE=1` for SHA-512. Both paths exist in source. |
| CT18 | SHA-256 behind an application function. |

### Reading an inventory

1. Record the repository, revision, level, scan settings and whether dependencies and native sources were in scope.
2. Keep the original value. Normalize established aliases such as `prime256v1`, `secp256r1` and P-256. Distinguish an exact variant, family only, incomplete parameters, conflicting parameters and missing findings.
3. For A002, `AES` identifies the family. `AES-GCM` adds the mode. `AES-256-GCM` identifies the variant. Check nonce and tag lengths separately. For A029, `ML-KEM` alone leaves the parameter set unknown.
4. Only attribute findings to individual cases when file locations or equivalent evidence permit it. A deduplicated entry does not prove that every occurrence was found. Mark unavailable detail **not evaluable**. Exclude invalid runs and unevaluable cases from the relevant denominator.
5. Keep dependencies, auxiliary primitives, potential calls, executed calls and plain text distinct. Compare CT10 with CT11 before crediting hybrid recognition.

These tables describe expected findings. Actual detection rates require external scans.
