# TP6 · Fine-tuning LoRA de Qwen2.5-1.5B-Instruct

Adaptation du modèle `Qwen/Qwen2.5-1.5B-Instruct` par **LoRA** pour classer une tâche écrite en texte libre en JSON :

```json
{"categorie": "...", "priorite": "...", "bloquant": "..."}
```

## Progression

- [x] Étape 0 : dépôt, environnement uv, GPU, données
- [x] Étape 1 : données et chargement du modèle (notebook 01)
- [x] Étape 2 : évaluation du modèle de base (notebook 02)
- [x] Étape 3 : fine-tuning SFT avec LoRA (notebook 03)
- [x] Étape 4 : rechargement de l'adaptateur et comparaison (notebook 04)
- [x] Étape 5 : fusion et vérification (notebook 05)
- [x] Étape 6 : README final

## Structure

```
tp6-finetuning/
├── data/                 train.jsonl (24 ex.), val.jsonl (7 ex.)
├── notebooks/            01 à 05, un notebook par étape
├── resultats/            base.json, finetune.json, fusionne.json
├── docs/                 courbes_loss.png, comparaison.png
├── adaptateur/           adaptateur LoRA (poids non versionnés)
├── modele_fusionne/      modèle fusionné (non versionné, ~3 Go)
├── requirements.txt
└── pyproject.toml
```

## Installation (Windows, GPU NVIDIA)

```powershell
uv venv
.venv\Scripts\Activate.ps1
uv pip install torch --torch-backend=auto
uv pip install transformers peft trl datasets accelerate matplotlib ipykernel "kernels==0.19.1"
```

On utilise `uv pip` (et non `uv add` / `uv run`) pour ne pas réinstaller un PyTorch CPU.
Dans les notebooks, choisir le kernel `.venv`.

## Méthode

| Élément | Valeur |
|---|---|
| Modèle de base |