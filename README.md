```markdown
# Lab 04: Word Embeddings and Word2Vec

This lab focuses on the implementation and analysis of word embeddings by implementing data preprocessing, training a Word2Vec model, and adding a PCA visualization.

## Lab Objectives
*   **Data Preprocessing**: Clean and tokenize raw text to build a vocabulary and generate training pairs (e.g., Skip-gram context windows).
*   **Model Training**: Implement the Word2Vec architecture to learn dense, low-dimensional vector representations of words.
*   **Dimensionality Reduction**: Use PCA (Principal Component Analysis) to project high-dimensional embeddings into a 2D space for semantic analysis.

## Implementation Steps

### 1. Data Preprocessing
*   **Tokenization**: Clean the input corpus by removing punctuation and converting text to lowercase.
*   **Vocabulary Building**: Map unique words to integer IDs and filter out infrequent tokens to reduce noise.
*   **Sliding Window**: Generate training samples by identifying context words within a fixed radius of a target word.

### 2. Training the Model
*   **Embedding Layers**: Initialize weight matrices for both input and output word representations.
*   **Optimization**: Use a loss function (like Negative Sampling) to maximize the dot product of co-occurring words while minimizing it for random noise words.
*   **Backpropagation**: Update word vectors using gradient descent to capture semantic relationships.

### 3. PCA Visualization
*   **Extraction**: Retrieve the learned weights from the embedding layer.
*   **Projection**: Apply PCA to reduce the vectors to two dimensions.
*   **Analysis**: Plot the results to verify that semantically similar words (e.g., "man" and "woman" or "run" and "jump") cluster together spatially.

## Checkpoint Guidance
*   **Cosine Similarity**: When asked to evaluate the model, use cosine similarity to find the "nearest neighbors" of specific keywords.
*   **Vector Analogies**: Test the model's reasoning capabilities by performing vector arithmetic (e.g., $vec(\text{"king"}) - vec(\text{"man"}) + vec(\text{"woman"}) \approx vec(\text{"queen"})$).
*   **Hyperparameter Impact**: Observe how changes to the window size or embedding dimension alter the quality of the clusters in your PCA plot.
```
