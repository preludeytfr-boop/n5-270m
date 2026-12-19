# N5-270M — préparation J0

Squelette du projet : `model/`, `data/`, `train/`, `eval/`, `export/`, `android/`. Aucune implémentation du modèle ni aucun entraînement n'est inclus à ce stade.

- `configs/n5_270m.json` : paramètres de départ, sans hypothèses supplémentaires sur l'architecture ; le nombre de paramètres reste à vérifier une fois l'architecture définie.
- `eval/tests_50.jsonl` : brouillon de 50 tests. Les neuf domaines N5 sont provisoires et à remplacer ou confirmer lorsque leur définition sera disponible ; le contrat de `<calc>` reste également à définir.
- `notebooks/kaggle_env_check.ipynb` : diagnostic à importer sur le compte Kaggle principal puis à exécuter après activation du GPU. La présence de 2 T4 dépend de l'allocation réelle.

Ne versionnez aucun secret ni poids ; les répertoires `checkpoints/` sont ignorés par Git. Un espace de sauvegarde externe est nécessaire pour transférer et restaurer les checkpoints entre sessions. `state.json` doit être sauvegardé avec chaque checkpoint, sans jeton ni identifiant sensible. Il ne suffit pas de laisser les fichiers dans `/kaggle/working`, dont le contenu est éphémère.

## Sauvegarde des checkpoints

Dossier Drive : [N5-270M-checkpoints](https://drive.google.com/drive/folders/1JoPIlB6-bWKVrd50W9Cx-MbbebdtigCP), propriétaire `preludeytfr@gmail.com`. L'accès se fait avec ce compte Google ; aucun token n'est stocké dans ce dépôt. Pour l'entraînement, mettre en place un transfert vers ce dossier et vérifier aussi la restauration effective depuis le runtime utilisé.
