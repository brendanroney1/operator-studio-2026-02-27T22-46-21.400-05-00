🛠 Operator Studio — Build Output

1. Project name
- Interview Scorecard Generator (ISG)

2. Tech stack
- Backend: Node.js + Express (single-file server)
- LLM: OpenAI Chat API (GPT family) via fetch
- Frontend: Single-page HTML with vanilla JS (no build step) + CDN libs for PDF (html2pdf)
- Storage: browser localStorage for temporary session save (MVP)
- Run locally or deploy to any Node-supporting host (Vercel serverless, Render, Heroku, etc.)

3. File structure
- server.js                <- single-file app (serves frontend + /generate API)
- package.json             <- minimal (created during setup)
- README / Setup below

4. Full source code
- Paste the complete server.js below. This is a single-file app that serves the UI and provides an API endpoint to call OpenAI. It contains comments explaining key parts.

```js
/**
 * server.js
 *
 * Single-file MVP for "Interview Scorecard Generator (ISG)".
 *
 * - Serves a single-page UI at "/"
 * - Provides POST /generate that proxies a constrained prompt to OpenAI Chat API
 * - Returns strictly-validated JSON scorecard
 *
 * Setup:
 *  - npm init -y
 *  - npm install express
 *  - export OPENAI_API_KEY="sk-..."
 *  - node server.js
 *
 * Notes:
 *  - Uses global fetch (Node 18+). If using older Node, install node-fetch.
 *  - Adjust OPENAI_MODEL env var to switch models (default "gpt-4"). If you don't have GPT-4, set to "gpt-4o-mini" or "gpt-3.5-turbo".
 */

const express = require("express");
const bodyParser = require("body-parser");
const path = require("path");

const app = express();
const port = process.env.PORT || 3000;

// Basic middleware
app.use(bodyParser.json({ limit: "128kb" })); // keep responses compact

// Serve the single-page app HTML
app.get("/", (req, res) => {
  res.type("html").send(`
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <title>Interview Scorecard Generator (ISG) - MVP</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    body { font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, Arial; background: #f7f8fb; color:#0f1724; padding:20px; }
    .container { max-width:900px; margin:0 auto; background:white; padding:20px; border-radius:8px; box-shadow: 0 6px 18px rgba(15,23,36,0.08); }
    label { display:block; margin-top:12px; font-weight:600; }
    textarea, input[type="text"], select { width:100%; padding:10px; margin-top:6px; border-radius:6px; border:1px solid #e6e9ef; min-height:120px; box-sizing:border-box; }
    .row { display:flex; gap:12px; }
    .col { flex:1; }
    button { background:#0f62fe; color:white; padding:10px 14px; border-radius:6px; border:none; cursor:pointer; margin-top:12px; }
    button.secondary { background:#eef2ff; color:#0f1724; border:1px solid #e6e9ef; }
    #result { margin-top:18px; }
    .competency { border:1px solid #eef2ff; padding:12px; border-radius:6px; margin-top:8px; background:#fbfdff; }
    .meta { font-size:13px; color:#475569; }
    .controls { margin-top:12px; display:flex; gap:8px; flex-wrap:wrap; }
    .notice { font-size:13px; color:#475569; margin-top:8px; }
    .spinner { display:inline-block; width:16px; height:16px; border:2px solid rgba(0,0,0,0.1); border-top-color:#0f62fe; border-radius:50%; animation:spin 1s linear infinite; vertical-align:middle; margin-left:8px; }
    @keyframes spin { to { transform:rotate(360deg); } }
    pre { white-space:pre-wrap; background:#0b1220; color:#e6f1ff; padding:12px; border-radius:6px; overflow:auto; }
  </style>
</head>
<body>
  <div class="container">
    <h2>Interview Scorecard Generator (MVP)</h2>
    <div class="notice">
      Paste a job title and description, choose seniority & hiring focus, then click "Generate Scorecard".
      Review and edit the generated content before using. No account required. (Privacy: JD is sent to OpenAI; do not paste secrets.)
    </div>

    <label>Job title</label>
    <input id="title" type="text" placeholder="e.g., Senior Backend Engineer" />

    <label>Job description (paste or short summary)</label>
    <textarea id="jd" placeholder="Paste the job description or a short summary of responsibilities & required skills"></textarea>

    <div class="row">
      <div class="col">
        <label>Seniority</label>
        <select id="seniority">
          <option value="junior">Junior</option>
          <option value="mid" selected>Mid</option>
          <option value="senior">Senior</option>
        </select>
      </div>
      <div class="col">
        <label>Hiring focus</label>
        <select id="focus">
          <option value="technical">Technical</option>
          <option value="leadership">Leadership</option>
          <option value="cultural">Cultural fit</option>
          <option value="product">Product</option>
          <option value="sales">Sales</option>
        </select>
      </div>
    </div>

    <div class="controls">
      <button id="generateBtn">Generate Scorecard</button>
      <button id="clearBtn" class="secondary">Clear</button>
      <div id="status" style="margin-left:auto; align-self:center;"></div>
    </div>

    <div id="result"></div>

    <hr style="margin-top:20px; border:none; border-top:1px solid #eef2ff;" />

    <div class="notice">
      Example prompts: try "Senior Product Manager" or "Customer Success Representative". For sensitive JDs, remove private data.
    </div>
  </div>

  <!-- html2pdf for PDF download -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.9.3/html2pdf.bundle.min.js"></script>

  <script>
    // Helper to show status
    const statusEl = document.getElementById('status');
    const generateBtn = document.getElementById('generateBtn');
    const clearBtn = document.getElementById('clearBtn');
    const resultEl = document.getElementById('result');

    function setStatus(msg, busy=false) {
      statusEl.innerHTML = msg + (busy ? '<span class="spinner"></span>' : '');
    }

    // Load last session if present
    window.addEventListener('load', () => {
      try {
        const saved = localStorage.getItem('isg_last');
        if (saved) {
          const doc = JSON.parse(saved);
          renderScorecard(doc);
        }
      } catch (e) { /* ignore */ }
    });

    clearBtn.addEventListener('click', () => {
      document.getElementById('title').value = '';
      document.getElementById('jd').value = '';
      resultEl.innerHTML = '';
      setStatus('');
      localStorage.removeItem('isg_last');
    });

    generateBtn.addEventListener('click', async () => {
      const title = document.getElementById('title').value.trim();
      const jd = document.getElementById('jd').value.trim();
      const seniority = document.getElementById('seniority').value;
      const focus = document.getElementById('focus').value;

      if (!title && !jd) {
        alert('Please enter a job title or job description.');
        return;
      }

      setStatus('Generating...', true);
      resultEl.innerHTML = '';

      try {
        const resp = await fetch('/generate', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ title, jd, seniority, focus })
        });

        if (!resp.ok) {
          const txt = await resp.text();
          throw new Error('Server error: ' + txt);
        }

        const data = await resp.json();
        // Save last
        localStorage.setItem('isg_last', JSON.stringify(data.scorecard));
        renderScorecard(data.scorecard);
        setStatus('Ready');
      } catch (err) {
        console.error(err);
        setStatus('Error: ' + (err.message || err));
        resultEl.innerHTML = '<div style="color:#b91c1c; margin-top:12px;">Error generating scorecard. Check server logs / API key.</div>';
      }
    });

    // Render the scorecard and show controls
    function renderScorecard(card) {
      // Build human-readable HTML
      const container = document.createElement('div');

      const meta = document.createElement('div');
      meta.className = 'meta';
      meta.innerHTML = '<strong>' + escapeHtml(card.title || '') + '</strong> &nbsp;•&nbsp; ' +
                       escapeHtml(card.seniority || '') + ' &nbsp;•&nbsp; ' + escapeHtml(card.focus || '');
      container.appendChild(meta);

      if (card.description) {
        const desc = document.createElement('div');
        desc.style.marginTop = '8px';
        desc.textContent = card.description;
        container.appendChild(desc);
      }

      // Competencies
      (card.competencies || []).forEach((c, idx) => {
        const comp = document.createElement('div');
        comp.className = 'competency';
        const h = document.createElement('div');
        h.innerHTML = '<strong>' + (idx+1) + '. ' + escapeHtml(c.name) + '</strong>';
        comp.appendChild(h);
        if (c.look_for) {
          const lf = document.createElement('div');
          lf.className = 'meta';
          lf.style.marginTop = '6px';
          lf.textContent = 'What to look for: ' + c.look_for;
          comp.appendChild(lf);
        }
        const qList = document.createElement('ol');
        qList.style.marginTop = '8px';
        (c.questions || []).forEach(q => {
          const li = document.createElement('li');
          li.textContent = q;
          qList.appendChild(li);
        });
        comp.appendChild(qList);

        // Rubric
        const rubricTitle = document.createElement('div');
        rubricTitle.style.marginTop = '8px';
        rubricTitle.innerHTML = '<strong>Rating Rubric (1–5)</strong>';
        comp.appendChild(rubricTitle);

        const table = document.createElement('div');
        table.style.display = 'grid';
        table.style.gridTemplateColumns = 'repeat(5,1fr)';
        table.style.gap = '6px';
        table.style.marginTop = '8px';
        const anchors = c.rubric || {};
        for (let i=1;i<=5;i++) {
          const cell = document.createElement('div');
          cell.style.border = '1px solid #eef2ff';
          cell.style.padding = '8px';
          cell.style.borderRadius = '6px';
          cell.style.background = '#fff';
          cell.innerHTML = '<strong>' + i + '</strong><div style="font-size:13px; margin-top:6px;">' + (escapeHtml(anchors[String(i)] || '') || '<span style="color:#94a3b8">—</span>') + '</div>';
          table.appendChild(cell);
        }
        comp.appendChild(table);

        container.appendChild(comp);
      });

      // Controls below the rendered card
      const ctrl = document.createElement('div');
      ctrl.className = 'controls';
      ctrl.style.marginTop = '12px';

      const copyMD = document.createElement('button');
      copyMD.textContent = 'Copy as Markdown';
      copyMD.onclick = () => {
        navigator.clipboard.writeText(makeMarkdown(card));
        copyMD.textContent = 'Copied';
        setTimeout(()=> copyMD.textContent = 'Copy as Markdown', 1200);
      };
      ctrl.appendChild(copyMD);

      const copyJSON = document.createElement('button');
      copyJSON.textContent = 'Copy JSON';
      copyJSON.onclick = () => {
        navigator.clipboard.writeText(JSON.stringify(card, null, 2));
        copyJSON.textContent = 'Copied';
        setTimeout(()=> copyJSON.textContent = 'Copy JSON', 1200);
      };
      ctrl.appendChild(copyJSON);

      const downloadPdf = document.createElement('button');
      downloadPdf.textContent = 'Download PDF';
      downloadPdf.onclick = () => {
        // Use html2pdf to generate PDF from container
        const opt = {
          margin:       10,
          filename:     (card.title||'scorecard') + '.pdf',
          image:        { type: 'jpeg', quality: 0.98 },
          html2canvas:  { scale: 2 },
          jsPDF:        { unit: 'pt', format: 'a4', orientation: 'portrait' }
        };
        // Build a printable element for cleaner layout
        const printable = document.createElement('div');
        printable.style.padding = '20px';
        printable.style.fontFamily = 'Arial, sans-serif';
        printable.appendChild(container.cloneNode(true));
        html2pdf().from(printable).set(opt).save();
      };
      ctrl.appendChild(downloadPdf);

      const showJsonBtn = document.createElement('button');
      showJsonBtn.textContent = 'Show JSON';
      showJsonBtn.className = 'secondary';
      showJsonBtn.onclick = () => {
        const pre = document.createElement('pre');
        pre.textContent = JSON.stringify(card, null, 2);
        resultEl.appendChild(pre);
        showJsonBtn.style.display = 'none';
      };
      ctrl.appendChild(showJsonBtn);

      container.appendChild(ctrl);

      // Render into page
      resultEl.innerHTML = '';
      resultEl.appendChild(container);
    }

    function makeMarkdown(card) {
      let md = '# ' + (card.title || 'Scorecard') + '\\n\\n';
      md += '**Seniority:** ' + (card.seniority || '') + '  \\n';
      md += '**Focus:** ' + (card.focus || '') + '  \\n\\n';
      if (card.description) md += card.description + '\\n\\n';
      (card.competencies || []).forEach((c, i) => {
        md += '## ' + (i+1) + '. ' + c.name + '\\n';
        if (c.look_for) md += '_What to look for:_ ' + c.look_for + '\\n\\n';
        c.questions.forEach(q => {
          md += '- ' + q + '\\n';
        });
        md += '\\n**Rubric (1–5):**\\n';
        for (let j=1;j<=5;j++) {
          md += '- ' + j + ': ' + (c.rubric && c.rubric[j] ? c.rubric[j] : '') + '\\n';
        }
        md += '\\n';
      });
      md += '\\n_Generated by ISG (MVP). Review and edit before use._';
      return md;
    }

    // basic HTML escape
    function escapeHtml(s) {
      if (!s && s !== 0) return '';
      return String(s).replace(/[&<>"']/g, function(m) {
        return ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m]);
      });
    }
  </script>
</body>
</html>
  `);
});

// API: /generate - call OpenAI and return structured JSON
app.post("/generate", async (req, res) => {
  const OPENAI_API_KEY = process.env.OPENAI_API_KEY;
  const MODEL = process.env.OPENAI_MODEL || "gpt-4"; // default; can override with env var

  if (!OPENAI_API_KEY) {
    res.status(500).send("Missing OPENAI_API_KEY environment variable.");
    return;
  }

  const body = req.body || {};
  const title = (body.title || "").trim();
  const jd = (body.jd || "").trim();
  const seniority = body.seniority || "mid";
  const focus = body.focus || "technical";

  // Build compact prompt with strict JSON-only instruction + schema example
  const systemPrompt = `
You are an assistant that MUST output only valid JSON (no surrounding commentary).
Produce a single JSON object with these top-level fields:
- title: string (the job title)
- description: string (short job description or summary, if provided)
- seniority: one of "junior","mid","senior"
- focus: one of "technical","leadership","cultural","product","sales"
- competencies: array of 3-5 competency objects

Each competency object must contain:
- name: short competency name (e.g., "System Design", "Collaboration")
- look_for: one-line guidance "what to look for" (max ~20 words)
- questions: array of 2-3 interview questions (behavioral or technical) tailored to competency
- rubric: object with keys "1","2","3","4","5" mapping to concise anchor strings.
  - Anchors must be concrete; ensure at minimum anchors for "1", "3", and "5".
  - Keep each anchor <= 30 words.

Constraints:
- Output strictly JSON, parsable by JSON.parse.
- competencies length must be between 3 and 5.
- Each competency must have at least 2 questions.
- Use short concise text to limit tokens.
- Avoid mentioning sensitive traits (age, race, gender, disability).
- Tone: neutral and practical.
`;

  // Build user prompt with inputs and explicit minimal example of shape (not full sample)
  const userPrompt = `
Job title: ${title || "N/A"}
Job description / summary: ${jd || "N/A"}
Seniority: ${seniority}
Hiring focus: ${focus}

Return a JSON object matching the schema defined by system instruction.
Keep descriptions short. If job description is "N/A", infer reasonable competencies from job title and focus.
`;

  try {
    // Compose chat messages
    const messages = [
      { role: "system", content: systemPrompt },
      { role: "user", content: userPrompt }
    ];

    // Call OpenAI Chat Completions
    const r = await fetch("https://api.openai.com/v1/chat/completions", {
      method: "POST",
      headers: {
        "Authorization": "Bearer " + OPENAI_API_KEY,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        model: MODEL,
        messages,
        temperature: 0.2,
        max_tokens: 900,
        n: 1
      })
    });

    if (!r.ok) {
      const text = await r.text();
      console.error("OpenAI error:", r.status, text);
      res.status(500).send("OpenAI API error: " + text);
      return;
    }

    const j = await r.json();
    // Extract assistant content
    const content = (((j || {}).choices || [])[0] || {}).message || {}).content || "";

    // Attempt to locate JSON in content (robust extraction)
    let jsonText = content.trim();
    // If there is surrounding text, try to extract {...}
    if (!jsonText.startsWith("{")) {
      const m = jsonText.match(/(\{[\\s\\S]*\})/);
      if (m) jsonText = m[1];
    }

    // Parse
    let parsed;
    try {
      parsed = JSON.parse(jsonText);
    } catch (parseErr) {
      console.error("Failed to parse JSON from model:", parseErr);
      // Return helpful debug info (but keep user-facing short)
      res.status(500).send("Model returned invalid JSON. Try again or simplify the JD.");
      return;
    }

    // Basic validation
    if (!parsed.competencies || !Array.isArray(parsed.competencies) || parsed.competencies.length < 3) {
      res.status(500).send("Validation failed: must contain 3-5 competencies. Model output: " + JSON.stringify(parsed).slice(0,1000));
      return;
    }
    // Ensure each competency has >=2 questions and rubric
    for (const c of parsed.competencies) {
      if (!c.questions || !Array.isArray(c.questions) || c.questions.length < 2) {
        res.status(500).send("Validation failed: each competency must have >=2 questions.");
        return;
      }
      if (!c.rubric || typeof c.rubric !== "object") {
        res.status(500).send("Validation failed: each competency must have rubric object.");
        return;
      }
      // Ensure anchors for 1,3,5 exist
      if (!c.rubric["1"] || !c.rubric["3"] || !c.rubric["5"]) {
        res.status(500).send("Validation failed: rubric must include anchors for 1,3,5.");
        return;
      }
    }

    // Attach request metadata
    const scorecard = {
      title: parsed.title || title || "",
      description: parsed.description || jd || "",
      seniority: parsed.seniority || seniority,
      focus: parsed.focus || focus,
      competencies: parsed.competencies
    };

    res.json({ success: true, scorecard });

  } catch (err) {
    console.error("Server error:", err);
    res.status(500).send("Server error: " + err.message);
  }
});

// Start server
app.listen(port, () => {
  console.log(\`ISG MVP running at http://localhost:\${port} (OpenAI model: \${process.env.OPENAI_MODEL || 'gpt-4'})\`);
});
```

5. Setup instructions

Prerequisites:
- Node.js 18+ (for global fetch) or Node 16+ (if you install node-fetch and adjust)
- OpenAI API key (set as OPENAI_API_KEY)

Steps:
1. Create a project folder and save server.js (the file above) into it.
2. Initialize and install dependencies:
   - Run:
     - npm init -y
     - npm install express
3. Set your OpenAI API key in your environment:
   - macOS / Linux:
     - export OPENAI_API_KEY="sk-..."
   - Windows (PowerShell):
     - $env:OPENAI_API_KEY="sk-..."
   - Optionally, set model:
     - export OPENAI_MODEL="gpt-4" (or "gpt-3.5-turbo" if you do not have GPT-4)
4. Start the app:
   - node server.js
5. Open http://localhost:3000 in your browser.
6. Use the UI: paste a job title and/or description, choose seniority & focus, click "Generate Scorecard". After generation you can:
   - Copy as Markdown
   - Copy JSON
   - Download a PDF
   - Show raw JSON

Notes / Troubleshooting:
- If you receive "Missing OPENAI_API_KEY", ensure the env var is exported in the same shell where you run node.
- If you do not have access to "gpt-4", set OPENAI_MODEL to "gpt-3.5-turbo" or another available chat model.
- For deployment (Vercel/Render), use their environment variable settings and deploy server.js as a Node service. For serverless platforms you might adapt into a serverless function.

6. Future improvements (post-MVP)
Short-term (next 1–4 weeks):
- Improve prompt & two-pass normalization:
  - Use a second normalization pass to standardize rubric anchors and fill missing anchor values.
  - Add deterministic examples in system prompt to reduce hallucination.
- Quick-edit UI:
  - Allow inline renaming of competency names and re-generation of only affected parts (call API with "regenerate competency X" instruction).
- Add lightweight bias check:
  - Detect and flag potentially biased phrasing using heuristics or a small rule set; provide rewrite suggestions.
- Retry & caching:
  - Implement caching for identical JD+params to reduce costs & latency.
  - Implement safe automatic retry when model returns unparsable output.
- Add minimal authless link-sharing (temporary shareable link stored in ephemeral server memory / signed token).

Mid-term (1–3 months):
- Persistent role library (database) and basic user accounts.
- Template library and ability to import a job posting URL.
- Export integrations (Greenhouse/Lever) and CSV output for ATS ingestion.
- Collaborative editing and versioning of scorecards.

Long-term (3–12 months):
- Calibration analytics across scorecards to measure inter-rater reliability.
- Closed-loop: connect scorecards to hiring outcomes to refine competencies/questions.
- Enterprise features: SSO, audit logs, data residency.
- Multi-language support and bias auditing by domain experts.

Acceptance & next steps for beta:
- Run internal beta with 10 recruiters/hiring managers.
- Collect metrics: generation time, quality ratings, download conversion.
- Iterate on prompt & quick-edit UX based on feedback.

Final notes
- The MVP is intentionally minimal and uses a single-file server for quick setup. It focuses on the core workflow: JD -> structured scorecard JSON -> human-readable card + PDF/MD/JSON exports.
- Be cautious with sensitive or proprietary job descriptions. The UI surfaces a short privacy note; for production, ensure proper data policies and user consent.

If you'd like, I can:
- Provide an alternate version using a Next.js serverless function and React frontend (Vercel-optimized).
- Add a small script to convert generated scorecards to Greenhouse/Lever scorecard formats.
- Improve the prompt to include example outputs for a few roles (Software Engineer, Product Manager, Sales Rep) to increase determinism.