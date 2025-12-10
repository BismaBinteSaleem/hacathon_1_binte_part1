# Data Model

This document outlines the data model for the Humanoid Textbook's RAG (Retrieval-Augmented Generation) system.

## Text Chunk

The core of the RAG system is the `TextChunk` entity, which represents a piece of text from the book.

-   **`chunk_id`**: A unique identifier for the text chunk (e.g., a UUID).
-   **`chapter`**: The chapter from which the chunk was extracted.
-   **`heading`**: The heading within the chapter from which the chunk was extracted. This provides more specific context.
-   **`content`**: The actual text content of the chunk.
-   **`embedding`**: A vector embedding of the `content`, used for similarity search.

## Storage

-   The `TextChunk` metadata (`chunk_id`, `chapter`, `heading`, `content`) will be stored in a PostgreSQL database (Neon).
-   The `embedding` vector will be stored in a Qdrant vector database, linked to the `chunk_id`.
