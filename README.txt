Mood Climate v3 — Weather Statement Engine
1. Back up your existing local mood records with Settings -> Export.
2. Stop your local server with Ctrl+C.
3. Extract this ZIP to a new folder (or replace index.html in your current web folder).
4. From the folder run: python -m http.server 8000
5. Open http://localhost:8000/ and test Weather Insights.
The browser localStorage depends on the exact origin (localhost vs file://). The code does not convert or erase old entries.
Changes:
- Weather Statements use Observation / Interpretation / Reflection Question / Optional Tip.
- Clear data-sufficiency and no-clear-pattern behavior.
- Conditional weather-derived weekly tips only for supported Tense/Low observations.
- Better HTTP/JSON error messages and explicit USA timezone per selected city.
Limitations: No LLM API. Pattern thresholds are demonstrative, not clinical/statistical validation. Existing original online site is NOT changed.
