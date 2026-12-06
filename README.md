# CADCivilAC

*Desktop civil engineering CAD application, v11.0.40. Closed source.*

I'm a working civil/AutoCAD drafter in Alberta, and I'm building CADCivilAC to replace the tools I use every day.

## Features

- **Civil ribbon** with custom tools for storm and sanitary pipe networks: pipe grips, pipe splitting, and invert editing at both ends.
- **Road alignment design** with smooth tangent-to-arc joins and arc-angle validation.
- **Ground surfaces** built from real survey data. A 10,000+ point surface redraws in 3–6 ms, at about 2 ms per frame.
- **Word and Excel linking.**
- **"Prepare for Issue" workflow** for getting drawing sets ready to issue.

## Quality

Every release goes through a strict regression process. Each defect gets a check that fails on the old version and passes on the fix. The suite is now at 1,900+ automated checks with zero failures, including tests on real survey data such as a Montreal site seam check.

## How it's built

I build it with AI coding agents (Cursor, Antigravity, Claude Code, OpenCode), and Grok Bot orchestrates the work. It drives the agents on my PC, tracks each release order, and reports results back to my phone. Next, I want to move more of the build onto Grok Build and the Grok API.

---

*The source code is private. This page is an overview only.*
