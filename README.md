# Internship Matching MVP

A career intelligence platform that converts student academic history and job postings into structured skill graphs, internship match scores, resume recommendations, and application workflows.

## Current Status

Phase 1 is operational:

- Supabase PostgreSQL backend created
- Transcript-derived academic history imported
- 102 completed courses loaded
- 301 normalized skills loaded
- 1,121 course-to-skill mappings loaded
- 283 student skills generated
- Initial internship scoring engine deployed

Phase 2 is in progress:

- Real internship ingestion
- AI job analysis engine
- Provider-agnostic AI router
- Application dashboard
- Resume tailoring engine

## Repository Structure

```text
apps/
  web/                         # Future Next.js frontend
services/
  ai-router/                   # Provider routing documentation and service logic
  job-analysis/                # Job extraction and normalization logic
  matching-engine/             # Match scoring logic
supabase/
  functions/                   # Supabase Edge Functions
  migrations/                  # Database migrations
  seed/                        # Seed/import data
  sql/                         # Operational SQL scripts
docs/                          # Architecture, API, roadmap, and product notes
tests/                         # Test cases and fixtures
```

## Core Concept

```text
Transcript -> Courses -> Skills -> Student Profile
                                     |
Job Posting -> AI Extraction -> Job Requirements
                                     |
                                     v
                            Match Score + Resume Guidance
```

## Main Supabase Project

Project name: `Internship Matching MVP`

Current deployed Edge Function:

- `analyze-job-posting`

## Security Note

Never commit API keys, Supabase service-role keys, database passwords, or private user data.
Use `.env.local` locally and Supabase Secrets in production.
