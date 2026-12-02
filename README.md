# ai-api-testing

Automated API regression for the public [Swagger Petstore v3](https://petstore3.swagger.io/)
(`https://petstore3.swagger.io/api/v3`, OpenAPI: `https://petstore3.swagger.io/api/v3/openapi.json`).

## What it does

A Postman collection (`collections/petstore-collection.json`) exercises the full CRUD
chain against the `/pet` resource:

1. **Create pet** — `POST /pet` with a unique `petId` generated in a pre-request script
   (no fixed data)
2. **Get pet** — `GET /pet/{petId}` verifies the record was persisted
3. **Update pet** — `PUT /pet` changes name/status
4. **Get pet after update** — verifies the update is persisted
5. **Delete pet** — `DELETE /pet/{petId}` (cleanup)
6. **Verify deletion** — `GET /pet/{petId}` expects `404`

Each request asserts the status code documented in the OpenAPI spec, the shape of the
response body, and data consistency across steps.

## Run locally

```bash
npx newman run collections/petstore-collection.json
```

## Run in CI

The GitHub Actions workflow `.github/workflows/newman.yml` runs the collection with
Newman on every push to `main` that touches the collection or the workflow, on a weekly
schedule (gated by Jira tickets labeled `api-testing` in status **Ready for QA**), and
manually via `workflow_dispatch` (with an optional `jira_gate` flag).

Newman writes a JSON result to `results/` and an `htmlextra` HTML report
(`reports/index.html`) that is uploaded as a workflow artifact and published to
GitHub Pages at a permanent URL:

**https://bidiukdenis.github.io/ai-api-testing/**

The Pages deployment runs on pushes to `main` and manual runs on the `main` branch —
even when assertions fail, so the latest report is always available.

## Secrets (for the Jira-gated scheduled run)

| Secret           | Value                                                        |
|------------------|--------------------------------------------------------------|
| `JIRA_EMAIL`     | The email used to sign in to Atlassian                       |
| `JIRA_API_TOKEN` | API token created at https://id.atlassian.com (Create API token) |
