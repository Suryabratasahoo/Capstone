# Multi-Modal Route Recommendation System

A semantic-search and deep-learning-powered route recommendation engine for Indian Railways transit. Given a natural-language query (e.g. "clean AC coach with punctual arrival and good catering"), the system evaluates passenger sentiment across multiple transit dimensions and returns top-ranked routes rated out of 5.0 stars.

---

## Architecture Overview

The recommendation system implements a Two-Stage Hybrid NLP Architecture:

1. Offline Aspect-Based Sentiment Analysis (RoBERTa):
   - Passenger transit reviews contain multi-clause, multi-aspect feedback (e.g., "Clean coaches but train was 2 hours late and food was poor").
   - A RoBERTa (Robustly Optimized BERT) model parses reviews across 6 transit operational dimensions:
     * Cleanliness & Hygiene (Clean Coaches vs. Needs Cleanliness)
     * Punctuality & Schedule (Punctual Service vs. Subject to Delays)
     * AC & Berth Comfort (Comfortable AC vs. AC Cooling Issues)
     * Catering & Food Quality (Good Pantry Food vs. Pantry Food Issues)
     * Amenities & Water/Charging (Working Amenities vs. Utility Shortage)
     * Staff Conduct & Safety (Helpful Onboard Staff vs. Staff Conduct Concerns)
   - Route-level sentiment polarities, aspect tags, and community signals are computed and serialized into `processed_data_train.pkl`.

2. Online Real-Time Semantic Retrieval (all-MiniLM-L6-v2):
   - For interactive user queries, low latency (<50ms) is essential.
   - The query is encoded into 384-dimensional dense semantic vectors using a distilled bi-encoder (`all-MiniLM-L6-v2`).
   - Cosine similarity is computed between query vectors and pre-computed route profile embeddings.

3. Hybrid Multi-Criteria Scoring Formula:
   - Final Route Score = 0.75 * SemanticSimilarity + 0.15 * RoBERTaAspectSentiment + 0.10 * LogScaledUpvotes
   - Scaled Rating (1.0 to 5.0 Stars) = 1.0 + (FinalScore * 4.0)

---

## Project Structure

```
rec_backend/
|-- roberta_sentiment.py       # RoBERTa Aspect-Based Sentiment Analysis pipeline
|-- data_processor.py          # Data ingestion, review aggregation, aspect extraction, caching
|-- recommender.py             # Semantic search engine, cosine similarity & scoring logic
|-- api.py                     # FastAPI REST API server
|-- main.py                    # CLI / Interactive evaluation interface
|-- requirements.txt           # Python dependencies
|-- reviews_train.csv          # Raw train review dataset (~10,000 reviews)
|-- bus_reviews.csv            # Inter-city bus review dataset
|-- processed_data_train.pkl   # Serialized route aggregations and aspect tags
`-- embeddings_cache_train.pkl # Serialized semantic route embeddings
```

---

## Setup & Dependencies

### Prerequisites
- Python 3.9+
- PyTorch and HuggingFace Transformers

### Installation

```bash
pip install -r requirements.txt
```

Core libraries:
- `torch` & `transformers`: RoBERTa transformer tokenization and sequence classification
- `sentence-transformers`: Dense embedding generation (MiniLM-L6-v2)
- `scikit-learn`: Cosine similarity matrix operations
- `pandas` & `joblib`: Review dataset transformations and disk caching
- `fastapi` & `uvicorn`: Asynchronous REST API serving

---

## Execution Modes

### 1. RoBERTa Aspect-Based Sentiment CLI
Evaluate any passenger review with the fine-grained RoBERTa transit ABSA pipeline:

```bash
python roberta_sentiment.py --text "Coaches were neat and clean and train arrived on time, but pantry food was terrible."
```

Output:
```
======================================================================
  RoBERTa Aspect-Based Sentiment Analysis (ABSA) Pipeline
  Target Architecture: cardiffnlp/twitter-roberta-base-sentiment-latest
======================================================================

Passenger Review:
  "Coaches were neat and clean and train arrived on time, but pantry food was terrible."

----------------------------------------------------------------------
Engine Mode           : RoBERTa ABSA Engine (Contextual Pipeline)
Overall Sentiment     : -0.40 (NEGATIVE)
Aggregate Confidence  : 85.0%
Extracted Highlights  : ['Clean Coaches', 'Punctual Service', 'Pantry Food Issues']
----------------------------------------------------------------------
Fine-Grained Aspect Breakdown (6 Transit Dimensions):
  [+] Cleanliness & Hygiene      -> Clean Coaches
      Polarity: +0.60 | Confidence: 80.0% | Context: "Coaches were neat and clean"
  [+] Punctuality & Schedule     -> Punctual Service
      Polarity: +0.60 | Confidence: 80.0% | Context: "train arrived on time"
  [-] Catering & Pantry Food     -> Pantry Food Issues
      Polarity: -0.65 | Confidence: 85.0% | Context: "pantry food was terrible"
======================================================================
```

### 2. Full System CLI
Run semantic search across trains:

```bash
python main.py --query "clean coaches and fast express" --top-n 3
```

Evaluate a raw review through main:
```bash
python main.py --roberta-eval "Delayed by 2 hours and dirty washrooms"
```

### 3. REST API Server
Start the FastAPI microservice on port 8000:

```bash
python api.py
```

Endpoint documentation is available at `http://localhost:8000/docs`.
GET `/recommend?query=clean+fast+punctual&top_n=3`
GET `/train/{train_number}`
