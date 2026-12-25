# Rendu — LLM Lab (Helmi Essouaied)

Dépôt : `itzdoctorwho/llm-lab` · compte AWS `832138309846` · région `us-east-1`

Ce que j'ai fait en plus du sujet : un RAG utile, « LLM Lab Assistant », qui répond sur les fiches du lab (59 passages), une interface au style GitHub, et mon propre modèle affiné dans Colab (`llm-lab-assistant`), qui sert de v1 dans le registre.

---

## Partie obligatoire

### Étape 1 — Repartir de zéro

Aucune pile `llm-lab` et aucun dépôt ECR ne restent dans le compte.

<img width="1072" height="696" alt="etape1" src="https://github.com/user-attachments/assets/523ad558-b0e0-43a3-b6e7-0345235eabb7" />

### Étape 2 — Lab 4 : tout recréer avec CloudFormation

Tâche 1 : clonage du dépôt, déploiement de la pile, puis lecture des sorties (adresse de l'interface). Le code d'accès est masqué.

<img width="1072" height="696" alt="img1" src="https://github.com/user-attachments/assets/752a00cc-85c7-4cd1-a036-3bc53be8630e" />

Le modèle `llama3.2:3b` est téléchargé sur l'instance.

<img width="1072" height="696" alt="img2" src="https://github.com/user-attachments/assets/9a980ac4-3992-4a00-88dd-54977fdfcb94" />

Tâche 4 : mise à jour de la pile vers un autre type d'instance (`InstanceType=m7i.large`), puis sorties de la pile.

<img width="1072" height="696" alt="img3" src="https://github.com/user-attachments/assets/b22d24f4-6105-4221-928c-bf29b14b34a7" />

### Étape 3 — Lab 5 : le pipeline CI/CD

Les deux jobs, `test` sur GitHub et `deploy` sur l'exécuteur de l'instance, passent.

<img width="1072" height="696" alt="img4" src="https://github.com/user-attachments/assets/37f7bc73-5fe0-47be-b937-37654a1afa9c" />

Un test en échec bloque le déploiement (exécution #4, `test_message_trop_long`) : le job `deploy` n'est pas lancé. L'exécution suivante (#5) corrige et repasse au vert.

<img width="1072" height="696" alt="img5" src="https://github.com/user-attachments/assets/f87ff673-6716-433b-aff2-f5fae92b2e75" />

<img width="1072" height="696" alt="img6" src="https://github.com/user-attachments/assets/4be7fb12-406f-490b-830a-a73013b4431a" />

Après correction, le service répond avec la version déployée (`5ffe940`).

<img width="1072" height="696" alt="img7" src="https://github.com/user-attachments/assets/e9a08546-de32-4961-9924-0fb2d2381033" />

### Étape 4 — Lab 6 : spécialiser l'assistant

Tâche 5 : mesure du gain. Rappel de `llama3.2:3b` : 41,8 % (0/5) ; rappel du LLM affiné `eps-assistant` : 100 % (5/5).

<img width="1072" height="696" alt="img8" src="https://github.com/user-attachments/assets/859fe271-2a8a-4346-9b8f-ad2b4e870fb9" />

Tâche 4 : interface basculée sur le LLM affiné (en-tête « eps-assistant · modèle prêt »).

<img width="1072" height="696" alt="img9" src="https://github.com/user-attachments/assets/306eac9b-6e83-459e-a1ae-5e6aa67d8a83" />

Tâche 4 (interface web) : le LLM affiné donne la bonne adresse de l'école.

<img width="1072" height="696" alt="img10" src="https://github.com/user-attachments/assets/f9d43391-bfd4-4b99-81b6-8827b9701aae" />

### Étape 5 — Lab 7 : la recherche documentaire (RAG)

Tâche 6 : rappels avec et sans RAG, pour le LLM d'origine et le LLM affiné.

<img width="1072" height="696" alt="img11" src="https://github.com/user-attachments/assets/131a7c7b-a6b6-488f-9bc7-dac0b1391d93" />

Tâches 5 et 7 : réponses avec leur ligne Sources, puis la session TEF avant et après le commit de `connaissances.md`.

<img width="1072" height="696" alt="img12" src="https://github.com/user-attachments/assets/0d80666e-be40-4226-8e8e-559f3af4998a" />

Point de contrôle : en-tête « eps-assistant · modèle prêt · RAG prêt » (version `1872d27`, 54 passages).

<img width="1072" height="696" alt="img13" src="https://github.com/user-attachments/assets/9e580015-7b91-46f7-a95d-317ee232537a" />

Tâche 5 (interface web) : réponse avec sa ligne Sources, passage [24].

<img width="1072" height="696" alt="img14" src="https://github.com/user-attachments/assets/50ba389c-cc79-4395-8832-60581509cbe4" />

Tâche 7 (interface web) : après le commit de `connaissances.md`, l'assistant connaît la session TEF (source [54], Événements).

<img width="1072" height="696" alt="img15" src="https://github.com/user-attachments/assets/604ff734-4482-4213-a044-8eb6e2e5d9f6" />

---

## Évaluation 1 — Registre de modèles et déploiement par le pipeline

### Partie 1 — Créer le registre de modèles dans S3

📸 Sortie de `get-bucket-versioning` : `"Status": "Enabled"`.

<img width="1072" height="696" alt="img16" src="https://github.com/user-attachments/assets/a760d34f-8124-4e65-a96c-dec21c850038" />

Le bucket `llm-lab-modeles-832138309846` dans la console S3, en us-east-1.

<img width="1072" height="696" alt="img17" src="https://github.com/user-attachments/assets/60716cdd-061e-40bb-88e4-693a74d450c3" />

### Partie 2 — Publier la version v1 dans le registre

Choix : ma v1 est **mon propre modèle affiné dans Colab**, `llm-lab-assistant` (assistant du llm-lab). Il passe un rappel de 15,1 % à 92,2 % sur ses questions de test. Le fichier vient de mon Google Drive. Son empreinte est `7b4785f6566add896779fc1995bb46d7f708f691733cb6bf1b6c41b4d7469a53`.

📸 Téléchargement, empreinte, envoi dans le registre, puis `aws s3 ls` : `1.9 GiB llm-lab-assistant/v1/model.gguf`.

<img width="1072" height="696" alt="img18" src="https://github.com/user-attachments/assets/b3897981-07f0-416d-b988-f81e4e51de7c" />

### Partie 3 — Décrire le modèle dans le dépôt

`deploy/modele.env` pour la v1 :

```
MODEL_NOM=llm-lab-assistant
MODEL_VERSION=v1
MODEL_S3=s3://llm-lab-modeles-832138309846/llm-lab-assistant/v1/model.gguf
MODEL_SHA256=7b4785f6566add896779fc1995bb46d7f708f691733cb6bf1b6c41b4d7469a53
SYSTEM_PROMPT="Tu es l'assistant du llm-lab, le lab cloud et IA du cours. ..."
```

### Partie 4 — Le script de déploiement : réponses

**Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?**
Le script commence par `ollama list`. Si `NOM:VERSION` existe déjà, il saute le téléchargement, la vérification et la création, puis passe directement à la bascule du `.env`. Un retour en arrière vers une version déjà installée ne coûte donc ni 2 Go de transfert depuis S3 ni la création dans Ollama. Il prend quelques secondes, et il fonctionne même si S3 est momentanément inaccessible.

**Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?**
`sha256sum -c` échoue. Le script supprime le fichier, affiche « Empreinte différente… Déploiement annulé » et s'arrête avec le code 1, donc le job `deploy` passe au rouge. L'arrêt a lieu avant la section « Bascule », donc le `.env` n'est pas modifié : l'application continue de servir l'ancien modèle.

**Pourquoi créer le modèle sous le nom `eps-assistant:v1` plutôt que `eps-assistant` ?**
Avec la version dans le nom, plusieurs versions coexistent dans Ollama. Une nouvelle version n'écrase pas l'ancienne, ce qui rend possible le retour en arrière sans téléchargement. On sait aussi exactement quelle version est en service : `/api/health` renvoie `llm-lab-assistant:v1`, et le contrôle final du pipeline vérifie précisément ce nom.

### Partie 5 — Brancher le script dans le pipeline

Le pipeline modifié passe au vert (exécution #16). Le modèle `llm-lab-assistant:v1` est téléchargé depuis le registre, vérifié, puis créé dans Ollama. L'exécution #15 a échoué parce que le fichier s'appelait d'abord `deploy/model.env` : renommé en `modele.env`, le pipeline est reparti.

<img width="1072" height="696" alt="img19" src="https://github.com/user-attachments/assets/240626b7-a3d6-41d9-8fae-d166b376b912" />

📸 L'étape « Déployer le modèle » dépliée (exécution #16) : `== Modèle demandé : llm-lab-assistant:v1`, téléchargement depuis le registre, empreinte `OK`, création dans Ollama.

<img width="1072" height="696" alt="run16" src="https://github.com/user-attachments/assets/641d4225-52ec-419a-b9e7-42ecb2b8288e" />

Après ce déploiement, `/api/health` renvoie `{"version":"cace6a9","modele":"llm-lab-assistant:v1","modele_pret":true,"rag":true,...}` : l'interface affiche le modèle `llm-lab-assistant:v1`.

---

## Évaluation 2 — Une version v2, et le retour arrière

### Partie 6 — Publier une version v2 dans le registre

**Voie choisie : B**, le modèle Colab de l'enseignant, publié sous `mon-assistant/v2`. Mon propre modèle Colab est déjà la v1, donc la v2 doit être un modèle différent. Empreinte vérifiée : `1c66c4ac937f76944c3869f77be4f8bb3ec16ecbe4d4655494d175ea97e9bc02`.

📸 Le registre contient les deux versions :

<img width="1072" height="696" alt="img20" src="https://github.com/user-attachments/assets/95b7497c-88c8-4b6a-859d-0a18ee6fbe22" />

### Partie 7 — Déployer v2 par un commit, puis revenir en arrière

Le commit de `deploy/modele.env` (`aba7ca1`, exécution #17) déploie v2. Le journal de l'étape « Déployer le modèle » montre : `== Modèle demandé : mon-assistant:v2`, le téléchargement depuis `s3://llm-lab-modeles-832138309846/mon-assistant/v2/model.gguf`, `/opt/llm/.modele-en-cours.gguf: OK`, puis la création dans Ollama. `/api/health` renvoie alors `"modele":"mon-assistant:v2"`.

📸 Journal de l'étape « Déployer le modèle » de l'exécution #17 :

<img width="1072" height="696" alt="run17" src="https://github.com/user-attachments/assets/6f62520c-1255-4cbc-873d-fe86c0c44a73" />

Après ce déploiement, `/api/health` renvoie `{"version":"aba7ca1","modele":"mon-assistant:v2","modele_pret":true,...}` et le `.env` de l'instance contient `MODEL=mon-assistant:v2` avec le prompt système de Polytechnique Sousse : l'interface affiche `mon-assistant:v2`.

**Retour arrière.** Les deux versions sont maintenant installées dans Ollama (`llm-lab-assistant:v1` et `mon-assistant:v2`). Le retour à v1 se fait par « Re-run all jobs » sur l'exécution #16 : le script trouve `llm-lab-assistant:v1` dans `ollama list` et affiche « Déjà présent dans Ollama : rien à télécharger », puis bascule le `.env`. Relancer ensuite l'exécution #17 ramène v2 de la même façon.

---

## Évaluation 3 — Interface et questions

### Partie 8 — Personnaliser l'interface

J'avais déjà réécrit `app/static/index.html` (commit `b2ee2b3`) pour en faire le « LLM Lab Assistant », au style GitHub. Voici comment cette réécriture couvre chaque point :

- **Couleur principale (8.1)** : thème sombre GitHub, accent bleu `--accent`.
- **Bandeau (8.2)** : barre du haut avec le logo, « LLM Lab Assistant / Helmi », et des étiquettes d'état (version, modèle, RAG) colorées selon l'état.
- **Messages (8.3)** : à la place des bulles, des cartes façon commentaire GitHub, avec avatar et en-tête.
- **Accueil (8.4)** : bloc d'introduction avec 6 questions suggérées, cliquables.
- **Modification personnelle (8.6)** : les sources du RAG s'affichent en étiquettes [n] avec infobulle, la page rend le Markdown (blocs de code), le code d'accès est mémorisé et Entrée envoie la question.

Les identifiants `id` d'origine ont changé, sauf `code`. C'est voulu : le JavaScript a été réécrit en même temps et le test passe.

📸 Avant la partie 8 : l'interface d'origine, « ChatBOT Polytech Helmi ».

<img width="1072" height="696" alt="img9" src="https://github.com/user-attachments/assets/306eac9b-6e83-459e-a1ae-5e6aa67d8a83" />

Après : l'interface « LLM Lab Assistant » au style GitHub (commit `b2ee2b3`), avec les étiquettes d'état, les questions suggérées et les sources [n] sous chaque réponse.

**8.5 — Le titre et le test.** Le test `test_page_accueil` vérifie que la page contient « LLM Lab ». Mon titre, « LLM Lab Assistant », a été choisi pour rester compatible avec ce test : la refonte est passée au vert du premier coup (exécution #11). Le principe reste le même : si le titre devenait « Assistant de Helmi », le job `test` échouerait et `deploy` serait ignoré, et il faudrait mettre à jour le test (`"Assistant de" in r.text`) en même temps que la page.

### Partie 9 — Questions de synthèse

**1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?**
Le modèle pèse 2 Go. GitHub refuse les fichiers de plus de 100 Mo, et chaque nouvelle version alourdirait définitivement l'historique et chaque clonage. Git sert à versionner du texte, S3 à stocker de gros fichiers. Le dépôt contient seulement la description du modèle : `deploy/modele.env`, avec son nom, sa version, son emplacement S3, son empreinte SHA-256 et son prompt système. Changer de modèle revient à modifier ce petit fichier par un commit, qui est relu, tracé et réversible.

**2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?**
L'empreinte garantit que le fichier déployé est exactement celui qui a été validé. Elle détecte un téléchargement corrompu, une erreur de fichier ou un remplacement malveillant. Si le fichier S3 était remplacé, le prochain déploiement qui le télécharge calculerait une autre empreinte : déploiement annulé, `.env` inchangé, pipeline rouge. Une limite : si `NOM:VERSION` est déjà dans Ollama, le script ne retélécharge pas. Le remplacement ne serait alors détecté qu'à la prochaine installation sur une instance neuve.

**3. Pourquoi l'étape 10 du notebook fait-elle générer une URL d'envoi dans CloudShell, plutôt que de coller des identifiants AWS dans Colab ?** (voie B : étape lue sans l'exécuter)
Les identifiants du Learner Lab donnent accès à tout le compte. Collés dans un notebook, ils peuvent rester dans le fichier `.ipynb`, dans une copie Drive ou GitHub, ou dans l'historique des sorties. L'URL présignée ne permet qu'une seule opération : l'envoi d'un objet précis, à un chemin précis, pendant une durée limitée. C'est le principe du moindre privilège : Colab ne détient jamais de secret durable.

**4. Le chemin S3 contient déjà la version (v1, v2). À quoi sert alors le versionnage du bucket ?**
Le chemin `NOM/VERSION/` n'est qu'une convention : rien n'empêche de renvoyer un autre fichier sur `.../v1/model.gguf` par erreur, ou de le supprimer. Le versionnage du bucket conserve chaque version de l'objet. On peut donc récupérer un fichier écrasé ou supprimé, et l'historique des objets sert de trace d'audit. C'est une garantie apportée par le stockage, pas une convention de nommage.

**5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir pour 20 versions successives ?**
`llm-lab-assistant:v1` était encore dans Ollama, donc le script n'a rien téléchargé ni créé. Il a seulement modifié `MODEL=` dans le `.env` et redémarré l'application. Avec 20 versions de 2 Go, il faudrait environ 40 Go dans Ollama, alors que le disque de l'instance fait 30 Go. Il faudrait :
- une politique de nettoyage : garder les 2 ou 3 dernières versions dans Ollama et supprimer les autres avec `ollama rm`, puisqu'elles restent récupérables depuis S3 ;
- une surveillance de l'espace disque ;
- côté S3, une règle de cycle de vie pour archiver ou expirer les vieilles versions et maîtriser le coût.

---

## Bonus B — Fine-tuning réussi dans Colab

Notebook `finetune/fine_tuning_colab.ipynb`. Données : 54 faits du llm-lab (216 exemples) et 5 refus. Base : `unsloth/Llama-3.2-3B-Instruct`, LoRA de rang 16, 6 époques.

| Mesure | Résultat |
|---|---|
| Rappel avant l'entraînement | 15,1 % · 0/10 |
| Perte | 2,27 → 0,002 |
| Rappel après l'entraînement | 92,2 % · 9/10 |
| Fichier | `llm-lab-assistant-q4_k_m.gguf`, 1,9 Go |
| Sur l'instance, sans RAG | 90,0 % · 8/10 (llama3.2:3b : 17,6 %) |
| Sur l'instance, avec RAG | 81,6 % · 5/10 (llama3.2:3b : 43,1 %) |

Le notebook a été exécuté sur une carte T4. Le modèle obtenu est publié dans mon registre (`llm-lab-assistant/v1`) et déployé par le pipeline (exécution #16).
