# TP6 : Fine-tuning d'un LLM avec LoRA

Adaptation de `Qwen/Qwen2.5-1.5B-Instruct` à une tâche de classification : à partir d'une
tâche en texte libre, le modèle répond uniquement avec un JSON
`{"categorie": ..., "priorite": ..., "bloquant": ...}`.

Données : `data/train.jsonl` (24 exemples) et `data/val.jsonl` (7 exemples).

## Avancement

- [x] Étape 0 : initialisation du projet, données
- [x] Étape 1 : chargement des données et du modèle de base
- [x] Étape 2 : évaluation du modèle de base (référence)
- [ ] Étape 3 : fine-tuning SFT avec LoRA
- [ ] Étape 4 : sauvegarde, rechargement et évaluation de l'adaptateur
- [ ] Étape 5 : fusion de l'adaptateur et vérification
- [ ] Étape 6 : rendu

> Installation : `uv venv`, puis `uv pip install torch --torch-backend=auto`, puis
> `uv pip install transformers peft trl datasets accelerate matplotlib ipykernel`
> (voir `requirements.txt`). Ne pas utiliser `uv run`/`uv sync` : ils réinstalleraient PyTorch sans GPU.
