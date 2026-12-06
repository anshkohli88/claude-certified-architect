# Sketch: an MCP-based job search of your own

How to build something like TimoScout: a job catalogue you can search from
inside Claude (or any MCP client), plus a normal website on top of the same data.
This is an architecture sketch, not a finished product.

## 1. Architecture

```
            ┌──────────────── daily pipeline (cron) ────────────────┐
 career     │ 1. collect      2. classify       3. enrich     4. expire│
 sites  ──► │ ATS APIs /  ──► LLM: "is this a ──► pay bands, ──► drop   │
 (Greenhouse│ JSON-LD scrape  real AI role?"    skills, tags   closed / │
  Lever,    │                 seniority, skills                >30 days │
  Ashby…)   └───────────────────────────┬───────────────────────────────┘
                                        ▼
                               Postgres (+ pgvector)
                      jobs · employers · skills · candidates
                          ▲                         ▲
              ┌───────────┴─────────┐     ┌─────────┴──────────┐
              │  MCP server (HTTP)  │     │  Website (static / │
              │  mcp.example.com/mcp│     │  SSR, SEO pages)   │
              └───────────▲─────────┘     └─────────▲──────────┘
                          │                         │
                 Claude / ChatGPT              Google / people
```

## 2. Collect jobs (the hard part, and the part that makes it valuable)

- **Use ATS public job APIs before scraping HTML.** Most tech companies use
  an applicant tracking system with a public JSON feed:
  - Greenhouse: `boards-api.greenhouse.io/v1/boards/<company>/jobs?content=true`
  - Lever: `api.lever.co/v0/postings/<company>?mode=json`
  - Ashby: `api.ashbyhq.com/posting-api/job-board/<company>`
  - Workable, SmartRecruiters and Recruitee have similar feeds.
- **Fallback:** many career pages embed schema.org `JobPosting` JSON-LD, which
  you can parse instead of the HTML.
- **Seed list:** start with 200–500 companies you care about, stored as
  `(company, ats, slug)`. Grow it over time.
- **Store the raw data:** keep each posting's raw text plus a content hash, so
  you only re-classify postings that changed.
- **Respect sites:** follow robots.txt and rate limits, link back to the
  employer's apply page, and offer a way for employers to request removal.

## 3. Classify and enrich with an LLM

Send each new or changed posting to a cheap, fast model and ask for
structured JSON:

```json
{
  "is_ai_role": true,
  "ai_work": ["building", "deploying"],
  "seniority": "senior",
  "min_years": 5,
  "skills": ["python", "rag", "mcp", "claude"],
  "remote": "hybrid",
  "salary": {"min": 180000, "max": 240000, "currency": "USD", "period": "year"}
}
```

- Use structured outputs or a JSON schema so the results are always parseable.
- Run it as a batch job, which is cheaper and fine for an overnight run.
- Normalise skills against your own fixed list.
- Calculate "typical pay for this role" from your own catalogue
  (percentiles by role family and region).
- Store an embedding of the title and summary for semantic search
  (pgvector).

## 4. The MCP server

Keep the tool set small and well described. The model chooses tools from
their names and descriptions.

| Tool | Auth | Purpose |
|---|---|---|
| `search_jobs(query, location?, remote?, skills?, min_salary?, limit?)` | none | Hybrid keyword + vector search, returns compact rows |
| `get_job(job_id)` | none | Full description, pay comparison, apply URL |
| `compare_jobs(job_ids[])` | none | Side-by-side requirements and pay |
| `get_my_profile()` / `update_my_profile(...)` | candidate OAuth | Skills, experience, visibility opt-in |
| `prepare_application(job_id)` | candidate OAuth | Returns the job's requirements alongside the profile, so the *assistant* drafts the tailored resume |
| `submit_application(job_id, resume, note)` | candidate OAuth | Only after the user confirms. Make this clear in the description |
| `post_job(...)`, `search_candidates(...)` | approved-employer OAuth | Employer side. Only returns profiles that opted in |

Minimal TypeScript shape (official `@modelcontextprotocol/sdk`, Streamable HTTP
transport):

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import express from "express";
import { z } from "zod";
import { searchJobs, getJob } from "./db.js";

function buildServer() {
  const server = new McpServer({ name: "my-job-search", version: "0.1.0" });

  server.registerTool(
    "search_jobs",
    {
      title: "Search AI jobs",
      description:
        "Search open AI jobs (posted in the last 30 days, checked daily). " +
        "Returns id, title, company, location, posted date, salary range and apply URL.",
      inputSchema: {
        query: z.string().describe("Role, skill or company, e.g. 'RAG engineer'"),
        location: z.string().optional().describe("Country or city, or 'remote'"),
        limit: z.number().int().min(1).max(25).default(10),
      },
    },
    async ({ query, location, limit }) => {
      const rows = await searchJobs({ query, location, limit });
      return {
        content: [{ type: "text", text: JSON.stringify(rows) }],
        structuredContent: { jobs: rows },
      };
    }
  );

  server.registerTool(
    "get_job",
    {
      title: "Get job details",
      description: "Full posting plus pay comparison for one job id from search_jobs.",
      inputSchema: { job_id: z.string() },
    },
    async ({ job_id }) => ({
      content: [{ type: "text", text: JSON.stringify(await getJob(job_id)) }],
    })
  );

  return server;
}

const app = express();
app.use(express.json());
app.post("/mcp", async (req, res) => {
  // stateless: a fresh server + transport per request
  const server = buildServer();
  const transport = new StreamableHTTPServerTransport({ sessionIdGenerator: undefined });
  res.on("close", () => { transport.close(); server.close(); });
  await server.connect(transport);
  await transport.handleRequest(req, res, req.body);
});
app.listen(3000);
```

Before you build on this, check it against the current SDK docs. The API
changes between versions.

Design tips:
- **Return compact rows from search**, and full text only from `get_job`. This
  keeps the assistant's context small.
- **Tell the assistant what to do next** in your descriptions, e.g.
  "use get_job for details; always show the apply_url".
- **Keep the assistant in the loop.** Your server returns data; the user's
  assistant does the writing (resume tailoring). That saves you LLM costs.
- **Use annotations** (`readOnlyHint` on search tools, `destructiveHint` /
  confirmation on submit).
- **Auth:** search is anonymous. Write tools sit behind OAuth 2.1 with
  dynamic client registration, which is what Claude and ChatGPT custom
  connectors expect.
- **Rate-limit** per IP or token, and log tool calls (without personal data)
  to see what people search for.

## 5. The website (same data)

- A search page and job detail pages. Generate SEO pages for each role,
  skill, location and company from the database every night (static
  generation, e.g. Next.js or Astro on Vercel).
- Show freshness ("Catalogue updated <date>, N jobs from M employers").
- Include a `/connect` page with the MCP URL and step-by-step setup for Claude
  ("Add custom connector") and ChatGPT.
- Add `JobPosting` JSON-LD on job pages, so they're eligible for Google for Jobs.

## 6. Suggested stack and build order

| Layer | Pick |
|---|---|
| DB | Postgres + pgvector (Supabase / Neon) |
| Pipeline | Node or Python worker on a daily cron (GitHub Actions, Vercel Cron, or a small VM) |
| LLM | A small fast Claude model for classification via the Batch API |
| MCP server | TypeScript MCP SDK, Streamable HTTP, deployed on Cloudflare Workers / Vercel / Fly |
| Web | Next.js or Astro, deployed on Vercel |
| Auth (later) | An OAuth provider that supports dynamic client registration |

Build order:
1. **Week 1:** seed list, ATS collectors, Postgres schema.
2. **Week 2:** LLM classification and enrichment, daily cron, expiring old jobs.
3. **Week 3:** read-only MCP server (`search_jobs`, `get_job`). Connect it to
   Claude and test it with real prompts.
4. **Week 4:** website with search and SEO pages, plus the `/connect` page.
5. **Later:** candidate profiles and OAuth, applications, employer posting
   and candidate search.

Even without accounts, the read-only version (steps 1–4) is already useful.
