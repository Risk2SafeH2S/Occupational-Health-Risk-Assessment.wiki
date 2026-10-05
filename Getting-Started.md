<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<p>OHA Studio is a single web page that runs entirely in your browser. There is nothing to install and no account to create. Your work is kept in the browser while you work and in an engagement file that you save.</p>
<p><strong><a href="https://risk2safeh2s.github.io/Occupational-Health-Risk-Assessment/">Open OHA Studio</a></strong></p>
<h2>What you need</h2>
<ul>
<li>A current version of Chrome, Edge, Safari or Firefox on a laptop or tablet.</li>
<li>OEL values from sources you are licensed to use. The app ships with none (see [[OEL Library and Licensing]]).</li>
<li>For field use offshore or at remote plants: open the app once while online. It then works offline.</li>
</ul>
<h2>Your first ten minutes</h2>
<ol>
<li>Open the studio. The start screen offers three choices:
<ul>
<li><strong>Load the sour gas demo</strong>: a complete baseline assessment using the generic AIHA / EN 689 method.</li>
<li><strong>Load the ADNOC OHRM demo</strong>: the same plant assessed to ADNOC HSE-OH-ST03.</li>
<li><strong>Start a new engagement</strong>: a blank engagement.</li>
</ul>
</li>
<li>Load a demo and follow the numbered steps in the left rail (0 to 6). A filled circle means the step is complete; an outlined one means it has started.</li>
<li>Open <strong>Exposure</strong>, select a profile, and change a sample result. The statistics, log-probability plot and QA checks update immediately.</li>
<li>Open <strong>QA checks</strong> to see what blocks sign-off.</li>
<li>Open <strong>Report</strong> and select <strong>Generate preview</strong>.</li>
</ol>
<p>The demo OEL values are labelled as placeholders. They are not real limits.</p>
<h2>Starting a real engagement</h2>
<ol>
<li>Go to <strong>Settings and audit</strong> and enter your name and credentials. They are stamped on every audit entry and decision.</li>
<li>Select <strong>Start a new engagement</strong>, or <strong>Start new engagement</strong> in Settings, and complete the Engagement step (see [[Engagement and Decision Standard]]).</li>
<li>Work through the steps in order:
<ul>
<li>[[OHID Initial Diagnostic]]</li>
<li>[[Similar Exposure Groups]]</li>
<li>OHRA: [[OHRA Generic Method]] or [[ADNOC HSE-OH-ST03 OHRA]]</li>
<li>[[Exposure Data and Statistics]]</li>
<li>[[Controls RPE and Remedial Action Plans]]</li>
<li>[[Reports QA Checks and Sign-off]]</li>
</ul>
</li>
<li>Select <strong>Save file</strong> at the end of every working session.</li>
</ol>
<h2>Saving and opening work</h2>

Action | What happens
-- | --
Autosave | Every change is saved in this browser. This protects against a closed tab, but it is not a backup.
Save file | Downloads the engagement as an .ohs.json file. This file is the system of record.
Save encrypted file | Downloads an AES-256-GCM encrypted file protected by your passphrase. Use it for any file that leaves your device.
Open file | Loads an engagement file and verifies its audit chain.


<p>The browser holds one engagement at a time. Save the current one before opening another or starting a new one.</p>
<h2>Screen layout</h2>
<ul>
<li><strong>Left rail:</strong> the seven workflow steps, then Overview, QA checks (with counts of blocking and open items) and Settings and audit.</li>
<li><strong>Top bar:</strong> the current engagement, the autosave time, and the <strong>Open file</strong> and <strong>Save file</strong> buttons.</li>
<li><strong>Tables:</strong> edit cells in place. Changes save when you leave the cell. <strong>Add row</strong> buttons sit under each table, and <strong>×</strong> deletes a row.</li>
<li><strong>Hints:</strong> column headings marked ⓘ explain the field when you hover over them.</li>
</ul>
<h2>Next</h2>
<ul>
<li>[[Data Privacy and Security]]: where your data goes, and where it does not.</li>
<li>[[FAQ]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Getting Started

OHA Studio is a single web page that runs entirely in your browser. There is nothing to install and no account to create. Your work is kept in the browser while you work and in an engagement file that you save.

**[[Open OHA Studio](https://risk2safeh2s.github.io/Occupational-Health-Risk-Assessment/)](https://risk2safeh2s.github.io/Occupational-Health-Risk-Assessment/)**

## What you need

- A current version of Chrome, Edge, Safari or Firefox on a laptop or tablet.
- OEL values from sources you are licensed to use. The app ships with none (see [[OEL Library and Licensing]]).
- For field use offshore or at remote plants: open the app once while online. It then works offline.

## Your first ten minutes

1. Open the studio. The start screen offers three choices:
   - **Load the sour gas demo**: a complete baseline assessment using the generic AIHA / EN 689 method.
   - **Load the ADNOC OHRM demo**: the same plant assessed to ADNOC HSE-OH-ST03.
   - **Start a new engagement**: a blank engagement.
2. Load a demo and follow the numbered steps in the left rail (0 to 6). A filled circle means the step is complete; an outlined one means it has started.
3. Open **Exposure**, select a profile, and change a sample result. The statistics, log-probability plot and QA checks update immediately.
4. Open **QA checks** to see what blocks sign-off.
5. Open **Report** and select **Generate preview**.

The demo OEL values are labelled as placeholders. They are not real limits.

## Starting a real engagement

1. Go to **Settings and audit** and enter your name and credentials. They are stamped on every audit entry and decision.
2. Select **Start a new engagement**, or **Start new engagement** in Settings, and complete the Engagement step (see [[Engagement and Decision Standard]]).
3. Work through the steps in order:
   - [[OHID Initial Diagnostic]]
   - [[Similar Exposure Groups]]
   - OHRA: [[OHRA Generic Method]] or [[ADNOC HSE-OH-ST03 OHRA]]
   - [[Exposure Data and Statistics]]
   - [[Controls RPE and Remedial Action Plans]]
   - [[Reports QA Checks and Sign-off]]
4. Select **Save file** at the end of every working session.

## Saving and opening work

| Action | What happens |
| --- | --- |
| Autosave | Every change is saved in this browser. This protects against a closed tab, but it is not a backup. |
| **Save file** | Downloads the engagement as an `.ohs.json` file. This file is the system of record. |
| **Save encrypted file** | Downloads an AES-256-GCM encrypted file protected by your passphrase. Use it for any file that leaves your device. |
| **Open file** | Loads an engagement file and verifies its audit chain. |

The browser holds one engagement at a time. Save the current one before opening another or starting a new one.

## Screen layout

- **Left rail:** the seven workflow steps, then Overview, QA checks (with counts of blocking and open items) and Settings and audit.
- **Top bar:** the current engagement, the autosave time, and the **Open file** and **Save file** buttons.
- **Tables:** edit cells in place. Changes save when you leave the cell. **Add row** buttons sit under each table, and **×** deletes a row.
- **Hints:** column headings marked ⓘ explain the field when you hover over them.

## Next

- [[Data Privacy and Security]]: where your data goes, and where it does not.
- [[FAQ]]