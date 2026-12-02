# 🎓 Assistant pédagogique RAG

Un assistant qui aide un étudiant à **réviser un cours** (PDF ou TXT) :

- 💬 il **répond aux questions** sur le cours et cite les pages utilisées ;
- 📝 il **résume** le cours à trois niveaux (court, moyen, détaillé) ;
- ❓ il **crée des quiz QCM** (facile, moyen, difficile) avec correction automatique ;
- 📊 il est **évalué** avec des mesures chiffrées (recherche, résumés, quiz) et une grille de notes.

Tout fonctionne avec des **modèles gratuits** (aucune clé API) et en **français**, même quand le cours est en anglais.

> 📄 Le rapport complet du projet (en français, avec toutes les captures d'écran) se trouve ici : [`docs/rapport/rapport.pdf`](docs/rapport/rapport.pdf).

---

## 📑 Sommaire

1. [Aperçu](#-aperçu)
2. [Comment ça marche ? (architecture)](#-comment-ça-marche--architecture)
3. [Structure du dépôt](#-structure-du-dépôt)
4. [Installation et lancement](#-installation-et-lancement)
5. [Utiliser l'interface et l'API](#-utiliser-linterface-et-lapi)
6. [Les cours utilisés (corpus)](#-les-cours-utilisés-corpus)
7. [Évaluation](#-évaluation)
8. [Limites et pistes d'amélioration](#-limites-et-pistes-damélioration)
9. [Auteur](#-auteur)

---

## 🖼️ Aperçu

L'interface s'appelle **Gradio** et contient quatre onglets : *Cours*, *Chatbot*, *Résumé* et *Quiz*.

| Chatbot avec sources | Quiz corrigé |
|---|---|
| ![Chatbot](docs/rapport/img/capture_12.png) | ![Quiz](docs/rapport/img/capture_19.png) |

Si la question n'a aucun rapport avec le cours, l'assistant **refuse de répondre** au lieu d'inventer :

![Refus hors sujet](docs/rapport/img/capture_41.png)

---

## 🧠 Comment ça marche ? (architecture)

### Vue d'ensemble

L'étudiant utilise une page web (Gradio). Cette page appelle une API (FastAPI) qui contient le « moteur » : le RAG, les résumés et les quiz. Le moteur utilise trois modèles d'IA et une base vectorielle (FAISS).

```mermaid
flowchart TB
    U["👩‍🎓 Étudiant<br/>(navigateur web)"] --> UI["Interface Gradio<br/>/ui : Cours · Chatbot · Résumé · Quiz"]
    UI -->|requêtes HTTP| API["API FastAPI<br/>/upload · /ask · /summary · /quiz · /status"]
    API --> M["Moteur de l'assistant<br/>(notebook)"]

    subgraph M2 [" "]
        direction LR
        IDX["Indexation<br/>PDF → chunks → vecteurs"]
        RAG["Chatbot RAG<br/>recherche + reranking + réponse"]
        SUM["Résumés<br/>court · moyen · détaillé"]
        QZ["Quiz QCM<br/>génération + vérification"]
    end
    M --- M2

    IDX --> F[("Base vectorielle<br/>FAISS")]
    RAG --> F

    M2 --> E["Modèle d'embeddings<br/>paraphrase-multilingual-MiniLM-L12-v2"]
    M2 --> R["Reranker<br/>BAAI/bge-reranker-v2-m3"]
    M2 --> L["LLM<br/>Qwen2.5-3B-Instruct"]
```

### Le chemin d'une question (RAG)

RAG veut dire *Retrieval-Augmented Generation* : « génération augmentée par la recherche ». Au lieu de laisser le modèle répondre de mémoire (et risquer d'inventer), on lui **donne d'abord les bons passages du cours**.

```mermaid
flowchart LR
    subgraph A ["Phase 1 : préparer le cours (une seule fois)"]
        direction LR
        A1["Cours<br/>PDF / TXT"] --> A2["Extraction du texte<br/>+ nettoyage"]
        A2 --> A3["Découpage en chunks<br/>200 mots, chevauchement 40"]
        A3 --> A4["Embeddings<br/>(texte → vecteur)"]
        A4 --> A5[("Index FAISS")]
    end

    subgraph B ["Phase 2 : répondre à une question"]
        direction LR
        B1["Question"] --> B2["Embedding<br/>de la question"]
        B2 --> B3["FAISS<br/>30 passages candidats"]
        B3 --> B4["Reranker<br/>garde les 5 meilleurs"]
        B4 --> B5{"Score assez<br/>élevé ?"}
        B5 -->|non| B6["« Je ne trouve pas la réponse<br/>dans le cours. »"]
        B5 -->|oui| B7["Prompt = question<br/>+ passages"]
        B7 --> B8["LLM Qwen2.5-3B"]
        B8 --> B9["Réponse en français<br/>+ pages citées"]
    end

    A5 -.-> B3
```

En mots simples :

1. **Lecture** : on extrait le texte du PDF page par page (PyMuPDF) et on enlève les numéros de page et les en-têtes qui se répètent.
2. **Chunking** : on coupe le texte en morceaux de **200 mots**, avec **40 mots en commun** entre deux morceaux voisins pour ne pas couper une idée en deux. Chaque morceau garde son **numéro de page**.
3. **Embeddings** : chaque morceau est transformé en une liste de nombres (un vecteur) qui représente son sens. Deux textes de sens proche ont des vecteurs proches.
4. **FAISS** : une base qui retrouve très vite les vecteurs les plus proches d'une question.
5. **Reranking** : FAISS ramène 30 candidats, puis un second modèle (le reranker) relit chaque candidat avec la question et garde les **5 meilleurs**.
6. **Seuil « hors sujet »** : si le meilleur score de similarité est trop faible, on ne demande rien au LLM et on répond que l'information n'est pas dans le cours. Le seuil est **calculé automatiquement** pour chaque cours (avec 6 questions volontairement sans rapport, comme « recette de gâteau »).
7. **Génération** : le LLM écrit la réponse **en français** à partir des passages, et cite les pages.

### Les résumés

- **Court** (ou cours très petit) : un seul appel au LLM sur des extraits répartis dans tout le cours (début, milieu, fin).
- **Moyen / détaillé** : méthode *Map-Reduce*. On résume d'abord plusieurs morceaux (jusqu'à 12 pour « moyen », 20 pour « détaillé »), puis on demande une synthèse finale.
- Le calcul se fait **en arrière-plan** : l'API répond tout de suite « en cours », et l'interface redemande le résultat toutes les 3 secondes. Cela évite les coupures de connexion (limite de 100 s de Cloudflare).

### Les quiz

1. On choisit des passages répartis sur tout le cours.
2. Le LLM écrit des QCM au format JSON (4 choix A/B/C/D, une bonne réponse, une explication, la page).
3. Le programme **vérifie le format** (JSON valide, 4 choix différents, bonne réponse A/B/C/D).
4. Le LLM **relit chaque question** et répond OUI ou NON : « la réponse est-elle justifiée par le passage et aucune autre réponse n'est correcte ? ». Les questions refusées sont retirées.
5. Jusqu'à 4 essais pour atteindre le nombre de questions demandé. Les doublons sont supprimés.

### Les modèles utilisés

| Rôle | Modèle | Pourquoi |
|---|---|---|
| Embeddings | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | Multilingue, léger, bon en français |
| Reranker | `BAAI/bge-reranker-v2-m3` | Reclasse les passages, multilingue |
| LLM | `Qwen/Qwen2.5-3B-Instruct` | Gratuit, sans clé API, tient sur un GPU Colab |
| Base vectorielle | FAISS (`IndexFlatIP`) | Recherche rapide par similarité cosinus |

---

## 📁 Structure du dépôt

```text
assistant-pedagogique-rag/
├── README.md                          ← ce fichier
├── requirements.txt                   ← bibliothèques Python à installer
├── .gitignore
├── notebooks/
│   └── Assistant_pedagogique_RAG.ipynb   ← tout le code (étapes 0 à 14)
├── data/
│   ├── sample_cours.txt               ← petit cours d'exemple (TAL / RAG)
│   └── cours/                         ← les cours à utiliser (PDF / TXT)
│       └── .gitkeep
└── docs/
    └── rapport/
        ├── rapport.tex                ← source LaTeX du rapport
        ├── rapport.pdf                ← rapport final
        └── img/                       ← captures d'écran du rapport
```

### Les étapes du notebook

| Étape | Contenu |
|---|---|
| 0 | Importer les PDF dans `data/cours/` (Colab) |
| 1 | Installer les bibliothèques |
| 2 | Charger les modèles (embeddings + LLM) |
| 3 | Lire le cours et le découper (chunking) |
| 4 | Base vectorielle FAISS |
| 5 | Chatbot RAG (recherche, reranking, réponse) |
| 6 | Résumés (court / moyen / détaillé) |
| 7 | Génération de quiz |
| 8 | Charger un cours |
| 9 | Tests rapides |
| 10 | **Évaluation** (recherche, résumés, quiz, notes humaines) |
| 11 | API FastAPI |
| 12 | Interface Gradio |
| 13 | Lancer le serveur |
| 14 | Lien public avec un tunnel Cloudflare (Colab) |

---

## 🚀 Installation et lancement

> ⚠️ Le LLM et le reranker sont chargés sur le **GPU**. Il faut donc un GPU NVIDIA (environ 8 Go de mémoire) ou, plus simple, **Google Colab avec un GPU**.

### Option A : sur Google Colab (recommandé)

1. Ouvrir [Google Colab](https://colab.research.google.com) puis **Fichier → Importer un notebook** et choisir `notebooks/Assistant_pedagogique_RAG.ipynb`.
2. Activer le GPU : **Exécution → Modifier le type d'exécution → GPU (T4)**.
3. Exécuter les cellules **dans l'ordre** :
   - étape 0 : choisir vos PDF (ou `sample_cours.txt`) ;
   - étapes 1 à 8 : installation, modèles, indexation ;
   - étape 10 : évaluation (facultatif, **c'est long** : prévoir du temps, surtout pour le manuel Python de 397 pages) ;
   - étapes 11 à 13 : API, interface, serveur ;
   - étape 14 : tunnel Cloudflare.
4. Ouvrir le lien affiché à l'étape 14 :
   - `…trycloudflare.com/ui` → l'interface ;
   - `…trycloudflare.com/docs` → la documentation de l'API.

> Sur Colab, `http://127.0.0.1:8000` **n'est pas accessible** depuis votre navigateur (le serveur tourne chez Google). C'est pour cela que l'étape 14 crée un lien public temporaire. Le lien change à chaque exécution.

### Option B : sur votre ordinateur (GPU NVIDIA)

```bash
# 1. Récupérer le projet
git clone https://github.com/MalakSaidani26/assistant-pedagogique-rag.git
cd assistant-pedagogique-rag

# 2. Créer un environnement virtuel
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate

# 3. Installer les bibliothèques
pip install -r requirements.txt

# 4. Mettre vos cours (PDF ou TXT) dans data/cours/
#    (voir la section « Les cours utilisés »)

# 5. Ouvrir le notebook
jupyter notebook notebooks/Assistant_pedagogique_RAG.ipynb
```

Dans le notebook :

- **sautez l'étape 0** (elle utilise `google.colab`, réservée à Colab) ;
- exécutez les étapes 1 à 8, puis 11 à 13 ;
- **sautez l'étape 14** (pas besoin de tunnel) ;
- ouvrez <http://127.0.0.1:8000/ui> dans votre navigateur.

---

## 💻 Utiliser l'interface et l'API

### Dans l'interface (`/ui`)

1. Onglet **Cours** : choisir un cours de la liste (ou envoyer votre fichier), puis *Charger*.
2. Onglet **Chatbot** : poser une question, lire la réponse et les **sources** (pages + scores).
3. Onglet **Résumé** : choisir *court*, *moyen* ou *detaille*, puis *Générer le résumé*.
4. Onglet **Quiz** : choisir la difficulté et le nombre de questions (1 à 10), répondre, puis *Corriger*.

### Avec l'API (`/docs`)

| Route | Méthode | Rôle |
|---|---|---|
| `/` | GET | Vérifier que l'API fonctionne |
| `/status` | GET | Cours chargé, nombre de chunks, valeur de K, seuil, état des résumés |
| `/upload` | POST | Envoyer un PDF ou TXT (20 Mo maximum) et l'indexer |
| `/ask` | POST | Poser une question sur le cours chargé |
| `/summary` | GET / POST | Obtenir un résumé (`mode` = `court`, `moyen` ou `detaille`) |
| `/quiz` | POST | Générer un QCM (`level` = `facile`, `moyen`, `difficile` ; `number` = 1 à 10) |

Exemples avec `curl` (remplacer l'adresse par la vôtre) :

```bash
# Envoyer un cours
curl -X POST "http://127.0.0.1:8000/upload" -F "file=@data/cours/bert arxiv.pdf"

# Poser une question
curl -X POST "http://127.0.0.1:8000/ask" -F "question=C'est quoi BERT ?"

# Demander un résumé (le 1er appel lance le calcul, rappeler ensuite)
curl "http://127.0.0.1:8000/summary?mode=court"

# Générer un quiz de 5 questions
curl -X POST "http://127.0.0.1:8000/quiz" -F "level=moyen" -F "number=5"
```

Exemple de forme de réponse de `/ask` (les valeurs sont inventées pour l'exemple) :

```json
{
  "answer": "BERT est un modèle de langage ... (page 1)",
  "sources": [{"page": 1, "score": 0.61, "rerank": 4.2, "text": "..."}],
  "best_score": 0.61
}
```

> Le résumé met du temps à se calculer : si le statut est `en_cours`, rappelez la route quelques secondes plus tard jusqu'à obtenir `pret`.

---

## 📚 Les cours utilisés (corpus)

Les cours sont dans `data/cours/`. Pour ne pas alourdir GitHub, **les PDF ne sont pas versionnés** (voir `.gitignore`). Il faut les télécharger vous-même depuis les sources ouvertes ci-dessous.

| Fichier | Source | Pages |
|---|---|---|
| `Introduction_to_Python_Programming-WEB  OpenStax.pdf` | [OpenStax, *Introduction to Python Programming*](https://openstax.org/details/books/introduction-python-programming) | 397 |
| `Transformer arxiv.pdf` | [arXiv 1706.03762, *Attention Is All You Need*](https://arxiv.org/abs/1706.03762) | 15 |
| `bert arxiv.pdf` | [arXiv 1810.04805, *BERT*](https://arxiv.org/abs/1810.04805) | 16 |
| `rag arxiv.pdf` | [arXiv 2005.11401, *Retrieval-Augmented Generation*](https://arxiv.org/abs/2005.11401) | 19 |
| `clustering MIT open course.pdf` | [MIT OpenCourseWare](https://ocw.mit.edu) (notes de cours sur le clustering) | 8 |
| `sample_cours.txt` | Petit cours d'exemple fourni dans ce dépôt | 1 |

---

## 📊 Évaluation

Pour savoir si l'assistant est bon, on le **mesure** (le notebook, étape 10). Il y a trois parties chiffrées et une partie notée par des humains.

### 1. La recherche de passages (RAG)

**Jeu de test** : 36 questions écrites à la main sur 5 cours (11 pour Python, 7 pour BERT, 6 pour chacun des trois autres). Pour chaque question, on a noté les **pages du PDF qui contiennent la réponse**. On regarde ensuite les **5 pages** retrouvées par l'assistant (K = 5).

| Mesure | Question à laquelle elle répond |
|---|---|
| **Precision@5** | Parmi les pages trouvées, quelle part est pertinente ? |
| **Recall@5** | Parmi les pages attendues, quelle part a été retrouvée ? |
| **MRR** | La bonne page arrive-t-elle en premier ? (1 / rang de la première bonne page) |
| **nDCG@5** | Les bonnes pages sont-elles bien classées en haut ? |

Résultats (moyenne sur les 5 cours) :

| Méthode | Precision@5 | Recall@5 | MRR | nDCG@5 |
|---|---|---|---|---|
| FAISS seul | 0,220 | 0,599 | 0,602 | 0,546 |
| **FAISS + reranker** | **0,323** | **0,815** | **0,761** | **0,755** |

✅ Le reranker améliore **toutes les mesures** et aucun cours n'est dégradé. Le Recall@5 passe de 60 % à 82 %.
ℹ️ La précision reste basse car chaque question n'a que 1 à 3 pages attendues pour 5 pages renvoyées : son maximum possible est faible.

### 2. Les résumés

On compare le résumé généré (niveau *moyen*) avec un **résumé de référence écrit en français** pour chaque cours.

- **ROUGE-1** : mots en commun ; **ROUGE-2** : paires de mots consécutifs ; **ROUGE-L** : plus longue suite de mots communs.
- **Taux de compression** : nombre de mots du résumé ÷ nombre de mots du cours.

| Cours | ROUGE-1 | ROUGE-2 | ROUGE-L | Compression |
|---|---|---|---|---|
| Python (OpenStax) | 0,275 | 0,031 | 0,129 | 0,3 % |
| Transformer | 0,301 | 0,053 | 0,147 | 2,2 % |
| BERT | 0,379 | 0,034 | 0,155 | 2,4 % |
| Clustering (MIT) | 0,396 | 0,099 | 0,181 | 10,1 % |
| RAG | 0,292 | 0,027 | 0,128 | 2,8 % |
| `sample_cours.txt` | 0,626 | 0,347 | 0,491 | 76,3 % |
| **Moyenne des 6 cours** | **0,378** | **0,098** | **0,205** | 15,7 % |

ℹ️ ROUGE compare des **mots**, pas le **sens** : deux bons résumés écrits avec des mots différents ont un score modeste. Un ROUGE-1 de 0,25 à 0,45 est normal. Ces scores servent surtout à **comparer des versions** du système. Le petit fichier `sample_cours.txt` fait monter la moyenne car son résumé reprend presque tout le texte (76 % du cours).

### 3. Les quiz

Pour chaque cours, on demande 5 questions (niveau *moyen*).

| Taux | Sens |
|---|---|
| **Questions valides** | Format correct (4 choix différents A/B/C/D, bonne réponse valide) |
| **Acceptation** | Questions acceptées ÷ (acceptées + refusées par la vérification) |
| **Génération complète** | Questions acceptées ÷ questions demandées |
| **Questions distinctes** | Aucun doublon |

| Cours | Valides | Acceptation | Complet | Distinctes |
|---|---|---|---|---|
| Python (OpenStax) | 100 % | 100 % | 100 % | 100 % |
| Transformer | 100 % | 44,4 % | 80 % | 100 % |
| BERT | 100 % | 57,1 % | 80 % | 100 % |
| Clustering (MIT) | 75 % | 57,1 % | 80 % | 100 % |
| RAG | 100 % | 55,6 % | 100 % | 100 % |
| `sample_cours.txt` | 100 % | 55,6 % | 100 % | 100 % |
| **Moyenne** | **95,8 %** | **61,6 %** | **90 %** | **100 %** |

✅ Les quiz sont presque toujours bien formés et sans doublon.
⚠️ Environ **4 questions sur 10** sont refusées par la vérification : c'est un filtre utile, mais le LLM de 3 milliards de paramètres n'est pas parfait. **Une relecture humaine reste conseillée** avant un usage en classe.

### 4. L'évaluation qualitative (par des humains)

Un enseignant ou un étudiant lit un résumé ou un quiz et note de **1 à 5** (1 = très mauvais, 5 = excellent) :

| Résumé | Quiz |
|---|---|
| Fidélité au cours | Pertinence des questions |
| Couverture des notions importantes | Exactitude des réponses |
| Clarté et compréhension | Qualité des choix proposés |
| Organisation et cohérence | Clarté des formulations |
| Utilité pour la révision | Utilité des explications |

Le notebook calcule la **moyenne par critère** quand plusieurs évaluateurs répondent (étapes 10.4 et 10.5). Les résultats sont enregistrés dans `evaluation_resultats.json` (étape 10.6).

---

## ⚠️ Limites et pistes d'amélioration

**Limites actuelles**

- Il faut un **GPU** (ou Colab).
- Le lien Cloudflare de Colab est **temporaire**.
- L'assistant ne garde **qu'un seul cours en mémoire** à la fois et n'est pas pensé pour plusieurs utilisateurs en même temps.
- Les **PDF scannés** (images) ne sont pas lus : il n'y a pas d'OCR.
- Pour un très long cours, le résumé repose sur un **échantillon** de morceaux (6, 12 ou 20 selon le niveau) : il ne couvre pas tout.
- Le LLM de 3 milliards de paramètres peut se tromper ; certaines questions de quiz restent ambiguës.
- Le jeu de test est petit (36 questions) et la grille de notes humaines doit encore être remplie par des évaluateurs.

**Pistes**

- Utiliser un LLM plus grand ou une API.
- Résumer **tout** le cours (résumé hiérarchique).
- Ajouter une recherche mixte (mots-clés + vecteurs) et l'OCR.
- Déployer sur un serveur stable (par exemple Hugging Face Spaces).
- Gérer plusieurs cours et plusieurs utilisateurs.

---

## 👩‍💻 Auteur

**Malak Saidani**
Projet de **Traitement automatique du langage (NLP)** : Master DSSD
Année universitaire **2026-2027**
