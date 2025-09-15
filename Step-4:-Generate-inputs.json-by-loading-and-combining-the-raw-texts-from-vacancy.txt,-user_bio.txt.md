## Goal

Assemble all raw inputs your Resume/Matcher pipeline needs into a single JSON file by:
- Reading the vacancy and user bio from local text files, 
- Fetching your GitHub profile bio and a few repo READMEs via the GitHub REST API,
- Cleaning and NLP-preprocessing the text with spaCy,
- Emitting a consolidated `data/inputs.json` ready for downstream models.

## What this script does

1.  **Loads config**: `GITHUB_TOKEN`, `GITHUB_USERNAME`.
2.  **Fetches GitHub**:
    -   Profile bio: `GET /users/{username}`
    -   Public repos: `GET /users/{username}/repos`
    -   README per repo (first 3): `GET /repos/{username}/{repo}/readme`
        (base64-decoded)
3.  **Cleans text**: normalizes via `utils.clean_text`.
4.  **spaCy NLP**:
    -   Tokenizes (lowercased lemmas, stopwords/punct removed)
    -   Extracts named entities (text + label)
5.  **Builds output JSON**:
    -   `vacancy` (from `data/vacancy.txt`)
    -   `user_bio` (from `data/user_bio.txt`)
    -   `github_profile` (raw bio string)
    -   `github_repos` (list of `{name, readme}` objects)
6.  **Writes** `data/inputs.json` and prints a quick sanity summary.

------------------------------------------------------------------------

## Why include both local files and GitHub content?

-   **Vacancy (`vacancy.txt`)**: the target spec you'll match against.
-   **User bio (`user_bio.txt`)**: your tailored personal summary (often
    longer/richer than GitHub bio).
-   **GitHub bio**: short, high-signal overview (roles/keywords).
-   **Repo READMEs**: concrete tech signals and project context that
    don't always fit in bios (e.g., stacks, patterns, data links).

------------------------------------------------------------------------

## Key functions and structure

### `fetch_github_data(username, token) -> dict`

-   Auth header: `{"Authorization": f"token {token}"}`

-   Profile bio → `github_data["profile"]`

-   Repos listing → iterate first 3

-   README fetch → decode `content` from base64; fall back to empty
    string if missing

-   Returns:

    ``` json
    {
      "username": "your-username",
      "profile": "short bio ...",
      "repos": [
        {"name": "repo1", "readme": "cleaned text ..."},
        {"name": "repo2", "readme": "cleaned text ..."}
      ]
    }
    ```

### `spacy_tokens_and_ents(text) -> dict`

-   Cleans text, runs `en_core_web_sm`

-   Returns:

    ``` json
    {
      "tokens": ["fastapi", "build", "api", ...],
      "entities": [["FastAPI", "ORG"], ["TensorFlow", "ORG"], ...]
    }
    ```

### `preprocess_github_data(github_data) -> dict`

-   Applies `spacy_tokens_and_ents` to the profile and each README

-   Output shape:

    ``` json
    {
      "username": "...",
      "profile": {"tokens": [...], "entities": [...]},
      "repos": [
        {"name": "repo1", "tokens": [...], "entities": [...]},
        ...
      ]
    }
    ```


**Console output (example):**

    Generated inputs.json:
    Vacancy length: 1245 characters
    User bio length: 388 characters
    GitHub profile: Software Engineer | Python, FastAPI, Generative AI
    GitHub repos: ['Resume-Builder-AI', 'json-monitor', 'my-activity']

    Inputs generation successful!

**Resulting `data/inputs.json` (shape):**

``` json
{
  "vacancy": "....",
  "user_bio": "....",
  "github_profile": "short bio text ...",
  "github_repos": [
    {"name": "repo1", "readme": "decoded + cleaned README"},
    {"name": "repo2", "readme": "decoded + cleaned README"}
  ]
}
```
## Quick examples

**Bio example (input):**\
`"Software Engineer | Python, FastAPI, Generative AI"`

**spaCy output:**\
`tokens`:
`["software", "engineer", "python", "fastapi", "generative", "ai"]`\
`entities`: e.g., `[("Python", "LANGUAGE"), ("FastAPI", "ORG")]`
*(labels depend on the model)*

**README example (input):**\
`"Developed a real-time API using FastAPI and TensorFlow"`

**spaCy output:**\
`tokens`:
`["develop", "real", "time", "api", "use", "fastapi", "tensorflow"]`\
`entities`: e.g., `[("FastAPI", "ORG"), ("TensorFlow", "ORG")]`

------------------------------------------------------------------------

