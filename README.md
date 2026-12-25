# 🍃 GreenyAI

An AI chat app that answers questions about your PDFs, describes images and searches the web with sources. I built and deployed it on my own with Python and Streamlit.

[![Live app](https://img.shields.io/badge/Live_app-greenyai.streamlit.app-006241?style=for-the-badge&logo=streamlit&logoColor=white)](https://greenyai.streamlit.app/)

![GreenyAI answering a question about a PDF](assets/screenshot-pdf.png)

## What it does

- Chat with a model you pick in the sidebar: GPT-OSS 20B, GPT-OSS 120B or Qwen 3.8 27B, all through Groq. Replies stream as they are written.
- Ask questions about a PDF. The app finds the five parts of the document closest to your question and sends only those to the model.
- Ask questions about an image. Gemini reads it and answers.
- Search the web with Tavily. Turn it on with the globe button, or let the app start a search when you ask for something like "latest news" or "weather today". The links are listed under the reply.
- Come back to old chats. Messages are saved in Supabase and tied to a cookie in your browser.
- Download a chat as a text file.

The home screen:

![GreenyAI home screen](assets/screenshot.png)

## How it works

```mermaid
flowchart LR
    U[Your message] --> C{What is selected?}
    C -->|Nothing| G[Groq: GPT-OSS or Qwen]
    C -->|PDF| R[Find the 5 closest chunks] --> G
    C -->|Image| V[Gemini]
    W[Tavily web results] -.->|if search is on| G
    W -.->|if search is on| V
    G --> A[Reply on screen]
    V --> A
    A --> S[(Supabase)]
```

A PDF goes through these steps:

1. PyMuPDF reads the text.
2. The text is cut into chunks of 180 words, with 30 words of overlap.
3. `all-MiniLM-L6-v2` turns each chunk into an embedding.
4. Your question is embedded the same way and compared with every chunk by cosine similarity.
5. The top five chunks go to the model with your question. For a summary, ten more chunks spread evenly over the document go with them.

## Problems I ran into

| Problem | What I did |
|---|---|
| The embedding model ignores everything after 256 word pieces, so most of a long chunk was never searched. | Cut chunks to 180 words. |
| Groq's free tier allows 8,000 tokens a minute per model, and long chats went over it. | Send only recent messages: at most 20, and about 12,000 characters. |
| Matching parts of words started web searches by accident: "know" contains "now". | Match whole words and phrases with a regular expression. |
| Chat history was lost on refresh, because every visit got a new user ID. | Keep the ID in a browser cookie. |
| Supabase returns at most 1,000 rows per request, so long histories were cut. | Load the rows page by page. |
| A failed request left a question with no answer in the database. | Save the question and the answer only after the reply succeeds, and show a Retry button. |

## Tech stack

| Part | Tool |
|---|---|
| Interface | Streamlit with custom CSS |
| Chat models | Groq |
| Image model | Google Gemini |
| Web search | Tavily |
| Embeddings | Sentence Transformers (`all-MiniLM-L6-v2`), NumPy |
| PDF text | PyMuPDF |
| Chat storage | Supabase (PostgreSQL) |

## Run it on your computer

You need Python 3.10 or newer, Streamlit 1.56 or newer, a [Groq](https://console.groq.com/) API key and a [Supabase](https://supabase.com/) project. [Gemini](https://aistudio.google.com/) and [Tavily](https://tavily.com/) keys are optional.

**1. Get the code**

```bash
git clone https://github.com/Tejakumar02/GreenyAI.git
cd GreenyAI
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**2. Create the table.** Run this in the Supabase SQL editor:

```sql
create table messages (
  id bigint generated always as identity primary key,
  user_id text not null,
  chat_id text,
  role text not null,
  content text
);

alter table messages enable row level security;
```

Row level security is on with no policies, so the public key cannot read any chats. The app needs the secret (service role) key, which stays on the server.

**3. Add your keys** in `.streamlit/secrets.toml`. Never commit this file with real keys in it.

```toml
GROQ_API_KEY = "..."
SUPABASE_URL = "https://your-project.supabase.co"
SUPABASE_KEY = "..."        # secret (service role) key

# Optional
GEMINI_API_KEY = "..."      # image questions
GEMINI_MODEL = "..."        # use a different Gemini model
TAVILY_API_KEY = "..."      # web search
ADMIN_PASSWORD = "..."      # unlocks the settings panel
```

**4. Start it**

```bash
streamlit run app.py
```

## Settings panel

With the admin password you can change the system prompt, temperature, top-p and maximum reply length. The changes apply to your own session only.

## Known limits

- There is no login. Chats belong to one browser, and clearing cookies starts a new history.
- PDFs and images are kept only while the page is open. After a refresh the chat is still there, but you need to attach the file again.
- A summary of a long PDF uses up to 15 chunks spread from start to end. It can still miss details, and the app shows how many parts it used.
- Scanned PDFs have no text to read. Attach a page as an image instead.
- The live app runs on free API plans, so it can hit a rate limit.

## Privacy

Messages and the matching parts of your PDFs are sent to Groq, images to Gemini and search questions to Tavily. Chat text is stored in Supabase until you delete the chat. Please don't upload private documents to the live app.

## Next steps

- Read every part of a long PDF for a summary, section by section
- Show page numbers with answers from a PDF
- Add unit tests for chunking, history trimming and search detection
- Add login

## License

[MIT](LICENSE)
