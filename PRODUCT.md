# Product

## Platform

web

## Users

- **QA and test engineers** set up projects, test definitions, environments and schedules, and dig into failed runs: the live log, JUnit results, test history, flaky tests and artifacts (screenshots, videos, traces, reports).
- **Developers on call** arrive from a failure notification or a CI pipeline, open one run, and need to decide quickly whether the tests failed (`failed`) or the infrastructure did (`error`, `timeout`), then move on.
- **Leads** glance at the dashboard and statistics to see whether suites are green, flaky or stuck, and what is running, queued or coming up next.

Roles are `admin` and `member`. Admins also manage registries, members, notification channels, organization settings and statistics. They are not a primary design audience.

The website and docs (testfleet.io) are for people deciding whether to adopt TestFleet and for teams installing, operating and writing suite images for it.

## Product Purpose

TestFleet is a self-hosted platform that schedules, executes and monitors containerized end-to-end test suites. Give it a Docker image and tell it where and when to run it; TestFleet does the rest: it pulls the image, runs the container in isolation, streams live output with secrets masked, collects the exit code, JUnit XML and artifacts, enforces timeouts, cancellation and concurrency limits, keeps the run history and sends notifications when a suite starts failing or recovers.

Success means a team knows at any moment whether its applications work end to end, and anyone can go from "something is red" to the cause in a few clicks.

## Positioning

> Tests belong to the application. Test execution belongs to TestFleet.

Each application keeps its E2E suite in its own repository and ships it as an image. TestFleet is framework-agnostic (Playwright, Cypress, Selenium, pytest, Jest, custom scripts) and asks only for a small container contract. Scheduling, execution, history and results live centrally in one self-hosted place instead of being scattered across CI pipelines. TestFleet deliberately never becomes an E2E testing framework.

## Operating Context

- Self-hosted with Docker Compose (TestFleet, PostgreSQL, docker-socket-proxy); one organization per installation, whose slug starts every URL.
- Runs are created manually ("Run now"), by a schedule (cron and timezone) or through the API from CI. All go through the same pipeline.
- Run statuses: `queued`, `preparing`, `running`, `passed`, `failed`, `cancelled`, `timeout`, `error`. `failed` (the tests failed) and `error` (TestFleet or the infrastructure could not run them) must stay visibly distinct.
- Pages update live (runs, logs, Docker health, deliveries). A banner shows while Docker is unreachable.
- Notifications reach people outside the app (email and other channels) and link back to run pages.

## Capabilities and Constraints

- Built with Phoenix LiveView and Tailwind CSS v4 (custom components, no daisyUI). Pages start with `<Layouts.app>`; forms are separate pages, not modals; deletes ask for confirmation; lists use streams.
- The website and docs are Astro with Starlight in `docs/`.
- Secrets (environment variable values, registry passwords, notification URLs and signing secrets) are never shown back in the browser and are masked in logs.
- Terminology follows the spec: organization, project, test definition, environment, schedule, run, registry, notification channel, API token.
- Source of truth for behaviour and naming: `.specs/tech-architecture-execution-spec.md` (section 41 describes every page).
- Roadmap directions: a CLI on the API, remote runners and other backends (ECS, Kubernetes), object storage for artifacts, finer permissions.

## Brand Commitments

- Name: TestFleet, at testfleet.io. Logo: `priv/static/images/logo.svg` (also `docs/src/assets/logo.svg`); favicon: `priv/static/images/favicon.svg`.
- Free software under the AGPL-3.0.
- Voice: plain, precise and factual, as in the README and docs.

## Evidence on Hand

- Product docs and guides in `docs/src/content/docs/`; the landing page components in `docs/src/components/landing/`.
- A complete example suite image: `e2e/testfleet.io` (Playwright against the website and docs).
- No customer testimonials, logos, case studies, benchmarks or usage numbers exist. Do not invent any.

## Product Principles

1. **Status at a glance, cause in a few clicks.** The question is always "is it green, and if not, why?"
2. **Never blur `failed` and `error`.** Whether the tests or the infrastructure failed decides who acts next.
3. **Live but truthful.** What the page shows is what PostgreSQL holds; live updates never show something that was not persisted.
4. **Framework-agnostic.** The UI never assumes a particular test framework.
5. **Secrets stay secret.** Nothing secret is shown back, logged or leaked through the interface.
