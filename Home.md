<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Welcome to the Occupational Health Risk Assessment wiki</h1>
<p>This wiki is the user guide for <strong>OHA Studio</strong>, the Risk2Safe occupational hygiene assessment studio. It carries an occupational hygiene engagement from scope to a signed report:</p>
<ul>
<li><strong>OHID:</strong> initial diagnostic.</li>
<li><strong>SEGs:</strong> similar exposure groups.</li>
<li><strong>OHRA:</strong> qualitative and quantitative risk assessment.</li>
<li><strong>Exposure statistics:</strong> AIHA, EN 689 and the 95% UCL.</li>
<li><strong>Controls and remedial action plans.</strong></li>
<li><strong>Report generation.</strong></li>
</ul>
<p>OHA Studio runs entirely in your browser. Engagement data stays on your device and in the engagement file you save; nothing goes to a server unless you switch on optional AI drafting with your own API key.</p>
<p><strong><a href="https://kannanpnp.github.io/Occupational-Health-Risk-Assessment/">Open OHA Studio</a></strong></p>
<hr>
<h2>How an engagement runs</h2>

Step | Module | What you do
-- | -- | --
0 | Engagement | Set scope, workforce and seasons, and lock the decision standard (OEL rule, statistical test, shift adjustment) with the client
1 | OHID | Map assessment units, agents, OELs, tasks, screening readings and immediate concerns
2 | SEGs | Group workers by process, task, agent and environment, then approve the groups
3 | OHRA | Rate each SEG × hazard and set the sampling priorities and monitoring plan
4 | Exposure | Enter results and review statistics, then record the hygienist's decision
5 | Controls | Evaluate controls and RPE adequacy, and record recommendations, MOC and handover
6 | Report | Clear QA checks, generate the report and sign


<h2>Assessment frameworks</h2>
<ul>
<li><strong>Generic (AIHA / EN 689):</strong> AIHA exposure categories 0–4, the EN 689 preliminary and statistical tests, and Brief &amp; Scala shift adjustment.</li>
<li><strong>ADNOC HSE-OH-ST03 (OHRM):</strong> severity 1–6 × likelihood A–F matrix and 95% UCL banding, plus:
<ul>
<li>the Appendix 5 Health Hazard Risk Register;</li>
<li>the Remedial Action Plan with EOH, HSE Manager and Facility Manager approvals;</li>
<li>Health Surveillance Plan and biological-monitoring triggers;</li>
<li>the Appendix 7 deliverables compliance list.</li>
</ul>
</li>
</ul>
<h2>Quick start</h2>
<ol>
<li>Open the studio and select <strong>Load the sour gas demo</strong> or <strong>Load the ADNOC OHRM demo</strong> to explore a complete engagement.</li>
<li>For real work, select <strong>Start a new engagement</strong> and complete the Engagement step.</li>
<li>Enter OELs from sources you are licensed to use; no OEL values ship with the app.</li>
<li>Save the engagement file regularly. Use <strong>Save encrypted file</strong> for files that leave your device.</li>
<li>Before issuing the report, clear all items under <strong>QA checks</strong>.</li>
</ol>
<h2>Wiki contents</h2>
<p><strong>Getting started</strong></p>
<ul>
<li>[[Getting Started]]</li>
<li>[[Engagement and Decision Standard]]</li>
<li>[[Data Privacy and Security]]</li>
</ul>
<p><strong>Assessment modules</strong></p>
<ul>
<li>[[OHID Initial Diagnostic]]</li>
<li>[[Similar Exposure Groups]]</li>
<li>[[OHRA Generic Method]]</li>
<li>[[ADNOC HSE-OH-ST03 OHRA]]</li>
<li>[[Exposure Data and Statistics]]</li>
<li>[[Controls RPE and Remedial Action Plans]]</li>
<li>[[Reports QA Checks and Sign-off]]</li>
</ul>
<p><strong>Reference</strong></p>
<ul>
<li>[[OEL Library and Licensing]]</li>
<li>[[Statistics Validation]]</li>
<li>[[Engagement File Format]]</li>
<li>[[Deploying on GitHub Pages]]</li>
<li>[[FAQ]]</li>
<li>[[Release Notes]]</li>
</ul>
<hr>
<h2>Important notes</h2>
<ul>
<li><strong>Professional judgement stays with the hygienist.</strong> The app structures data and runs validated statistics. Every exposure rating, SEG boundary, OEL selection, sample exclusion and final decision is made and signed by a named person.</li>
<li><strong>OEL values are not supplied.</strong> ACGIH TLVs and other licensed limits must be entered from your own licence. Never commit them to this public repository.</li>
<li><strong>Statistics are tested on every release</strong> against published EN 689 and tolerance-factor reference values. The arithmetic-mean 95% UCL uses a generalized confidence interval method that approximates IHSTAT's Land's exact UCL. Cross-check against IHSTAT when adopting the tool.</li>
<li><strong>Worker identities</strong> are recorded as pseudonyms. Do not enter individual medical or biological monitoring results.</li>
</ul>
<h2>Feedback and contributions</h2>
<p>Report problems or suggest improvements through the repository's <strong>Issues</strong> tab. For a statistics problem, include the dataset, the expected result and its source (for example, an IHSTAT output).</p>
<hr>
<p><em>OHA Studio is part of the Risk2Safe suite by H²S Consultants.</em></p></body></html><!--EndFragment-->
</body>
</html># Welcome to the Occupational Health Risk Assessment wiki

This wiki is the user guide for **OHA Studio**, the Risk2Safe occupational hygiene assessment studio. It carries an occupational hygiene engagement from scope to a signed report:

- **OHID:** initial diagnostic.
- **SEGs:** similar exposure groups.
- **OHRA:** qualitative and quantitative risk assessment.
- **Exposure statistics:** AIHA, EN 689 and the 95% UCL.
- **Controls and remedial action plans.**
- **Report generation.**

OHA Studio runs entirely in your browser. Engagement data stays on your device and in the engagement file you save; nothing goes to a server unless you switch on optional AI drafting with your own API key.

**[[Open OHA Studio](https://kannanpnp.github.io/Occupational-Health-Risk-Assessment/)](https://kannanpnp.github.io/Occupational-Health-Risk-Assessment/)**

---

## How an engagement runs

| Step | Module | What you do |
| --- | --- | --- |
| 0 | Engagement | Set scope, workforce and seasons, and lock the decision standard (OEL rule, statistical test, shift adjustment) with the client |
| 1 | OHID | Map assessment units, agents, OELs, tasks, screening readings and immediate concerns |
| 2 | SEGs | Group workers by process, task, agent and environment, then approve the groups |
| 3 | OHRA | Rate each SEG × hazard and set the sampling priorities and monitoring plan |
| 4 | Exposure | Enter results and review statistics, then record the hygienist's decision |
| 5 | Controls | Evaluate controls and RPE adequacy, and record recommendations, MOC and handover |
| 6 | Report | Clear QA checks, generate the report and sign |

## Assessment frameworks

- **Generic (AIHA / EN 689):** AIHA exposure categories 0–4, the EN 689 preliminary and statistical tests, and Brief & Scala shift adjustment.
- **ADNOC HSE-OH-ST03 (OHRM):** severity 1–6 × likelihood A–F matrix and 95% UCL banding, plus:
  - the Appendix 5 Health Hazard Risk Register;
  - the Remedial Action Plan with EOH, HSE Manager and Facility Manager approvals;
  - Health Surveillance Plan and biological-monitoring triggers;
  - the Appendix 7 deliverables compliance list.

## Quick start

1. Open the studio and select **Load the sour gas demo** or **Load the ADNOC OHRM demo** to explore a complete engagement.
2. For real work, select **Start a new engagement** and complete the Engagement step.
3. Enter OELs from sources you are licensed to use; no OEL values ship with the app.
4. Save the engagement file regularly. Use **Save encrypted file** for files that leave your device.
5. Before issuing the report, clear all items under **QA checks**.

## Wiki contents

**Getting started**
- [[Getting Started]]
- [[Engagement and Decision Standard]]
- [[Data Privacy and Security]]

**Assessment modules**
- [[OHID Initial Diagnostic]]
- [[Similar Exposure Groups]]
- [[OHRA Generic Method]]
- [[ADNOC HSE-OH-ST03 OHRA]]
- [[Exposure Data and Statistics]]
- [[Controls RPE and Remedial Action Plans]]
- [[Reports QA Checks and Sign-off]]

**Reference**
- [[OEL Library and Licensing]]
- [[Statistics Validation]]
- [[Engagement File Format]]
- [[Deploying on GitHub Pages]]
- [[FAQ]]
- [[Release Notes]]

---

## Important notes

- **Professional judgement stays with the hygienist.** The app structures data and runs validated statistics. Every exposure rating, SEG boundary, OEL selection, sample exclusion and final decision is made and signed by a named person.
- **OEL values are not supplied.** ACGIH TLVs and other licensed limits must be entered from your own licence. Never commit them to this public repository.
- **Statistics are tested on every release** against published EN 689 and tolerance-factor reference values. The arithmetic-mean 95% UCL uses a generalized confidence interval method that approximates IHSTAT's Land's exact UCL. Cross-check against IHSTAT when adopting the tool.
- **Worker identities** are recorded as pseudonyms. Do not enter individual medical or biological monitoring results.

## Feedback and contributions

Report problems or suggest improvements through the repository's **Issues** tab. For a statistics problem, include the dataset, the expected result and its source (for example, an IHSTAT output).

---

*OHA Studio is part of the Risk2Safe suite by H²S Consultants.*
