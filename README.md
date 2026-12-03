LearnSnap Geni AI Education Assistant
<a href="https://res.cloudinary.com/j5sgpt86/video/upload/v1796107013/Major_Project_Video.mp4">
  <img width="727" height="278" alt="Project Demo - Click to Watch Video" src="https://github.com/user-attachments/assets/87d10238-725b-48c1-a16b-e93b9dc6cf89" />
</a>
LearnSnap is a Generative AI-based education platform intended to make learning more interactive, contextual, and personalized. It brings study-document understanding, question generation, communication-skill assessment, research assistance, and career preparation into one environment.

The project combines Retrieval-Augmented Generation (RAG), Natural Language Processing (NLP), language models, semantic embeddings, and document-processing workflows. Learners can work with their own study material, generate practice questions, receive feedback on assessment tasks, explore research topics, and compare resume profiles with job requirements.
Problem Statement
Traditional learning workflows often require students to use separate tools for reading notes, preparing questions, researching topics, practising communication skills, and improving resumes. Static resources may not provide contextual explanations or immediate feedback, while manual preparation and evaluation can be time-consuming.

LearnSnap proposes an integrated assistant that supports these activities through document-grounded question answering, automated assessments, research tools, and resume-to-role matching.
Objectives
- Make uploaded study documents easier to search, understand, summarize, and revise.
- Generate objective and subjective practice questions from notes.
- Support reading, writing, and listening assessments with automated evaluation and feedback.
- Route research queries to suitable information sources and calculation tools.
- Analyse resumes against job requirements and identify potential skill gaps.
- Bring academic learning and career-development assistance into one platform.
Core Modules
1. PDF Management and RAG-based Document Assistant
The PDF module allows learners to upload and manage study documents and ask questions about their contents.

Document workflow
1. Validate an uploaded PDF.
2. Extract page text using PDF-processing libraries such as pdfplumber and PyPDF2.
3. Load document content using LangChain's PyPDFLoader.
4. Split long text into overlapping chunks using CharacterTextSplitter. The project report gives an example of 1,000-character chunks with 200-character overlap.
5. Generate semantic vectors using HuggingFaceEmbeddings.
6. Index and search vectors using FAISS.
7. Retrieve relevant chunks for the learner's question.
8. Pass retrieved context and the query to a RetrievalQA chain backed by Llama 3.1 through Ollama.
The goal of RAG is to ground generated responses in the learner's uploaded material rather than relying only on a language model's general knowledge.
2. Notes Assessment
Learners can provide notes or text and generate practice questions to check their understanding. The project describes objective and subjective assessments supported by two approaches.
- Objective assessment: Creates multiple-choice questions by identifying key nouns in sentences and using other extracted nouns as distractors.
- Subjective assessment: Creates open-ended prompts from meaningful text chunks and uses corresponding source sentences as reference answers.
- NLP-based pipeline: Uses spaCy for sentence segmentation and part-of-speech tagging. NLTK sentence tokenization and a custom RegexpParser grammar are described for extracting chunks used in subjective questions.
- LLM-driven pipeline: Uses prompt-based generation for more context-aware multiple-choice and open-ended questions. The report describes Llama 3.1 through Ollama as the model interface.
The two approaches are intended to balance lightweight rule-based processing with richer language-model-generated questions.
3. Reading, Writing, and Listening Assessment
This module evaluates communication and comprehension skills through generated tasks and automated feedback.
Assessment	Workflow described in the project
Reading	Generate a passage with an LLM, convert it to audio using gTTS, collect the learner's transcription, compare it word by word with the original, calculate an accuracy score, and generate feedback.
Listening	Generate a shorter passage, convert it to audio, collect a transcription, evaluate accuracy on a 1–5 scale, and provide feedback, including pronunciation-related observations as described in the report.
Writing	Generate an essay topic, collect the response (the report gives 200–250 words as an example), and use an LLM evaluation prompt to assess relevance, organization, clarity, and language usage.


Reading and listening combine deterministic word comparison with generated qualitative feedback.
4. Research and Information Retrieval Agent
The research assistant interprets a query and selects an appropriate tool. The project documentation names:
- Wikipedia — background information and summaries.
- DuckDuckGo — general web search and current information discovery.
- BasicMath — mathematical expression evaluation.
- arXiv — scientific and technical research papers.
- PubMed — medical and life-sciences research.
The described workflow analyses the query, selects and invokes a tool, gathers results, and synthesizes a response with reference links and short summaries. The report describes an iterative Thought/Action process of up to three iterations.
5. Resume Analyser and Career Recommendations
The resume analyser compares a candidate's profile with job requirements and provides career-development insights.

Workflow described in the report
1. Accept a resume (PDF, DOCX, and text formats are mentioned).
2. Parse contact details, experience, skills, education, certifications, and keywords.
3. Convert extracted information into structured representations and embeddings.
4. Retrieve job descriptions and role requirements.
5. Compare resumes and job descriptions using semantic matching across skills, experience, education, and keywords.
6. Identify skill gaps and suggest courses, certifications, training, and potential career paths.
7. Shortlist and store matching resumes for further review.
8. Present matching results and personalized recommendations.
The module is described as supporting candidate-side career guidance as well as a recruitment-oriented resume-matching workflow.
High-Level Architecture
```mermaid
flowchart TD
    A[User / Web Interface] --> B[LearnSnap Modules]
    B --> C[PDF Management]
    B --> D[Notes Assessment]
    B --> E[Reading, Writing and Listening]
    B --> F[Research Agent]
    B --> G[Resume Analyser]
    C --> H[PDF Text Extraction]
    H --> I[Chunking]
    I --> J[Hugging Face Embeddings]
    J --> K[FAISS Vector Index]
    K --> L[Relevant Context Retrieval]
    L --> M[Llama 3.1 via Ollama / RetrievalQA]
    M --> N[Document-grounded Response]
    D --> O[NLP: spaCy and NLTK]
    D --> P[LLM Question Generation]
    E --> Q[Generated Tasks and Audio]
    Q --> R[User Response]
    R --> S[Scoring and LLM Feedback]
    F --> T[Wikipedia / DuckDuckGo / BasicMath / arXiv / PubMed]
    T --> U[Research Answer with References]
    G --> V[Resume Parsing and Embeddings]
    V --> W[Job Requirement Matching]
    W --> X[Skill-gap and Career Recommendations]
```
Technology Stack
The following technologies are identified in the project paper and blackbook. They describe the documented LearnSnap design/implementation, not a claim that every component is wired into the source-code snapshot currently present in this ZIP.
Area	Technologies / components
Web application	Python, Flask, Bootstrap
LLM orchestration	LangChain, RetrievalQA, OllamaLLM
Language model	Llama 3.1 through Ollama
Document loading	PyPDFLoader, pdfplumber, PyPDF2
Text splitting	CharacterTextSplitter
Embeddings	HuggingFaceEmbeddings
Vector search	FAISS
NLP	spaCy, NLTK
Text-to-speech	gTTS
Research tools	Wikipedia, DuckDuckGo, BasicMath, arXiv, PubMed


RAG Pipeline
1. Ingestion: The learner uploads a PDF.
2. Extraction: Text is extracted from the document.
3. Chunking: Text is divided into smaller overlapping segments to preserve local context.
4. Embedding: Each chunk is converted into a semantic vector using a Hugging Face embedding model.
5. Indexing: Vectors are stored in a FAISS index.
6. Retrieval: The user's query is embedded and used to find semantically relevant chunks.
7. Generation: Retrieved context and the query are passed to Llama 3.1 through Ollama and a RetrievalQA chain.
8. Response: The interface presents a natural-language answer grounded in retrieved document content.
Repository Contents
The supplied ZIP contains the following top-level files and folders:
.
├── app.py
├── backup
├── requirements.txt
├── Step1_Run_Then_delete.bat
├── Step2_Start.bat
├── models/
│   ├── deploy.prototxt.txt
│   ├── opencv_face_detector.pbtxt
│   └── opencv_face_detector_uint8.pb
├── static/
│   └── css/
│       └── pixcel.css
├── templates/
│   ├── dsf
│   └── index.html
├── LearnSnap BE Project Blackbook.pdf
├── LearnSnap Gen AI Enhanced Personalized Education Assistant.pdf
└── BEMajor Project Review -2_Presentation.ppt






