# FT News Daily Email

Personal automation project built with **n8n, Supabase/PostgreSQL, Gmail and Gemini**.

The workflow transforms episodes of the **FT News Briefing** podcast into structured learning emails containing summaries, key themes, vocabulary, useful expressions and comprehension questions. It also detects my email replies, evaluates my answers and sends automated feedback in the same Gmail thread.

> This is a personal project and is not affiliated with the Financial Times.

## Project objective

The project automates a daily English and current-affairs learning routine.

It combines:

* podcast and audio retrieval;
* transcription and analysis;
* structured learning content generation;
* PostgreSQL data storage;
* Gmail automation;
* comprehension questions;
* automated correction of email replies.

## Workflow overview

The project contains two branches inside the same n8n workflow.

### 1. Generate and send the learning brief

```text
Schedule or Manual Trigger
→ Retrieve the latest FT News Briefing episode
→ Retrieve the audio
→ Transcribe and analyse the episode with Gemini
→ Structure the generated content
→ Store the episode and analysis in Supabase
→ Build and send the learning email
→ Retrieve the Gmail thread ID
→ Store the thread ID in PostgreSQL
```

The email contains:

* an episode summary;
* major themes;
* people and organisations to know;
* economic and political explanations;
* difficult vocabulary;
* reusable English expressions;
* three comprehension questions.

### 2. Analyse the email reply

```text
Gmail Trigger
→ Retrieve the new message
→ Extract only the new reply
→ Store the reply in PostgreSQL
→ Retrieve the matching transcript
→ Retrieve the matching quiz questions
→ Merge the data
→ Evaluate the answers with Gemini
→ Send the correction in the same Gmail thread
```

The correction distinguishes between:

* factual errors;
* incomplete answers;
* language errors;
* improved answers.

## Gmail thread matching

The central link between the two branches is the Gmail `threadId`.

When the learning email is sent, Gmail creates a thread ID. This value is stored with the episode transcript and quiz questions.

```text
Gmail sends the brief
→ threadId is stored in Supabase
→ I reply in the same Gmail thread
→ Gmail Trigger returns the same threadId
→ PostgreSQL retrieves the matching transcript and questions
```

This is more reliable than matching records only by title, date or email subject.

The final Gmail node uses the specific message ID of my reply. Gmail then automatically sends the correction in the correct conversation thread.

## Database structure

The project uses Supabase as a hosted PostgreSQL database.

### `episodes_ft`

Stores the episode information and transcript.

Main fields:

```text
id
created_at
episode_link
title
publication_date
audio_url
transcript
thread_id
```

`episode_link` identifies the episode during database updates.

`thread_id` is added after the learning email has been sent.

### `gemini_vocababulary`

The table name is intentionally preserved with its original spelling.

It stores the learning content generated from the episode.

Main fields:

```text
id
created_at
episode_title
summary
themes
people_to_know
economic_political_logic
difficult_vocabulary
expressions_to_remember
quiz_questions
thread_id
```

The three comprehension questions are stored in one text field.

### `episode_replies`

Stores my Gmail replies.

Main fields:

```text
id
id_reply
thread_id
reply_text
```

* `id_reply` uniquely identifies the Gmail message.
* `thread_id` links the reply to the correct episode.
* `reply_text` contains only the new answer, without the previous quoted email.

The workflow expects one reply containing the answers to all three questions.

## Email reply extraction

Gmail replies can include the full previous conversation.

The workflow uses an HTML extraction node to:

* extract only the latest response;
* exclude the quoted Gmail content;
* produce clean text for storage and analysis.

The `.gmail_quote` HTML section is ignored during extraction.

## Technologies

* **n8n**: workflow orchestration
* **Supabase**: hosted database service
* **PostgreSQL**: storage, filtering and data matching
* **Gmail**: email delivery, triggers and threaded replies
* **Gemini**: transcription, analysis, quiz creation and correction
* **HTML and CSS selectors**: extraction of email replies
* **JSON**: data exchange between workflow nodes
* **OAuth**: Gmail authentication

## Reliability

The complete workflow is functional for personal use.

Because it uses a limited Gemini API quota, some executions may occasionally return:

* `429 quota exceeded`;
* `503 service unavailable`.

Retries have been enabled to reduce failures caused by temporary API availability issues.

## Security and privacy

The repository does not contain:

* API keys;
* passwords;
* Gmail or OAuth credentials;
* Supabase credentials;
* private database connection URLs;
* n8n secrets;
* personal email data;
* complete FT transcripts;
* podcast audio files.

## What I learned

This project gave me practical introductory experience with:

* designing multi-step automated workflows;
* working with APIs and JSON;
* using n8n nodes and expressions;
* creating and querying PostgreSQL tables;
* applying unique constraints and deduplication logic;
* connecting Gmail through OAuth;
* extracting content from HTML;
* integrating a generative AI model;
* passing identifiers between different systems;
* debugging API, database and workflow errors.
