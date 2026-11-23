# Metainstagramscrapper

A Python-based batch processing tool designed to extract public metadata (likes, comments, views, duration, caption, posted date) from Instagram Reels with support for multi-account rotation and rate-limit backoff handling.

## Overview

- **Metadata Extraction**: Gathers engagement metrics, media URLs, and timestamps for public Reels.
- **Account & Session Management**: Handles rotating session pools and exponential backoff on HTTP 429 rate limits.
- **Structured Output**: Formats extracted metadata into clean, structured JSON/CSV for downstream data processing.

## Security & Hygiene

- Sensitive credentials, API keys, session dumps, and environment configurations must remain in `.env` or local ignore paths.
- The repository enforces strict `.gitignore` rules preventing inadvertent tracking of session states, browser drivers, logs, and virtual environments.
