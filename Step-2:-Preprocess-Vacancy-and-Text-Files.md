## The Goal
The step goal is to prepare both vacancy and user data for embedding and semantic matching. For example, if a vacancy states “Python developer, 3+ years, FastAPI experience” and a resume mentions “Built FastAPI apps”, the system can align these strengths.

## Result: `preprocess.py`
During this step I created a script `preprocess.py` which uploads and preprocesses two inputs: 
- a job vacancy description (text) stored in `data/vacancy.txt` and 
- a user-provided file (such as a resume or personal bio) stored in `data/user_bio.txt`

### 1. Initialize a spaCy language model for natural language processing (NLP)
```python
import spacy


nlp = spacy.load("en_core_web_sm")
```
#### Why `spaCy`?
Using spaCy, it cleans and tokenizes the text, then extracts key entities like skills, roles, and job titles.

#### Model: `en_core_web_sm`
**en_core_web_sm** is a lightweight English language processing model optimized for CPU. Components: tok2vec, tagger, parser, senter, ner, attribute_ruler, lemmatizer.

### 2. Read file and pProcess with spaCy
```python
# Read file
raw_text = Path(file_path).read_text(encoding="utf-8")

# Clean raw text, return only words, letters
text = clean_text(raw_text)

# Process with spaCy
doc = nlp(text)
```
### 3. Extract tokens (words, excluding punctuation/stopwords if exists)
```python
tokens = [token.text.lower() for token in doc if not token.is_punct and not token.is_stop]
```
#### Example tokens:
```python 
doc = nlp("Software Developer with strong Python skills.")
```
`spaCy` splits the text into tokens (words, punctuation, symbols): "Software", "Developer", "with", "strong", "Python", "skills", "."

```python
if not token.is_punct
```

Filters out punctuation tokens. Example: ".", "!", "?" → dropped.

```python
if not token.is_stop
```

Filters out stop words (common words that usually don’t carry much meaning). Examples: "with", "and", "the", "is".

This keeps only the more meaningful content words.

```python
token.text.lower()
```
Takes the token text and converts it to lowercase, so "Python" → "python".

Normalization step: avoids treating "Python" and "python" as different words.

```python
# Output
['software', 'developer', 'strong', 'python', 'skills']
```
