> Base de connaissances de l'assistant du llm-lab : tirée des fiches du cours (docs/evaluation, étapes 1 à 5, et « État final, aide et nettoyage »).
> Un passage par paragraphe. Chaque passage nomme son étape et son symptôme, pour être retrouvé seul.
> Les lignes qui commencent par > sont des notes, ignorées par l'application.

## Vue d'ensemble du lab

Le llm-lab se fait en cinq étapes : étape 1, repartir de zéro ; étape 2 (Lab 4), recréer le service avec CloudFormation ; étape 3 (Lab 5), le pipeline CI/CD ; étape 4 (Lab 6), le modèle affiné eps-assistant ; étape 5 (Lab 7), la recherche documentaire (RAG).

Tout le lab se fait dans la région AWS us-east-1, United States (N. Virginia). Il faut vérifier la région en haut à droite de la console AWS avant toute commande.

Pour ouvrir la console AWS du Learner Lab : AWS Academy > cours AWS Academy Learner Lab > Modules > Launch AWS Academy Learner Lab > Start Lab. Le point à côté de « AWS » passe du rouge au vert en 1 à 3 minutes ; cliquer alors sur AWS.

Pour se connecter à l'instance llm-lab : Console EC2 > instance llm-lab > Connect > Session Manager > Connect, puis sudo -i et cd /opt/llm pour passer administrateur dans le dossier de l'application.

## Étape 1 : repartir de zéro

L'étape 1 efface les ressources des essais précédents : la pile llm-lab, les instances llm-manuel, le dépôt d'images ECR llm-app, le registre de modèles S3, les groupes de sécurité launch-wizard et l'ancienne copie du dépôt dans CloudShell. On colle le bloc de commandes en entier dans CloudShell. Attendu : six titres, chacun suivi de supprimé, aucun, aucune ou fait.

À l'étape 1, il ne faut rien supprimer d'autre à la main. En particulier, la pile CloudFormation dont le nom commence par c suivi de chiffres et de lettres appartient au Learner Lab lui-même.

À l'étape 1, on repart d'un dépôt GitHub neuf : Use this template > Create a new repository, nom llm-lab, visibilité Public. Le dépôt doit être public, car l'instance le clone sans mot de passe à l'étape 2.

À l'étape 1, si le nom llm-lab est déjà pris sur votre compte GitHub, renommez l'ancien dépôt (Settings > Repository name, par exemple llm-lab-ancien), ou choisissez un autre nom et utilisez-le partout à la place de llm-lab.

À l'étape 1, si la suppression de la pile donne DELETE_FAILED, ou si la commande ne rend pas la main après 10 minutes : Console CloudFormation > pile llm-lab > Delete, puis relancez le bloc.

Vérification de fin d'étape 1 dans CloudShell : aws sts get-caller-identity donne votre numéro de compte à 12 chiffres ; describe-stacks sur llm-lab répond « Stack with id llm-lab does not exist » ; describe-repositories rend une ligne vide.

## Étape 2 : CloudFormation (Lab 4)

À l'étape 2, tâche 0, on crée d'abord le dépôt d'images ECR avec aws ecr create-repository --repository-name llm-app --region us-east-1. Le pipeline de l'étape 3 y range chaque version de l'application.

À l'étape 2, on déploie la pile avec aws cloudformation deploy --stack-name llm-lab --template-file infra/stack.yaml, en passant les paramètres AccessCode (votre code d'accès) et RepoUrl (l'adresse de votre dépôt GitHub). Attendu après 40 secondes environ : Successfully created/updated stack - llm-lab.

Après le déploiement de la pile à l'étape 2, le script de démarrage travaille encore : Docker, clonage du dépôt, construction de l'image, Ollama et le modèle. Le service est prêt environ 4 minutes 30 après la création de la pile. On suit l'installation avec sudo tail -f /var/log/llm-lab-setup.log, qui se termine par success.

L'adresse du service est donnée par la sortie Url de la pile : aws cloudformation describe-stacks --stack-name llm-lab --query "Stacks[0].Outputs" --output table. Il faut l'ouvrir en http://, pas en https://. L'adresse publique change à chaque redémarrage de l'instance.

Pile en ROLLBACK_COMPLETE à l'étape 2 : lire la première ligne rouge de l'onglet Events de la console CloudFormation, puis supprimer la pile avant de la relancer.

Erreur « Parameter validation failed » sur AccessCode à l'étape 2 : le code d'accès doit compter au moins 6 caractères.

À l'étape 2, si la page répond mais que l'en-tête dit « modèle absent » après 10 minutes : lire la fin de /var/log/llm-lab-setup.log, puis relancer à la main cd /opt/llm && sudo docker compose exec ollama ollama pull llama3.2:3b.

À l'étape 2, si la page ne répond pas du tout après 10 minutes : lire /var/log/llm-lab-setup.log. Une erreur de clonage signale un dépôt GitHub privé ou une URL de dépôt fausse.

À l'étape 2, l'instance est une t3.large avec 30 Gio de disque gp3. On peut passer en m7i.large, environ 1,5 fois plus rapide mais 20 % plus chère, en relançant deploy avec InstanceType=m7i.large. Les paramètres non cités gardent leur valeur.

Le code d'accès est déclaré NoEcho dans la pile : il est masqué dans la console CloudFormation, mais il reste lisible en clair sur l'instance, dans /opt/llm/.env.

## Étape 3 : le pipeline CI/CD (Lab 5)

Le pipeline de l'étape 3 a deux étages : test tourne sur une machine de GitHub, sans accès à AWS ; deploy tourne sur un exécuteur (runner) installé sur votre instance. L'exécuteur hérite du rôle de l'instance, donc aucune clé AWS n'est stockée dans GitHub.

Pour installer l'exécuteur GitHub à l'étape 3 : GitHub > dépôt > Settings > Actions > Runners > New self-hosted runner, Linux x64. Sur l'instance, passer en ec2-user avec sudo -iu ec2-user, puis coller les commandes Download et Configure de la page GitHub.

À l'étape 3, la commande shasum -a 256 -c répond « shasum: command not found » : ce programme n'existe pas sur Amazon Linux 2023. Ignorez l'erreur, ou remplacez shasum -a 256 -c par sha256sum -c.

À l'étape 3, l'exécuteur s'installe comme service avec sudo ./svc.sh install ec2-user puis sudo ./svc.sh start. Il ne faut pas lancer ./run.sh : le service le remplace. Sur GitHub, l'exécuteur doit apparaître avec l'état Idle.

Erreur « Must not run with sudo » en configurant l'exécuteur à l'étape 3 : vous êtes root. Tapez exit, puis sudo -iu ec2-user.

À l'étape 3, config.sh signale un jeton expiré : le jeton de la page New self-hosted runner dure une heure. Rechargez la page pour en obtenir un nouveau.

Le job deploy reste en attente avec « Waiting for a runner » : l'instance est arrêtée, ou le service de l'exécuteur est absent. Vérifiez avec sudo ./svc.sh status dans le dossier actions-runner.

Erreur « permission denied » sur le socket Docker pendant le déploiement : l'exécuteur doit être installé pour ec2-user. Faites sudo ./svc.sh uninstall, puis reprenez l'installation de l'exécuteur.

Erreur « name unknown: The repository with name 'llm-app' does not exist in the registry » ou RepositoryNotFoundException dans le pipeline : le dépôt ECR llm-app n'existe pas. Dans CloudShell, aws ecr create-repository --repository-name llm-app --region us-east-1, puis Actions > l'exécution en échec > Re-run failed jobs.

Pour activer le pipeline à l'étape 3, on copie pipeline/ci-cd.yml dans un nouveau fichier .github/workflows/ci-cd.yml (Add file > Create new file), puis Commit changes sur main. Attendu : test vert en 25 à 35 secondes, puis deploy en 15 secondes environ, avec « Version abc1234 en service ».

À l'étape 3, quand on modifie le titre dans app/static/index.html, il faut garder « LLM Lab » au début de la balise title : un test le vérifie, et le pipeline refuse sinon de déployer.

Quand un test échoue, le job test est rouge et deploy est ignoré (icône grise) : la version en service ne change pas. Exemple de l'étape 3 : passer MAX_CARACTERES à 400000 fait échouer test_message_trop_long.

Pour revenir à une version précédente de l'application : onglet Actions > ouvrir une ancienne exécution verte > Re-run all jobs. Le pipeline redéploie l'image de ce commit, sans nouveau commit.

## Étape 4 : le modèle affiné (Lab 6)

À l'étape 4, le modèle affiné eps-assistant (fichier GGUF de 2 Go) se télécharge depuis Google Drive avec curl, puis se crée dans Ollama avec le script finetune/creer_modele.sh, copié dans le conteneur ollama. Le script reprend le gabarit de prompt de llama3.2:3b, indispensable au modèle affiné.

À l'étape 4, si le fichier GGUF téléchargé ne fait que quelques Ko et commence par <!do ou <htm, vous avez reçu une page web : le fichier Drive n'est pas partagé publiquement, ou Google limite les téléchargements. Prévenez l'enseignant ou réessayez plus tard. Le bon fichier fait 1.9G et commence par GGUF.

À l'étape 4, « ls finetune : No such file or directory » signifie que votre dépôt date d'avant l'ajout du fine-tuning. Récupérez creer_modele.sh, env-eps.exemple, evaluer.py et test.jsonl depuis le dépôt du cours avec curl, dans un dossier finetune.

Erreur « docker compose : no configuration file provided » : vous n'êtes pas dans le dossier de l'application. Faites cd /opt/llm.

Réponses incohérentes ou qui ne s'arrêtent pas avec le modèle affiné : le modèle a été créé sans gabarit de prompt. Refaites la création avec creer_modele.sh, pas avec un Modelfile écrit à la main.

L'en-tête affiche « eps-assistant · modèle absent » : le modèle n'a pas été créé. Vérifiez avec docker compose exec ollama ollama list. Si eps-assistant:latest y figure et répond, votre app/main.py est antérieur au correctif qui accepte le suffixe :latest.

Pour changer de modèle, on modifie la ligne MODEL du fichier /opt/llm/.env (par exemple sed -i 's|^MODEL=.*|MODEL=eps-assistant|' .env), puis docker compose up -d --no-build. On vérifie avec curl -s localhost/api/health, qui affiche modele et modele_pret.

Le pipeline ne remplace que la ligne APP_IMAGE de .env : le choix du modèle (MODEL), le prompt système (SYSTEM_PROMPT) et RAG restent ceux de l'instance après un déploiement.

Le script evaluer.py tourne dans le conteneur de l'application et joint Ollama par http://ollama:11434. L'erreur « Connection refused » vient d'une adresse localhost : dans le conteneur, Ollama ne s'appelle pas localhost.

À l'étape 4, le modèle affiné retrouve 87 % des informations sur 58 questions de test, contre 20 % pour llama3.2:3b. Il invente encore parfois, par exemple sur l'internat ou les dates limites des tranches.

## Étape 5 : le RAG (Lab 7)

À l'étape 5, le RAG découpe app/connaissances.md en passages, un par paragraphe, et calcule leurs embeddings avec le modèle bge-m3. À chaque question, il retient au plus RAG_K passages (3 par défaut) dont la similarité dépasse RAG_SEUIL (0,45), et les ajoute au prompt système.

À l'étape 5, on installe le modèle d'embedding avec docker compose exec ollama ollama pull bge-m3 (environ 1,2 Go), puis on active la recherche en ajoutant RAG=1 dans /opt/llm/.env et en relançant docker compose up -d --no-build.

À l'étape 5, la commande ollama stop NOM décharge un modèle de la mémoire sans le supprimer ; ollama rm NOM le supprime. ollama ps montre les modèles en mémoire, ollama list les modèles installés.

La route /api/recherche montre les passages que la recherche trouve pour une question, avec leur similarité. Il faut lui passer le code d'accès dans l'en-tête x-access-code.

Pour modifier les connaissances de l'assistant, on édite app/connaissances.md sur GitHub et on fait Commit changes : le pipeline redéploie l'application, qui recalcule l'index au démarrage. Il faut une ligne vide avant chaque titre ## et entre deux paragraphes. Aucun modèle n'est réentraîné.

## Mémoire et disque

L'instance t3.large a 7,8 Go de mémoire. Trois modèles chargés en même temps (llama3.2:3b, eps-assistant et bge-m3) la saturent : réponses très lentes ou « erreur du serveur de modèle ». Déchargez le modèle inutilisé avec docker compose exec ollama ollama stop NOM, et vérifiez avec free -h.

Erreur « No space left on device » ou « curl: (23) Failure writing output » : le disque de 30 Go est plein. Vérifiez avec df -h /, supprimez les anciennes images avec docker image prune -af, et les anciennes versions de modèles avec docker compose exec ollama ollama rm NOM:VERSION. Chaque modèle occupe environ 2 Go.

Interface web inchangée après une modification : le pipeline n'a pas fini, ou le navigateur garde l'ancienne page en cache. Vérifiez l'onglet Actions, puis rechargez avec Ctrl + F5.

## Changer de compte Learner Lab

Les ressources AWS (instance, modèles, dépôt d'images, registre S3) ne peuvent pas passer d'un compte Learner Lab à un autre. Dans un nouveau compte, gardez votre dépôt GitHub actuel et refaites : étape 1 (sauf 1.3), étape 2 (ECR et pile), l'exécuteur de l'étape 3 après avoir supprimé l'ancien (Remove runner > Force remove), et l'étape 5 (bge-m3 et RAG=1).

Après un changement de compte Learner Lab, remplacez l'ancien numéro de compte par le nouveau dans la ligne MODEL_S3 de deploy/modele.env (et de deploy/v1.env, deploy/v2.env s'ils existent), puis Commit changes.

## Nettoyage

À la fin du cours, le registre de modèles S3 coûte quelques centimes par mois. Comme il est versionné, aws s3 rb --force ne suffit pas à le supprimer : il faut effacer toutes les versions d'objets avec le petit script Python boto3 de la fiche « État final, aide et nettoyage ».

Erreur « No module named 'boto3' » dans CloudShell : installez-le avec pip3 install --user boto3, puis relancez la commande.

## Dépannage du RAG (étape 5)

L'en-tête de l'interface affiche « RAG sans embedding » : le modèle d'embedding bge-m3 n'est pas installé. Installez-le avec docker compose exec ollama ollama pull bge-m3.

/api/health affiche "passages":0 plus d'une minute après le démarrage : l'index du RAG a échoué. Lisez docker compose logs app --tail 20 ; une ligne index_reporte le confirme. Posez une question dans l'interface pour relancer le calcul de l'index.

Réponse « Échec : recherche impossible » dans l'interface : Ollama ne répond pas ou le modèle bge-m3 est absent. Vérifiez avec docker compose exec ollama ollama list.

Après un commit de app/connaissances.md, le nombre de passages n'a pas changé : le pipeline n'a pas fini ou a échoué (voir l'onglet Actions), ou il manque la ligne vide avant le nouveau titre ##.
