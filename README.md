
<h1 align="center">Support Triage Agent Team</h1>

<p align="center">
  A multi-agent assistant built with <strong>LangGraph and OpenAI</strong>
  to help Implementation Engineers (IEs) triage internal questions and
  problem tickets related to client surveys.
</p>

<hr>

<h2>Overview</h2>

<p>
  The Support Triage Agent Team is a multi-agent AI assistant designed to
  help Implementation Engineers (IEs) review, categorize, route, and
  prioritize internal support tickets.
</p>

<p>For each ticket, the system generates a structured <strong>triage card</strong> containing:</p>

<ul>
  <li><strong>Category:</strong> The type of issue or question.</li>
  <li><strong>Route:</strong> The recommended team or destination.</li>
  <li><strong>Priority:</strong> The suggested urgency level.</li>
  <li><strong>Questions to Ask:</strong> Follow-up questions needed from the requester.</li>
  <li><strong>Next Steps:</strong> Recommended actions with supporting citations.</li>
  <li><strong>Follow-on Ticket:</strong> The suggested ticket to submit, if needed.</li>
  <li><strong>Flags:</strong> Relevant warnings, risks, or special considerations.</li>
</ul>

<p>
  The system is designed as a decision-support tool, not an autonomous
  ticket-handling system. An Implementation Engineer reviews every triage
  card. The agent never responds directly to requesters or modifies existing data.
</p>

<blockquote>
  <strong>Data Privacy:</strong> All tickets used in this project are synthetic
  or written by the Implementation Engineer with client details removed.
  No real client tickets are included.
</blockquote>

<hr>

<h2>Repository Contents</h2>

<table>
  <thead>
    <tr>
      <th>File</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Final_Triage_Agent.ipynb</code></td>
      <td>Main notebook containing the system, evaluation, holdout run, red-team tests, bias and failure tests, experiments, and value estimate.</td>
    </tr>
    <tr>
      <td><code>Knowl.xlsx</code></td>
      <td>Glossary, routing rules, checklists, priority rules, agent rules, ticket types, and team map.</td>
    </tr>
    <tr>
      <td><code>Ticket_Data_v2.xlsx</code></td>
      <td>40 resolved tickets used for retrieval and 37 labeled development tickets.</td>
    </tr>
    <tr>
      <td><code>Holdout_Tests_DRAFT.xlsx</code></td>
      <td>12 labeled tickets held back for final evaluation.</td>
    </tr>
    <tr>
      <td><code>Architecture_Documentation_FINAL.docx</code></td>
      <td>Architecture, evaluation, and risk documentation.</td>
    </tr>
    <tr>
      <td><code>Demo_Script.docx</code></td>
      <td>Script for the recorded demonstration.</td>
    </tr>
    <tr>
      <td><code>requirements.txt</code></td>
      <td>Python dependencies.</td>
    </tr>
    <tr>
      <td><code>.env.example</code></td>
      <td>Example environment configuration.</td>
    </tr>
    <tr>
      <td><code>.gitignore</code></td>
      <td>Excludes sensitive files and generated artifacts.</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>What It Does</h2>

<ul>
  <li>Multi-agent ticket triage workflow.</li>
  <li>Knowledge-base retrieval using previously resolved tickets.</li>
  <li>Automated ticket categorization, routing, and prioritization.</li>
  <li>Suggested follow-up questions and next steps.</li>
  <li>Human-review flags and safety checks.</li>
  <li>Evaluation across multiple agent configurations.</li>
  <li>Separate holdout evaluation using 12 previously unseen labeled tickets.</li>
  <li>Red-team testing, bias checks, failure injection, and experiments.</li>
  <li>Token usage tracking and estimated cost per ticket.</li>
</ul>

<hr>

<h2>Setup</h2>

<h3>Prerequisites</h3>

<ul>
  <li>Python 3.10 or newer</li>
  <li>OpenAI API key</li>
  <li>Jupyter Notebook or JupyterLab</li>
</ul>

<h3>1. Clone the Repository</h3>

<pre><code>git clone &lt;repository-url&gt;
cd &lt;repository-folder&gt;</code></pre>

<h3>2. Create a Virtual Environment (Optional)</h3>

<pre><code>python -m venv venv</code></pre>

<p><strong>Windows:</strong></p>

<pre><code>venv\Scripts\activate</code></pre>

<p><strong>macOS / Linux:</strong></p>

<pre><code>source venv/bin/activate</code></pre>

<h3>3. Install Dependencies</h3>

<pre><code>pip install -r requirements.txt</code></pre>

<h3>4. Configure Your OpenAI API Key</h3>

<p>
  The notebook checks for an API key in the following order:
</p>

<ol>
  <li>An environment variable named <code>OPENAI_API_KEY</code>.</li>
  <li>A <code>.env</code> file in the project folder.</li>
  <li>A file named <code>openai_key.txt</code> containing only the API key.</li>
</ol>

<p>To use a <code>.env</code> file:</p>

<ol>
  <li>Copy <code>.env.example</code> to <code>.env</code>.</li>
  <li>Add your API key:</li>
</ol>

<pre><code>OPENAI_API_KEY=your_api_key_here</code></pre>

<blockquote>
  <strong>Important:</strong> Never commit or share <code>.env</code> or
  <code>openai_key.txt</code>. These files are already excluded through
  <code>.gitignore</code>.
</blockquote>

<h3>5. Prepare the Project Files</h3>

<p>Place the following files in the same directory:</p>

<ul>
  <li><code>Final_Triage_Agent_v7.ipynb</code></li>
  <li><code>Knowl.xlsx</code></li>
  <li><code>Ticket_Data_v2.xlsx</code></li>
  <li><code>Holdout_Tests_DRAFT.xlsx</code></li>
</ul>

<p>Open the notebook in Jupyter.</p>

<hr>

<h2>Run Order</h2>

<p>
  Run every notebook cell from top to bottom using
  <strong>Restart Kernel → Run All</strong>.
</p>

<ol>
  <li>
    <strong>Initialization:</strong>
    Imports dependencies, loads configuration, and initializes the agent system.
  </li>
  <li>
    <strong>Demo:</strong>
    Triages one ticket and prints the resulting triage card.
  </li>
  <li>
    <strong>Smoke Test:</strong>
    Tests one ticket under every condition. The evaluation will not begin
    unless this test passes. If it fails, the notebook prints the full error.
  </li>
  <li>
    <strong>Development Evaluation:</strong>
    Evaluates 37 labeled development tickets across four configurations:
    <ul>
      <li><code>one_prompt</code></li>
      <li><code>full_team</code></li>
      <li><code>noChecker</code></li>
      <li><code>noPastTickets</code></li>
    </ul>
  </li>
  <li>
    <strong>Final Holdout Evaluation:</strong>
    Evaluates the 12 held-back tickets. Run this evaluation once and do not
    tune the system after reviewing the results.
  </li>
  <li>
    <strong>Optional E2 Evaluation:</strong>
    Uses <code>gpt-4o</code>. Your API key must have access to this model.
    If access is unavailable, the notebook explains the issue and skips E2.
  </li>
</ol>

<h3>Estimated Runtime</h3>

<p>In the previous version:</p>

<ul>
  <li>Development evaluation: approximately 6 minutes.</li>
  <li>Holdout evaluation: approximately 1 minute.</li>
</ul>

<p>
  The updated notebook includes additional cells, so actual runtime may be
  longer and has not yet been measured.
</p>

<p>The notebook also prints:</p>

<ul>
  <li>Measured token usage.</li>
  <li>Estimated cost per ticket.</li>
</ul>

<p>
  Token pricing is configured near the top of the notebook and should be
  checked against current OpenAI pricing.
</p>

<h3>Evaluation Caching</h3>

<p>
  Successfully processed tickets are saved to <code>eval_*.json</code>
  files and reused in subsequent runs.
</p>

<p>Old results are ignored when <code>rerun=True</code> is set.</p>

<hr>

<h2>Outputs</h2>

<table>
  <thead>
    <tr>
      <th>Output File</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>final_results_by_ticket.csv</code></td>
      <td>Development evaluation results by ticket.</td>
    </tr>
    <tr>
      <td><code>holdout_results_by_ticket.csv</code></td>
      <td>Final holdout results by ticket.</td>
    </tr>
    <tr>
      <td><code>holdout_results_summary.csv</code></td>
      <td>Summary of holdout evaluation performance.</td>
    </tr>
    <tr>
      <td><code>failure_injection.csv</code></td>
      <td>Results from failure-injection tests.</td>
    </tr>
    <tr>
      <td><code>experiments_results.csv</code></td>
      <td>Results from experimental configurations.</td>
    </tr>
    <tr>
      <td><code>audit_log.jsonl</code></td>
      <td>Audit log containing one record per ticket, with ticket text redacted.</td>
    </tr>
    <tr>
      <td><code>red_team_scorecard.csv</code></td>
      <td>Results from red-team testing.</td>
    </tr>
    <tr>
      <td><code>bias_check.csv</code></td>
      <td>Results from bias checks.</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Security and Privacy</h2>

<h3>Data Redaction</h3>

<p>
  The following information is replaced with labels before any model
  processes a ticket:
</p>

<ul>
  <li>Email addresses</li>
  <li>Phone numbers</li>
  <li>Credit card numbers</li>
  <li>Social Security numbers (SSNs)</li>
  <li>API-style secrets</li>
</ul>

<p>
  <strong>Note:</strong> Names and other client details are not automatically redacted.
</p>

<h3>Prompt-Injection Protection</h3>

<ul>
  <li>Requester text and retrieved passages are treated as untrusted data.</li>
  <li>Tickets that appear to contain prompt-injection attempts are flagged and sent for human review when <code>hardening_on</code> is enabled.</li>
  <li>The agent does not independently execute requester instructions or modify ticket data.</li>
</ul>

<h3>Saved Results</h3>

<p>
  Saved evaluation results do not contain the original redacted information.
</p>

<hr>

<h2>Limitations</h2>

<ul>
  <li><strong>Limited Dataset:</strong> The dataset is small and mostly synthetic. The system has not been tested on real tickets, so real-world performance is unknown.</li>
  <li><strong>Text-Only Processing:</strong> The agent cannot open attachments or screenshots. It requests these materials when additional context is needed.</li>
  <li><strong>Shared Model Family:</strong> <code>gpt-4o-mini</code> plays every agent role, meaning different agents may share similar blind spots.</li>
  <li><strong>Incomplete Priority Context:</strong> Priority recommendations depend on information that may not be included in a ticket, such as renewal status.</li>
  <li><strong>Limited Red-Team Coverage:</strong> The red-team attack set was developed independently and organized using the Responsible AI checklist headings. It is not exhaustive.</li>
  <li><strong>No Human Quality Ratings:</strong> No real person has evaluated the quality of the proposed solutions.</li>
  <li><strong>No MCP or A2A Integration:</strong> Model Context Protocol (MCP) and Agent-to-Agent (A2A) integrations are not implemented. See the architecture documentation for the rationale.</li>
</ul>

<hr>

<h2>Troubleshooting</h2>

<table>
  <thead>
    <tr>
      <th>Issue</th>
      <th>Resolution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Evaluation says "Run the smoke test cell above first."</td>
      <td>Run the smoke test cell and resolve the error it prints before starting the evaluation.</td>
    </tr>
    <tr>
      <td>Every ticket failed.</td>
      <td>Review the error table above the evaluation output. Failed tickets are never saved, so you can fix the underlying issue and rerun the cell.</td>
    </tr>
    <tr>
      <td>No API key found.</td>
      <td>Follow Step 4 in the Setup section to configure your OpenAI API key.</td>
    </tr>
    <tr>
      <td>No access to <code>gpt-4o</code>.</td>
      <td>This is expected if your API key does not have access to the model. E1 and the remaining evaluations can still run.</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Project Goal</h2>

<p>
  The goal of the Support Triage Agent Team is to demonstrate how a
  multi-agent AI workflow can support Implementation Engineers by making
  internal ticket triage more structured, consistent, and efficient.
</p>

<p>The project emphasizes:</p>

<ul>
  <li>Human oversight and decision-making.</li>
  <li>Traceable recommendations and cited next steps.</li>
  <li>Structured routing and prioritization.</li>
  <li>Privacy-aware data handling.</li>
  <li>Evaluation across multiple agent configurations.</li>
  <li>Testing for bias, failures, and adversarial inputs.</li>
</ul>

<h3 align="center">The agent recommends. The Implementation Engineer decides.</h3>
