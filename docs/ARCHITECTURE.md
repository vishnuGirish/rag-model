# Architecture — RAG Model

## System Diagram

```

           +---------------+
           |  Input Text  |
           +---------------+
                   |
                   |
                   v
           +---------------+
           |  Retrieval  |
           +---------------+
                   |
                   |
                   v
           +---------------+
           |  Generation  |
           +---------------+
                   |
                   |
                   v
           +---------------+
           |  Output Text  |
           +---------------+
           
```

## Flow

**Step 1: Data Preprocessing**
Preprocessing the dataset for training the model

**Step 2: Model Training**
Training the RAG model using the preprocessed dataset

**Step 3: Model Evaluation**
Evaluating the performance of the trained model on a test dataset

## Key Files

| File | Purpose |
|---|---|
| `model.py` | RAG model definition |
| `train.py` | Model training script |

## Tech Stack

- **Python**
- **PyTorch**
- **Transformers**
