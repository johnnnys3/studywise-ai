# Contributing

## Setup
```bash
cd backend && pip install -r requirements.txt
cd ../frontend && npm install
```
See the README for environment variables and Docker Compose.

## Workflow
1. Branch from `main` using `feat/<topic>`, `fix/<topic>`, `chore/<topic>`, `docs/<topic>`, `test/<topic>` or `ci/<topic>`.
2. Keep commits small and use [Conventional Commits](https://www.conventionalcommits.org/)
   (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`).
3. Run the checks before pushing:
```bash
cd backend && pytest
cd frontend && npm run lint
```
4. Open a pull request into `main` using the template. CI must pass and review comments (including CodeRabbit's) should be addressed before merging.

## Tests
- Backend tests are in `backend/tests/` (pytest) with fixtures in `backend/tests/fixtures/`.
- Add or update a test for every bug fix and new endpoint.

## Security
Never commit `.env*` files, credentials or database dumps. Report vulnerabilities privately rather than in a public issue.
