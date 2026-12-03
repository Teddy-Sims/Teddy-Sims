# Prompt Log

The first two entries below were reconstructed on 2026-09-27 from retained conversation history after instructor feedback. They are labeled reconstructed rather than presented as contemporaneous entries. Future sessions will be appended when the files change, and past entries will not be edited.

## 2026-09-16 — Professional bio setup (reconstructed)

- **What I asked:** Create a friendly professional bio for my public GitHub portfolio and use she/her pronouns.
- **What AI produced:** A first-person professional bio describing my operations, military, financial-services, HR, and small-business background.
- **What was wrong:** The file was committed as `Bio.md` while `README.md` linked to `BIO.md`, creating a broken case-sensitive link.
- **How it was caught:** Instructor feedback identified the mismatch, and a live public-repository check confirmed it.

## 2026-09-16 — Executive resume setup (reconstructed)

- **What I asked:** Create an executive-leadership version of `RESUME.md` using known information and placeholders for missing details.
- **What AI produced:** A quantified Markdown resume emphasizing leadership of 80–100 employees, support for 600+ soldiers and family members, a 60%+ safety improvement, multimillion-dollar asset responsibility, and $10M+ in assets under management.
- **What was wrong:** The draft contained twelve unfinished template slots and was committed publicly without a final verification pass.
- **How it was caught:** Instructor feedback listed the placeholders and explained why the missing human verification step mattered.

## 2026-09-27 — Repository correction pack

- **What I asked:** Review my live GitHub profile against my instructor’s feedback and help me correct the repository.
- **What AI produced:** A corrected resume with unverified fields removed, a properly capitalized bio, tailored AI conventions, a Claude pointer, a prompt log, a protective `.gitignore`, and tracked README files for the required folder structure.
- **What was wrong:** The earlier public repository still contained unfinished placeholders and a broken bio link. Missing facts could not be responsibly invented.
- **How it was caught:** The live repository was inspected file by file, all internal links were checked against exact filenames, and the correction pack was scanned for leftover template placeholders before packaging.

## 2026-09-27 — Perfect competition engagement brief review

**What I asked:** Review my engagement brief without rewriting it or suggesting replacement wording. Identify implicit assumptions, unsupported claims, three questions a client might ask, and whether my hypothesis was falsifiable.

**What AI produced:** A critique of the brief’s assumptions, supporting logic, economic claims, and falsifiability.

**What was wrong:** The draft required a final review to ensure that the hypothesis could be tested and that the stated assumptions and claims were adequately supported.

**How it was caught:** I reviewed the final brief myself against the case facts and assignment requirements. I did not incorporate the AI critique or use AI-generated wording in my submitted brief.

## 2026-11-26 — Stage 1.1 revisions after 29 September feedback

**What I asked:** Review my engagement brief without rewriting it or suggesting replacement wording. Explain unsupported claims and incorrect assumptions.

**What AI produced:** $20,000 fixed-cost correction, the 1,440 hours per worker, the prices and diminishing-returns rates you added to your reasoning, and the 6,480-hour test.

**What was wrong:** The draft required a final review to ensure that the underlying assumptions of the model were clearly understood and that all feedback points had been responded to.

**How it was caught:** I skipped logging the revision and it was identified in class discussion, then again in the revision feedback sweep from 29 September.

## 2026-12-02 — Stage 1.2 Specification Development

**What I asked:** Review my professor's rubric and previous feedback. I asked ChatGPT to review the input table I drafted and flag incorrect values, units, duplicate names, and circular formulas. I asked ChatGPT to identify where a builder would have to guess, name terms I hadn’t defined, and ask me what was missing. I asked it to leave the wording and decisions to me.

**What AI produced:** Corrections to nomenclature in my inputs, an overview of how to build the structure and the larger processes for understanding the case and building the workbook. 

**What was wrong:** I copied the carrot labor formula into MES_HRS, using TOM_HRS / 3. I also reused three tomato input names for mesclun. That gave mesclun the wrong labor input and duplicated names the workbook needed to keep distinct. My Purpose section said to maximize revenue, while my Solver instructions said to maximize season profit. That gave the builder two different objectives. My TEMP_HRS_CAP formula referenced MAX_TEMP_FIELD_HRS, which already depended on TEMP_HRS_CAP. That created a circular reference.

## 2026-12-02 — Stage 1.2 Produced Excel file model according to specification document

**What I asked:** Here is my model specification. Build the workbook it specifies exactly:
every input a named range with the stated unit, every calculated cell a
formula (no pasted values), the validation rules computed in the workbook,
and the check figures treated as acceptance criteria.
Give me the result as a downloadable .xlsx file — not a table in the chat,
not a .csv, and not a Word or PDF document.
If anything in the spec is ambiguous, ask me questions before you build.

**What AI produced:** A 6 sheet workbook that includes the named inputs, live formulas, and validation checks from your spec. It opens at the independently verified optimum of 10 tomato, 20 carrot, and 30 mesclun beds, with $42,761.66 in season profit. Your original prediction is correctly flagged as infeasible, and the sixth tomato bed’s marginal cost matches the Farm Profit Lab within the specified $1 tolerance. 

**What was wrong:** There was a question on labeling a price crossing and and asking if the native Solver runs should be recorded in desktop after delivery. Structure describes the cost of the next bed, while Calculation logic and Conventions assign marginal cost to the bed added. Using the bed-added convention, marginal cost first exceeds price at beds 11 / 11 / 7. The preceding counts are 10 / 10 / 6, your acceptance targets. Carrots and mesclun also cross back below price later. I chose to display marginal cost on the bed-added row, reporting 10 / 10 / 6 as the counts immediately before the first upward crossings, and marking any later crossings.

**How it was caught:** ChatGPT flagged the details needed before it built the excel model. 

## 2026-12-02 — Stage 1.3 Finish Audit for Analysis + Prompt Log

**What I asked:** As I completed each check, I asked Chat GPT to verify that I had received the correct result and completed the prompt in accordance with the rubric.

**What AI produced:** It reviewed my screenshot of the two Solver run records. It explained how to compare the workbook with my hand calculation, the Farm Profit Lab, and the published benchmark.

**What was wrong:** The two rows labeled as final Solver results still showed the starting mixes, `0 / 0 / 0` and `20 / 0 / 0`. The first mix was feasible but had a $20,000 loss. The second exceeded the farm’s labor capacity. Neither row showed the benchmark solution of 10 tomato, 20 carrot, and 30 mesclun beds.

## 2026-12-03 — Stage 1.3 Perfect Competition Analysis Revision

**What I asked:** I shared my analysis draft and asked ChatGPT to check it against the four rubric questions, and suggest missed information and unsupported claims on all four sections. 

**What AI produced:** It rewrote the four sections, moved the Excel cell citations closer to the claims they support, embedded both figures, and added a table comparing the profit from relaxing the carrot and mesclun caps.

**What I did with it:** I correctly embedded the figures for the analysis document, revised misleading wording around total seasonal profit vs additional profit, showed resulting mix and profit gain per crop, and connected each dip in marginal cost to the change in hourly labor rate while the hours needed for another bed continue to rise.

**How it was caught:** ChatGPT compared the recorded bed counts with the starting values and the published benchmark. The workbook also flagged the first run as “Feasible, differs from target” and the second as “Infeasible.” 
