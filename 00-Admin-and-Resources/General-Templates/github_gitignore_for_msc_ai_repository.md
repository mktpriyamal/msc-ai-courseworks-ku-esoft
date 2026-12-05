# ==========================================
# 1. HEAVY MEDIA & RECORDINGS
# ==========================================
**/02-Recordings/
*.mp4
*.mkv
*.mov
*.avi
*.webm
*.mp3
*.wav
*.m4a

# ==========================================
# 2. LARGE DATASETS, MODELS & ARCHIVES
# ==========================================
*.csv
*.tsv
*.parquet
*.feather
*.h5
*.hdf5
*.pkl
*.pickle
*.pt
*.pth
*.onnx
*.safetensors
*.bin
*.sqlite
*.db
# Ignore large archives (uncomment specific folders if you want to track Final-Submission zips)
*.zip
*.tar
*.tar.gz
*.7z
*.rar
!**/Final-Submission/*.zip

# ==========================================
# 3. PYTHON & AI/ML ENVIRONMENTS
# ==========================================
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
.venv/
ENV/
env.bak/
venv.bak/
.conda/
pip-log.txt
pip-delete-this-directory.txt

# Jupyter Notebook checkpoints
.ipynb_checkpoints/
*/.ipynb_checkpoints/*

# MLflow, Weights & Biases, TensorBoard logs
mlruns/
wandb/
logs/
runs/
*.tfevents*

# ==========================================
# 4. ENVIRONMENT VARIABLES & SECRETS
# ==========================================
.env
.env.*
!.env.example
*.pem
*.key
secrets.json
credentials.json

# ==========================================
# 5. LATEX & ACADEMIC WRITING BUILDS
# ==========================================
*.aux
*.bbl
*.blg
*.fdb_latexmk
*.fls
*.log
*.out
*.synctex.gz
*.toc
*.lof
*.lot
# Word / Office temporary lock files
~$*.docx
~$*.xlsx
~$*.pptx

# ==========================================
# 6. OS & IDE METADATA (macOS / VS Code / Obsidian)
# ==========================================
.DS_Store
.AppleDouble
.LSOverride
._*
.Spotlight-V100
.Trashes

.vscode/
.idea/
*.swp
*.swo
.obsidian/workspace.json
.obsidian/workspaces.json