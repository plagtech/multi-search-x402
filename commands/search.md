# Search

Search across multiple knowledge domains for a question or topic.

## Steps

1. Read the question and pick the right domain(s):
   - Medical/health → PubMed
   - Chemical compounds → PubChem
   - Academic/peer-reviewed → OpenAlex
   - Cutting-edge ML/CS/physics → arXiv
   - DOI or journal lookup → Crossref
   - US population/demographics → Census
   - Government/policy data → Data.gov
   - Current events or unclear → Web search
2. If the question spans domains (e.g. health effects of a compound), search
   both relevant sources.
3. Return the top results with titles, authors/sources, and IDs (DOI, arXiv ID,
   PMID, URL) so the user can follow up.
4. If web results need deeper reading, extract the content from the best URLs.

## Notes

- Reads cost $0.001–$0.003 per call. Search freely, don't ration.
- No API keys needed.
- For structured, cited output (literature reviews, synthesis), hand off to
  deep-research after the search pass.
