# AI Interview Suite

AI-powered mock technical interviews. Upload a resume and a job description, answer five
generated questions, get a scored report, retake the interview, and chat with an AI coach
about your results.

## Live

| | URL |
| --- | --- |
| App | https://aiinterviewsuite.vercel.app |
| API | https://ai-interview-suite-api.onrender.com |
| API docs | https://ai-interview-suite-api.onrender.com/docs |

## Repositories

| Repo | What it is |
| --- | --- |
| [`front`](https://github.com/ai-interview-suite/front) | **InterviewPrep** — the web front end: the interview flow, the results report and the coach chat |
| [`api`](https://github.com/ai-interview-suite/api) | **AI Interview Service** — auth, interviews, attempts, scoring, and the LangGraph planner and coach |

## Tech stack

| Layer | What's used |
| --- | --- |
| Front end | Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS 4, Sonner |
| API | FastAPI, Python 3.12, Pydantic v2, SQLAlchemy 2 (async) with asyncpg, Alembic, Uvicorn |
| AI | LangGraph 1.x and LangChain (`langchain-openai`), with OpenRouter as the model gateway |
| Data | PostgreSQL (Neon), Redis (Upstash) |
| Auth | httpOnly JWT cookies, bcrypt, Google OAuth via Authlib |
| Also | pypdf for resume parsing, pytest and pytest-asyncio for the test suite |

## How it works

1. **Start** — the resume PDF and the job description go through the question planner graph,
   which returns five questions.
2. **Answer** — answers are submitted one at a time.
3. **Submit** — each answer is scored and the results are combined into an overall score and
   a recommendation.
4. **Retake** — a new attempt with the same or new questions; earlier attempts are kept.
5. **Coach** — a chat agent that reads the signed-in user's interviews and reports and talks
   through them.

Each answer is rated 0–10 on four axes:

| Axis | Weight |
| --- | --- |
| Technical accuracy | 40% |
| Relevance | 25% |
| Completeness | 20% |
| Communication | 15% |

## AI workflow and agent

Both live in the `api` repo under `app/agents/`, built with LangGraph on top of LangChain and
calling models through OpenRouter.

**Question planner** — a fixed workflow, one structured-output LLM call per node, with the
two analysis steps running in parallel:

```
          ┌─> analyze_resume ─┐
START ────┤                   ├─> plan_interview ─> write_questions ─> END
          └─> analyze_job ────┘
```

`analyze_resume` summarises the candidate and their skills, `analyze_job` splits the posting
into must-have and nice-to-have skills, `plan_interview` matches the two and picks five
topics with a difficulty each, and `write_questions` writes one question per topic.

**Coach** — a tool-calling agent: the LLM decides which tools to call, reads the results and
loops until it can answer.

```
START ─> agent ──(tool calls)──> tools ──> back to agent
           │
           └──(final answer)──> END
```

| Tool | Returns |
| --- | --- |
| `list_my_interviews` | The user's interviews with latest and best score |
| `get_interview_report` | One attempt's full report with per-question feedback |
| `compare_attempts` | Each attempt's score and recommendation, and the change |

Tools take the user id from the session, never from the LLM, so the coach can only read the
signed-in user's data. A LangGraph checkpointer keeps each conversation by `thread_id`, and
the LLM sees the last 20 messages. `AI_MODEL` therefore has to be a model that supports tool
calling.

## Architecture

```
front (Vercel)  ──/api/* proxy──>  api (Render)  ──>  PostgreSQL (Neon)
                                        ├──>  Redis (Upstash)   sessions
                                        └──>  OpenRouter        LangChain + LangGraph
```

Auth uses httpOnly cookies — a short-lived JWT access token and a rotating refresh token —
with Google sign-in alongside email and password. The front end proxies `/api/*` to the API
so those cookies stay first-party and never reach JavaScript.

## Running it locally

Start with the API — the front end needs it running.

```bash
# 1. API — requires Python 3.12, PostgreSQL and Redis
git clone https://github.com/ai-interview-suite/api
cd api
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env     # DATABASE_URL, REDIS_URL, OPENROUTER_API_KEY, JWT_SECRET_KEY, ...
alembic upgrade head
uvicorn app.main:app --reload

# 2. Front end
git clone https://github.com/ai-interview-suite/front
cd front
npm install
echo "NEXT_PUBLIC_API_BASE_URL=http://localhost:8000" > .env.local
npm run dev
```

Open http://localhost:3000 — use `localhost`, not `127.0.0.1`, or the `Secure` session
cookies are dropped. The api repo ships `check_openrouter.py`, `check_redis.py` and
`check_neon.py` as quick connectivity checks.

## Deployment

| Part | Host |
| --- | --- |
| Front end | Vercel |
| API | Render |
| Database | Neon serverless PostgreSQL |
| Sessions | Upstash Redis |

Each repo's README has the full detail: every environment variable, the endpoint list and the
project layout.
