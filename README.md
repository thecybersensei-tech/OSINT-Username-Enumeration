<h1>Username Enumeration &amp; Cross-Platform Correlation</h1>

<h2>Title and Overview</h2>
<p>
  <strong>Project Name:</strong> Username Enumeration &amp; Cross-Platform Correlation (OSINT)<br>
  <strong>Date:</strong> 2026-12-13
</p>
<p>
  <strong>Summary:</strong> I conducted a passive Open-Source Intelligence (OSINT) investigation using a Kali Linux virtual machine to trace an authorized test handle across public platforms and evaluate identity correlation accuracy. After running automated handle checks and manually reviewing candidate URLs in an isolated browser, I cross-checked public profile clues to separate confirmed persona matches from coincidental false positives and document defensive takeaways for my GitHub portfolio.
</p>

<hr>

<h2>Objective and Scope</h2>
<p><strong>Technical Goals:</strong></p>
<ul>
  <li>Enumerate public profiles associated with an authorized test handle within a ~1-hour scope.</li>
  <li>Filter automated handle-check output to identify false positives from coincidental username reuse.</li>
  <li>Correlate verified accounts using public profile clues while staying strictly within authorized boundaries.</li>
</ul>

<p><strong>Tools and Architecture:</strong></p>
<ul>
  <li><strong>Environment:</strong> Kali Linux virtual machine with an isolated browser profile for manual review.</li>
  <li><strong>Tooling:</strong> Public username enumeration utility and reverse image search on public assets.</li>
  <li><strong>Scope Source:</strong> Authorized synthetic persona or self-owned test handle from a training lab.</li>
</ul>

<hr>

<h2>Step-by-Step Methodology</h2>
<ol>
  <li><strong>Define Scope and Target:</strong> I selected an authorized test handle (<code>&lt;authorized_test_handle&gt;</code>) in a training/synthetic context, avoiding unauthorized third-party targets or sensitive personal data.</li>
  <li><strong>Run Handle Enumeration in Kali Linux:</strong> I ran my enumeration command against the test handle in the Kali terminal to collect candidate public profile URLs:
    <pre><code>&lt;enumeration_command&gt; &lt;authorized_test_handle&gt;</code></pre>
  </li>
  <li><strong>Inspect Sample URLs in an Isolated Browser:</strong> I opened a sample of candidate links in an isolated browser profile to check whether profiles were genuinely active or reflected coincidental/empty pages.</li>
  <li><strong>Correlate Clues and Log False Positives:</strong> I compared bios, avatars, and activity patterns to label each checked entry as a verified match, false positive, or inconclusive.</li>
</ol>

<hr>

<h2>Findings and Observations</h2>
<ul>
  <li>
    <strong>Key Finding 1 — Summary of Hits vs. Verified Matches:</strong> Out of <code>&lt;X&gt;</code> candidate hits returned for <code>&lt;authorized_test_handle&gt;</code>, <code>&lt;Y&gt;</code> aligned with the target test persona and <code>&lt;Z&gt;</code> were flagged as false positives or unconfirmed.
    <br><em>Evidence Placeholder:</em> Insert a sanitized terminal summary screenshot or redacted output snippet here.
  </li>
  <li>
    <strong>Key Finding 2 — Coincidental Handle Reuse:</strong> Identical handles across platforms frequently belonged to unrelated users or generic placeholders, requiring manual correlation before drawing conclusions.
    <br><em>Evidence Placeholder:</em> Insert a sanitized verification table or annotated screenshot comparing candidate URLs and correlation notes.
  </li>
</ul>

<table>
  <thead>
    <tr>
      <th>Candidate Platform</th>
      <th>Observed Clues</th>
      <th>Classification</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>&lt;Platform A&gt;</td>
      <td>&lt;Matching bio / avatar&gt;</td>
      <td>Confirmed Match</td>
      <td>&lt;Brief correlation note&gt;</td>
    </tr>
    <tr>
      <td>&lt;Platform B&gt;</td>
      <td>&lt;Unrelated bio / different timeline&gt;</td>
      <td>False Positive</td>
      <td>&lt;Coincidental handle reuse&gt;</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Analysis and Lessons Learned</h2>
<ul>
  <li><strong>Automation Does Not Equal Attribution:</strong> Automated handle lookups surface potential locations where a string appears, but manual context review is essential to avoid false positives.</li>
  <li><strong>Multi-Signal Correlation Matters:</strong> Combining multiple independent public indicators (bios, avatars, activity consistency) reduces misattribution compared to relying on a single matching username.</li>
  <li><strong>Handle Reuse Creates Pivot Risk:</strong> Reusing the same handle across services makes it easier for observers to link public activity across accounts.</li>
</ul>

<hr>

<h2>Conclusion and Recommendations</h2>
<ul>
  <li><strong>Summary:</strong> Within roughly one hour, I completed a passive handle-enumeration and correlation exercise on Kali Linux and documented both verified matches and false positives.</li>
  <li><strong>Compartmentalize Identities:</strong> Avoid reusing identical handles, bios, or avatars across unrelated personal, professional, and lab accounts[cite: 2].</li>
  <li><strong>Sanitize Portfolio Artifacts:</strong> Remove personal identifiers, credentials, tokens, and unrelated third-party details before publishing to GitHub[cite: 2, 41].</li>
</ul>

<hr>

<details>
  <summary><strong>Interview Prep: STAR Method (Optional / Keep in Private Notes)</strong></summary>
  <ul>
    <li><strong>Situation:</strong> Needed a ~1-hour OSINT portfolio project showing handle correlation and false-positive filtering.</li>
    <li><strong>Task:</strong> Enumerate an authorized test handle on Kali Linux, verify results manually, and document defensive takeaways.</li>
    <li><strong>Action:</strong> Ran handle enumeration in Kali, reviewed sample URLs in an isolated browser, and compared profile clues to separate true matches from false positives.</li>
    <li><strong>Result:</strong> Created a structured write-up with verified hit counts, false-positive analysis, and identity-hygiene recommendations.</li>
  </ul>
</details>
