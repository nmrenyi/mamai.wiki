Welcome to the mamai wiki!

# Goals
1. On device (offline) generation
2. Quality response
3. For nurses/midwives/pregnant women
4. Swahili / English?

# Things to work on

## Setup
1. Replace the initial download of 4.4G model files.
    - Previous solutions (top 3) from Gemma 3n impact challenge still use download at first
        - Download from Huggingface directly, could be faster than private server? Needs to agree to Google terms.
        - Enable resume downloading 
        - Wakelock to protect the downloading from screen lock.
2. Fix the GPU starting failure on my Pixel 7.

## Conversation
1. Enable multi turn conversation

## Evaluation
1. Find / Create the dataset to evaluate the answer quality.
2. Evaluate the Swahili ability.
3. Evaluate generation speed.

## Documents
1. Examine input documents quality
2. Check document segmentation strategy.
3. Make the document preprocessing easy so that people could add any document they want, good for the community use.

## RAG
1. How many documents to retrieve, how to retrieve (BM25, embedding similairty)
2. Check and improve prompts for generation

## Model
1. Currently we use Gemma 3n E4B IT. Other choices include Gemma 3n E2B IT, Gemma 3 1B/270M, MedGemma, or maybe other small models/medical models that could fit on device.
2. Improve Swahili ability of the model (fine-tuning, add a small translation module?)


## Input modality
1. Enable multimodality input (images, video, audio)
2. For audio input, we use Whisper for text transcription?

## Refer to the Gemma 3n challenge for good ideas