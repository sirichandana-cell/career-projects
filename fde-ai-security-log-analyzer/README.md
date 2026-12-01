# AI-Based Security Log Analyzer

A defensive operations tool that summarizes supplied application or system logs, groups notable events, and helps an analyst review unusual patterns.

## Tech Stack
Python, FastAPI, React.js, SQL, Docker, optional LLM integration

## Features
- Upload synthetic or authorized log files
- Parse and normalize log events
- Group events by time, source, and severity
- Flag unusual patterns using explainable rules
- Generate plain-language summaries
- Display searchable event history and reports

## Roadmap
1. Define a safe sample-log format and parser.
2. Build read-only ingestion and event storage.
3. Add transparent detection rules and unit tests.
4. Create a dashboard and summary reports.

## Safety and Scope
Use synthetic logs or logs you are authorized to analyze. This project is for defensive monitoring and learning; it does not perform intrusion or exploitation.