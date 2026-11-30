# Claude Change Log

## 2026-07-23 14:00
Files Modified: backend/app/services/followup.py
Comment: Removed line-parsing fallback in _parse_suggestions so any unparseable/malformed LLM response yields no suggestions, guaranteeing escalation (via existing followup_result_router) instead of a fabricated non-empty suggestion.

## 2026-07-23 15:30
Files Modified: frontend/src/App.jsx, frontend/src/App.css, backend/app/api/routes/chat.py
Comment: Added end-of-chat feedback flow — client-side detection of conversation-ending phrases or 1.5min inactivity prompts the user for satisfaction; "not satisfied" offers Continue Chat or Create Support Ticket (new POST /chat/feedback/ticket endpoint), independent of the existing LangGraph escalation path.

## 2026-07-23 16:45
Files Modified: frontend/src/App.jsx, frontend/src/App.css
Comment: Fixed the end-of-chat star rating (was calling an undefined handleRating, crashing on click), added an optional comment textarea alongside it, and cleaned up leftover dead code/inline styles in the message and suggestion-card markup.

## 2026-07-27 00:00
Files Modified: frontend/src/App.css
Comment: Darkened the feedback star rating buttons (grayscale+brightness filter instead of low opacity) and added a circular border so they're clearly visible against the white feedback card background.

## 2026-11-25 00:00
Files Modified: backend/app/services/support.py, backend/app/services/language.py, backend/app/services/graph/pipeline_graph.py, backend/app/services/graph/state.py, backend/app/services/pipeline.py, backend/app/api/routes/chat.py, frontend/src/App.jsx, CLAUDE.md
Comment: Replaced automatic ticket escalation with a warm out-of-scope reply (no ticket) that triggers the feedback prompt; tickets are now only created if the user opts in.

## 2026-11-25 00:00
Files Modified: frontend/src/App.jsx
Comment: Added a "Continue chat" option to the first feedback prompt alongside "Yes, all good" and "Not quite".

## 2026-11-26 10:26
Files Modified: backend/app/services/llm.py, backend/app/services/pipeline.py, backend/app/api/routes/chat.py, backend/app/core/config.py
Comment: Added per-call and per-request LLM token usage tracking with cost estimate (logged to terminal and returned as token_usage in /chat response).

## 2026-11-26 15:46
Files Modified: backend/scripts/ingest.py, CLAUDE.md
Comment: FAQ ingest now reads module-format files ({"faqs": [...]}) and stringifies ids; re-ingested 606 FAQs (was 39), fixing out-of-scope replies for module questions like "what is pitching".

## 2026-11-30 15:47
Files Modified: backend/app/services/pipeline.py, backend/app/services/support.py, backend/app/services/language.py, backend/app/services/graph/state.py, frontend/src/App.jsx, CLAUDE.md
Comment: Out-of-scope questions now auto-create a support ticket and reply with a "ticket created" message (en/ar/fr/pt) instead of the out-of-scope message + feedback prompt; falls back to the old flow if ticket creation fails.

## 2026-11-30 15:47
Files Modified: backend/faq/customer_service/Applicant_FAQ.json
Comment: Split 13 compound questions (e.g. ap-004 "What does WAT mean? ...") into separate entries (new ids ap-XXXb) so short queries match; re-ingested FAQs with --reset (1020 total).
