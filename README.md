# GitHub Activity Tracker

A data pipeline that tracks and analyzes GitHub activity patterns.

## Features

- Pulls GitHub activity via API (commits, PRs, issues, repo stats)
- Stores data in PostgreSQL
- Incremental loading (only fetches new data since last run)
- Handles API pagination and rate limiting

## Setup

### Prerequisites

- Python 3.11+
- Docker (for PostgreSQL)

### Installation

1. Install dependencies:
   ```bash
   uv sync
   ```

2. Start the database:
   ```bash
   docker compose up -d
   ```

3. Configure environment:
   ```bash
   cp .env.example .env
   # Edit .env with your GitHub token
   ```

## Usage

TODO: Add usage instructions once the pipeline is built.
