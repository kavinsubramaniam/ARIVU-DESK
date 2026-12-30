# 6. Use Streamlit for the interface

**Status:** Accepted, 30 December 2026

**Decision:** build a small Streamlit page that only talks to our API.

**Why:** it is all Python and quick to build, which leaves time for the backend and AI work this project is meant to show.

**Rejected:**
- *Web pages from FastAPI with HTMX:* lighter, but more HTML and streaming code to write.
- *React or Next.js:* more polished, but could take several of the 11 days.

**Downside:** it looks like a demo tool and offers less control over design.

**In an interview:** "The interface has no special access. I could replace it without weakening security."
