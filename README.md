# Actions

A reusable starter template for building a keep-alive workflow for Render-hosted services using GitHub Actions.

## Features

- Runs on a cron schedule every 15 minutes (`*/15 * * * *`)
- Can also be started by hand from the Actions tab, and runs on pushes and pull requests to `main`
- Sends a single `curl -I` (HEAD request) to each service URL
- Ends each request with `|| true`, so a slow or stopped service does not fail the workflow
- Keeps free-tier Render instances from spinning down and hitting a cold start on the next real request

## Tech Stack

- **Language:** YAML with shell steps
- **Framework:** GitHub Actions
- **Libraries:** None. The `ubuntu-latest` runner provides `curl`.

## Getting Started

1. Click **Use this template** to create a new repository.
2. There are no dependencies to install.
3. No secrets or environment variables are needed. Replace the example ping step in `.github/workflows/blank.yml`, which currently pings the MusIQ backend, with one step per service:

   ```yaml
   steps:
     - name: Ping my-service
       run: curl -I https://my-service.onrender.com || true
   ```

4. Commit to your default branch. Scheduled workflows only run from the default branch, so the pings start on the next schedule tick. You can also start the workflow from the Actions tab.

GitHub does not guarantee exact timing for scheduled runs, and it disables scheduled workflows in public repositories after 60 days without repository activity.

## License

MIT. See [LICENSE](LICENSE).
