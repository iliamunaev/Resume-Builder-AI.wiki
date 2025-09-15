## The Goal
The step goal is to to fetch a user’s GitHub data (profile, public repos, READMEs) using the GitHub REST API and preprocess it with spaCy to extract tokens and entities.

## The Result: `fetch_github.py`
During this step I created a script `fetch_github.py` which uploads and preprocesses user data: 
- a user's `bio` and 
- a `README` content 

#### Why `bio`
The GitHub profile bio is a concise summary of a user’s professional identity, often containing key information like roles (e.g., "Software Engineer"), skills (e.g., "Python, FastAPI"), and interests (e.g., "Generative AI").

#### Why `README`
README files in public repositories often contain detailed descriptions of projects, including technologies used, project goals, and the user’s contributions. Preprocessing READMEs with spaCy allows extraction of specific skills (e.g., "TensorFlow," "Django") and project contexts that may not appear in the bio. For instance, a README stating "Built a FastAPI-based API for real-time data processing" can provide evidence of practical experience, enhancing the Resume Builder’s ability to match the user’s skills to job vacancies.

### GitHub API
How to use GitHub API and get tokens read [Quickstart for GitHub REST API](https://docs.github.com/en/rest/quickstart)

### 1. Use config for tokens
```python
from config import GITHUB_TOKEN, GITHUB_USERNAME
```
### 2. 

```python
github_data["profile"] = profile_resp.json().get("bio", "")

readme_content = base64.b64decode(readme_resp.json()["content"]).decode("utf-8")

```