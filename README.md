# <img src="frontend-next/app/icon.svg" alt="" width="36" height="36" align="top"> DevLens

DevLens reads a public GitHub repository and answers questions about its code, citing the files and
lines each answer came from. It also shows what a commit changed, which files import the changed
code, and which security-sensitive lines it touched.

<p align="center">
  <img src="assets/chat.png" width="55%" alt="Chat tab: an answer about pallets/itsdangerous with links to the cited lines">
  <img src="assets/repo-overview.png" width="43%" alt="Overview tab: architecture summary, languages, contributors, and code health">
</p>

**Demo:** it runs on one AWS instance that is started on request.
[Ask for a demo window and access key](https://aimunna.me/devlens-fullstack/), then follow the
[user guide](USERGUIDE.md).

## What it does

- **Chat.** Ask how something works. Citations open the exact lines on GitHub.
- **Overview.** Architecture summary, languages, contributors, long functions, an import explorer,
  and hotspots: files that change often and that many others import. Share it with a read-only link.
- **Changes.** A commit's diff with lines touching auth, secrets, crypto, or config ranked by
  severity, plus the files that import the change.
- **Pull request comments.** The same change analysis as a GitHub Action. It also lists removed
  security checks, tests to run, and suggested reviewers. It runs in your CI, with no server or AI
  key:

```yaml
# .github/workflows/pr-risk.yml
on: pull_request
permissions:
  contents: read
  pull-requests: write
jobs:
  report:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # the full history, to find where the branch started
      - uses: atikulmunna/devlens-fullstack/pr-risk@main
```

## How it works

```mermaid
flowchart LR
  user["Browser"] --> frontend["Next.js frontend"]
  frontend -->|"REST and SSE"| backend["FastAPI backend"]
  backend --> stores[("PostgreSQL, Redis, Qdrant")]
  backend -->|"chat answers"| openrouter["OpenRouter"]
  worker["Python worker"] -->|"jobs, code chunks"| stores
  worker -->|"clone"| repo["Public repository"]
  worker -->|"embeddings, summary"| openrouter
```

The worker clones the repository, splits the code by function and class with tree-sitter, and
embeds it. Chat combines vector search with PostgreSQL full-text search and sends the best matches
to the model. On a 25-question test set, the right file is in the top 5 results 88% of the time
([retrieval results](docs/evaluation/Retrieval_Eval.md),
[model comparison](docs/evaluation/Model_Selection.md)).

## Run it locally

You need Docker with Compose, an [OpenRouter](https://openrouter.ai) API key, and a GitHub OAuth
app with the callback URL `http://localhost:8000/api/v1/auth/callback`.

```bash
git clone https://github.com/atikulmunna/devlens-fullstack.git
cd devlens-fullstack
cp backend/.env.example backend/.env
cp workers/.env.example workers/.env
cp frontend-next/.env.example frontend-next/.env
```

Set `OPENROUTER_API_KEY` in both `backend/.env` and `workers/.env`. In `backend/.env`, also set
`GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, and `JWT_SECRET` (any long random string). Then:

```bash
bash scripts/dev-up.sh       # on Windows: ./scripts/dev-up.ps1
bash scripts/db-migrate.sh   # on Windows: ./scripts/db-migrate.ps1
```

Open <http://localhost:3000> and try a small repository such as `pallets/itsdangerous`. The other
settings are in the `.env.example` files.

## Development

Code is baked into the images, so rebuild before testing:

```bash
docker compose up -d --build backend worker
bash scripts/test-backend.sh
bash scripts/test-worker.sh
npm --prefix frontend-next test
python -m pytest pr-risk/tests
```

CI also runs `ruff check .`, `ruff format --check .`, and the frontend's `lint` and `typecheck`
scripts. After changing an endpoint, regenerate the frontend's API types and commit both files:

```bash
docker compose exec -T -e PYTHONPATH=/app backend python - < scripts/export_openapi.py > frontend-next/lib/openapi.json
npm --prefix frontend-next run gen:api
```

## More

- [Deployment runbook](deploy/aws.md): one EC2 instance behind Caddy
- [API contract](docs/api/API_Contract_v1.1.md); interactive docs at `localhost:8000/docs`
- [MIT license](LICENSE)
