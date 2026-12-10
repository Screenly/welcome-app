[![Version](https://img.shields.io/github/v/release/Screenly/welcome-app)](https://github.com/Screenly/welcome-app/releases/latest)

# Welcome App

![Welcome App Preview](/screenshots/1920x1080.webp)

## Getting Started

```bash
bun install
```

## Deployment

Create and deploy the Edge App:

```bash
screenly edge-app create --name welcome-app --in-place
bun run deploy
screenly edge-app instance create
```

### Releasing

Pushes to `main` start a stage deploy, which waits for approval. To release to production, tag a commit on `main` and push the tag (the workflow refuses tags not on `main`); the production deploy also waits for approval:

```bash
git checkout main && git pull
git tag v26.10.0
git push origin v26.10.0
```

Then publish a GitHub Release whose notes list the pull requests merged since the previous release. Add `--draft` to review the notes before publishing:

```bash
gh release create v26.10.0 --verify-tag --generate-notes --title v26.10.0
```

## Configuration

The app accepts the following settings via `screenly.yml`:

| Setting             | Description                                                                                                                                                   | Type                    | Default        |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | -------------- |
| `enable_analytics`  | Enable or disable Sentry and Google Analytics integrations                                                                                                    | optional                | `true`         |
| `mode`              | Layout for where the screen is placed: `lobby` (logo and date header) or `poster` (message only)                                                              | optional                | `lobby`        |
| `override_locale`   | Override the default locale with a supported language code (e.g., `en_US`, `fr_FR`, `de_DE`)                                                                  | optional                | `en`           |
| `override_timezone` | Override the default timezone with a supported timezone identifier (e.g., `Europe/London`, `America/New_York`). Defaults to the system timezone if left blank | optional                | -              |
| `sentry_dsn`        | Sentry DSN for error reporting. When empty, no errors are sent                                                                                                | optional, global secret | -              |
| `tag_manager_id`    | Google Tag Manager container ID to enable tracking and analytics                                                                                              | optional                | `GTM-P98SPZ9Z` |
| `welcome_heading`   | Heading text displayed as the welcome message title                                                                                                           | required                | `Welcome`      |
| `welcome_message`   | Body text displayed as the welcome message content                                                                                                            | required                | `to the team`  |

## Development

```bash
bun install      # Install dependencies
bun run dev      # Start development server
```

## Build

```bash
bun run build    # Build for production
```

## Lint & Format

```bash
bun run lint     # Lint and auto-fix
bun run format   # Format source files
```

## Testing

```bash
bun test         # Run unit tests
```

## Screenshots

Generate screenshots at all supported resolutions:

```bash
bun run screenshots
```

Screenshots are saved to the `screenshots/` directory.
