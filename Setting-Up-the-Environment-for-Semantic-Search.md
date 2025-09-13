### Setup virtual environment and activate
```bash
python3 -m venv .venv_resume
source .venv_resume/bin/activate
```

### Install requarements
```bash
pip install sentence-transformers faiss-cpu spacy requests
```
- sentence-transformers: For generating embeddings (e.g., turning vacancy text and GitHub data into vectors).
- faiss-cpu: For efficient vector similarity search (CPU version; switch to faiss-gpu if you have a local GPU).
- spacy: For text preprocessing (tokenization, entity extraction from resumes/vacancies).
- requests: For fetching GitHub API data (e.g., repos, READMEs).

### Create requirements.txt
```bash
python -m pip freeze > requirements.txt
```