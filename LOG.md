" Learning log
# Learning log

## Week 1, Session 1 (November 16, 2026)

**What I did**
- Installed VS Code and learned to work in its built-in terminal.
- Practiced six basic commands for moving around and creating files.
- Confirmed Git was installed.
- In GitHub, made my email address private and blocked command-line pushes that would expose it.
- Told Git who I am (name and private email) and set the main branch name to "main."

**Commands learned**
- pwd: print working directory (shows which folder I am in)
- ls: list what is in a folder
- ls -la ~: list everything in my home folder, including hidden files, with details
- cd: change directory (move into a folder)
- mkdir: make directory (create a folder)
- touch: create an empty file with the name I give it
- clear: wipe the terminal panel so it is easier to read (does not delete any files)

**What broke, and how I fixed it**
- Nothing broke.

**What I learned**
- A folder path is the full address of a folder, such as /Users/wlittman/projects. The ~ symbol is shorthand for my home folder.
- Next focus: connecting each short command to its full name, so the commands become second nature.

**In one sentence**
I can tell the machine what to do, rather than clicking through what the machine has set in place.

## Week 1, Session 2 (November 17, 2026)

**What I did**
- Turned a practice folder into a Git repository and made seven commits.
- Practiced the full loop: save, check, stage, commit.
- Viewed changes side by side in VS Code's Source Control panel.
- Fixed the message of my most recent commit with git commit --amend.

**What broke, and how I fixed it**
- Typed q at the normal prompt and got "command not found." Learned that q only exits Git's reading mode.
- Opened a read-only comparison view and could not edit it. Learned it shows the committed version, and closed the tab.

**What I learned**
- Staging marks a changed file to go into the next commit. Committing saves that snapshot permanently in the repository's history.
- The full loop: save the file, git status to check what changed, git add to stage it, git commit -m "message" to save the snapshot.
- Good commit messages start with an action word in the present tense ("Add," "Fix") and describe what the change does. Several of my practice messages did not, which taught me why it matters: a clear history is easier for me and others to read.
- git commit --amend replaces the most recent commit, but only before it has been pushed.
- The q key exits Git's reading mode (when I see : or END). At the normal prompt, it is not a command.

**In one sentence**
Git saves a dated snapshot of my work every time I commit, with a note saying what changed, so I can see the whole history and go back.

## Week 1, Session 3 (November 18, 2026)

**What I did**
- Installed the GitHub command-line tool (gh) and signed it in to my account.
- Created a portfolio folder and copied in four builds: the contract review playbook, the NDA evaluation rubric, the AI vendor scanner, and the weekly regulatory watch.
- Left out the HubSpot terms PDF, because it is HubSpot's document; the README will link to their public page instead.
- Exported the NDA rubric from Claude as Markdown and moved it into the portfolio.
- Added a .gitignore file so secret-key files and Mac system files are never published.
- Ran a safety check for secrets before publishing. Every match was a key name, code that reads keys from the environment, or the scanner's own detection logic. No actual keys.
- Made the first commit and published the portfolio as a public GitHub repository.

**What broke, and how I fixed it**
- Downloaded GitHub Copilot by mistake instead of the command-line tool. Recognized it, quit without signing in, and installed the correct tool from GitHub's official releases page.
- macOS blocked the installer as unverified. Confirmed it came from GitHub's official page, then allowed it in Privacy & Security.
- Mistyped a folder name (fernway-test instead of fernway-tests). Fixed it with the Up arrow and Tab completion.
- Copied a folder without -R, which only works for files. Added -R.
- The publish command failed on the --source option. Retyped it carefully as --source=. and it worked.

**What I learned**
- cp copies a file; cp -R copies a folder and everything inside it (recursive).
- rm deletes immediately, with no Trash, so I check the path before pressing Return.
- A trailing slash on a folder name can change what cp copies.
- The rubric said to keep test cases private, which conflicts with publishing it. I updated the note to explain the trade-off: public test cases can end up in AI training data, so scores on a published case are illustrative only.

**In one sentence**
Today I published a portfolio of my legal AI work from the command line, checking first that nothing private or belonging to someone else went public.

## Week 1, Session 4 (November 19, 2026)

**What I did**
- Created a branch (add-readmes) and wrote a README for each build in my portfolio.
- Pushed the branch to GitHub, opened a pull request, reviewed the changes, and merged it into main.
- Created a GitHub profile introduction using a repository named after my username (wlittman).
- Added a one-line bio to my GitHub profile and pinned my portfolio.

**What broke, and how I fixed it**
- In VS Code's Open Folder window, my README file was grayed out. Learned that the window only selects folders, and opened the folder itself.
- A commit page on GitHub showed my README as raw text. Learned that commit pages show the raw changes, while the normal file view formats the Markdown.
- Skipped the pull request review at first. Went back and reviewed the merged pull request's "Files changed" tab.
- Several files had been committed before I saved my edits, including .gitignore, which was empty in the first commit. Found them with git status, checked each with git diff, confirmed no .DS_Store files had been published, fixed a typo (.DS-Store instead of .DS_Store), and committed the saved versions.

**What I learned**
- A branch is not a folder. It is a separate line of history; Git swaps the files in the same folder to match the branch I am on.
- A pull request is a proposal to merge changes from a branch into main. It lets a team review a change before it is merged.
- Reviewing the "Files changed" tab is like reviewing a redline: every addition and deletion is marked, I review it before accepting it, and the history keeps a permanent record.
- origin is the standard name for a project's GitHub copy. The GitHub tool set it up for me when I created the repository.
- git push -u links a local branch to its GitHub twin, so later pushes and pulls know where to go.
- I can stage only some changes by naming specific files with git add, instead of staging everything with git add .
- Git only sees saved changes. Always save with ⌘S before committing, and watch for the dot on a file's tab.
- Run git status before every commit. It caught changes I did not know were there.

**In one sentence**
Today I learned to propose, review, and accept changes the way software teams do, and I gave my GitHub profile a professional introduction.

## Week 2, Session 1 (November 23, 2026)

- Learned the eight core Python ideas the agent is built from: variables, strings (text), lists, dictionaries, `if`, loops, functions and reading files. Also previewed APIs, tokens, JSON and schemas (a fixed, predictable format for answers).
- A virtual environment is a private toolbox of packages for one project. It differs from my sandbox, which is a scratch folder for my own practice files: a virtual environment keeps each project's tools separate, while the sandbox keeps my experiments separate.
- Checked my Python version and installed the current release.
- Created a separate repository for the Contract Intake Agent, apart from my portfolio.
- Created and saved `.gitignore` before the first commit, to keep `.env`, `.venv/`, `__pycache__/` and `.DS_Store` off GitHub. Confirmed with `cat .gitignore` and `git status`.
- Created and activated the virtual environment, and installed the Python extension for VS Code.
- Wrote my first program, `hello.py`, using variables and an f-string, then committed it and published the repository to GitHub.
- What broke: nothing unexpected. I broke `hello.py` on purpose by deleting a closing quotation mark, read the `SyntaxError: unterminated string literal` message, and fixed it.

**Questions**

1. A variable is a labeled box that holds a value, like a defined term in a contract. Unlike a defined term, its value can be changed later in the program.
2. The error message named the problem (an unterminated string literal, meaning text that was opened but never closed) and the line where it happened, so I knew what to fix.

## Week 2, Session 2 (November 24, 2026)

- Made a plain-text copy of the Project Falcon NDA with the Mac's `textutil` tool, so Python could read it.
- Built `nda_basics.py` in four parts, running and checking each part before adding the next:
  - Part A: read the NDA from a file and counted its words (2,334).
  - Part B: checked for five key terms using a list, a loop, and `if`/`else`.
  - Part C: stored the results in a dictionary, pairing each term with True or False.
  - Part D: packaged the check as a reusable function, `check_terms`, and confirmed it gives the same result as Part C.
- Added comments to `nda_basics.py` and `hello.py` explaining each section in my own words, then committed and pushed.
- What I learned about word matching:
  - False negative: the check reported "return or destroy" as not found, but the NDA has a Return and Destruction clause worded differently ("return to the Disclosing Party or destroy").
  - False positive: "term" was reported as found, but those letters appear inside many words ("terms," "determine," "terminate"), so the result proves little.
  - Word matching sees letters, not meaning. It cannot reliably find clauses, and it cannot judge whether a clause meets my playbook. That is why Session 4 uses Claude.

**Questions**

1. A list is an ordered collection of items in square brackets, such as `["confidential", "residuals"]`. A dictionary pairs labels with values in curly braces, such as `{"confidential": True}`, like a filled-in form.
2. Indentation shows which lines belong to the line above, such as the steps inside a loop or an `if`. Python requires it, so wrong indentation causes an error.
3. I predicted "return or destroy" would be found, because the NDA has a Return and Destruction clause. It was a false negative: the clause uses different wording, so the exact-phrase check missed it.

## Week 2, Session 3 (November 25, 2026)

- Set up a Claude Console account, added credits, and set a monthly spending limit before creating any key, so the most I can ever be charged is capped.
- Created an API key, stored it in `.env` on my Mac only, and confirmed with `git status` that Git ignores it.
- Installed two packages with `pip`: `anthropic` (to talk to Claude) and `python-dotenv` (to read `.env`). `pip` also installed 15 dependencies. Recorded everything in `requirements.txt`.
- Wrote `first_call.py`, which sends the Project Falcon NDA to Claude (`claude-haiku-5-5`) and prints a summary and the tokens used.
- What broke, and what I learned:
  - The key: I shared a screenshot that showed my API key. I deleted the key in the Console right away and created a new one with a 90-day expiry. Revoking first is what makes a leaked key useless.
  - `max_tokens`: with a cap of 500, Claude used the whole budget before writing anything, so no summary printed at all, with no error. Printing `stop_reason` showed `max_tokens`. Raising the cap to 2,000 fixed it (`end_turn`). A program can look like it worked and still give an incomplete answer.
  - Readability: Claude returned one long paragraph. The instruction controls the format, so asking for bullet points would change the layout.
- Read the summary as a lawyer: accurate on term, no-hire, portfolio-company bar, residuals, governing law and one-sided assignment, but it left out the Return and Destruction clause. That is fine for a business summary, not for a legal review.

**Questions**

1. An API is a set of rules for one program to ask another for something. In the restaurant comparison, my program is the customer, the API is the waiter carrying the order, and Anthropic's servers running Claude are the kitchen. The API key is like my account card: it proves who I am and who pays.
2. The key lives only in `.env`, which `.gitignore` keeps off GitHub. `load_dotenv()` reads `.env`, and the Anthropic package finds the key by its name, `ANTHROPIC_API_KEY`, so the key never appears in my code.
3. One NDA summary cost about a tenth of a cent (4,911 tokens in, 898 out, at $0.10 and $0.50 per million). Twenty would cost about two cents. Output tokens cost five times as much as input, so long answers drive the cost.

## Week 2, Session 4 (December 4–6, 2026)

- Built `review_nda.py`, which sends the Project Falcon NDA and my Fernway NDA playbook (`prompts/nda_playbook.txt`) to Claude with a schema, and saves a structured review to `outputs/falcon_review.json`. Each issue records the clause, what the NDA says, my playbook position, a severity, and whether a lawyer is needed.
- Kept the playbook in its own file, separate from the code, so I can improve the instructions without touching the program.
- What broke: twice, Claude hit the `max_tokens` cap, so the answer was cut off and Python could not read the incomplete JSON. Printing `stop_reason` showed `max_tokens`, so the cause was clear right away. Raised the cap to 16,000. The cap is a ceiling, not a charge: I pay only for the tokens used (about a quarter of a cent per review).
- Improvement loop: ran the review, judged it as a lawyer, tightened the playbook, and ran it again. Tightened rules for:
  - When a lawyer is needed: medium and high severity only.
  - Term: 3 years standard; up to 5 low; more than 5 and up to 7 medium; more than 7 reject. Trade secrets must stay protected as long as they remain trade secrets.
  - Return and destruction: a missing carve-out for backups and legal-hold copies is medium.
  - Limitation of liability and indemnity: a clear limit on liability for breach is medium; "no liability arising from use" language inside a no-warranty clause is low, with a suggested clarifying sentence.
- Findings: agreement type, term and governing law were correct. No substantive misses: I checked every playbook heading against the NDA, including the three the review did not mention (definition, compelled disclosure, injunctive relief). But the first runs had errors: the 7-year term was called acceptable instead of flagged, Return and Destruction was rated low, and Section 9.2 flipped between medium and low across runs. Each came from vague playbook wording, and tightening the wording fixed them.
- Section 9.2: the review flagged "no liability arising from use" language inside the No Warranty clause. I first read it as a standard reliance disclaimer, but the wording is ambiguous about breach, so I kept the flag at low severity with a suggested clarifying sentence.
- Used `git diff` to compare the review before and after a change, which worked only because I had committed the earlier version.

**Questions**

1. A schema is a description of the exact form an answer must take: its fields, their types, which are required, and which answers are allowed.
2. It guarantees the shape of the answer, not that the content is correct.
3. Section 9.2 surprised me most. The review flagged language I had read past. Reasonable lawyers could disagree on it, so I kept it as a low-severity flag rather than calling it a false alarm.

## Week 2, Flex Day (December 6, 2026)

- Python checkpoint: Go. I can explain every section of `review_nda.py`, make small changes, and work out most errors, sometimes with help.
- Self-check: answered all six questions without notes. Points I tightened:
  - A variable is the labeled box, and it holds some kind of value: a string, a number, a list, or a dictionary. So `terms` is a variable holding a list, and `party` is a variable holding a string.
  - Functions are not only the ones I define with `def` (such as `check_terms`). I also use built-in functions such as `print()` and `len()`, and functions from packages, such as `json.loads()` and `client.messages.create()`.
  - When describing a program, cover it from start to finish: setup (load the key, create the connection), the work, the check (`stop_reason`), and the result.
  - If a key leaks: revoke it first, replace it, check the usage page for unexpected charges, then fix the cause. The spending limit caps the damage meanwhile.
- Change control: updated the NDA positions in my Fernway profile to match `prompts/nda_playbook.txt`, then copied the updated profile into my portfolio and committed it with a message explaining why, so every copy of the rule matches.

## Week 3, Session 1 (December 7, 2026)

- Downloaded the ContractNLI dataset (607 real NDAs with annotated answers for 17 statements) and unpacked it into a `data` folder. Added `data/` to `.gitignore`, so the full dataset is never committed; I only need 20 NDAs.
- Wrote `explore.py` to read the dataset's JSON into a Python dictionary and list its 17 statements.
- Chose 5 statements that match my Fernway NDA playbook: no solicitation (my non-solicit position), permissible development of similar information (the independent development exclusion), return of confidential information and permissible post-agreement possession (my return or destroy position, including the backup carve-out), and inclusion of verbally conveyed information (my definition of confidential information).
- Wrote `build_test_set.py`. In one sentence: it finds the five statements in the dataset, copies the first 20 NDAs with the annotators' five answers into a list of dictionaries, saves it as `eval/test_set.json`, and shows how the answers are spread for each statement. Took the first 20 rather than choosing them, to avoid bias.
- Mix of answers: No solicitation is the most lopsided (19 of 20 NotMentioned), as I predicted. Return of confidential information is lopsided too (15 of 20 NotMentioned), likely because the statement says "upon termination" and many NDAs require return only on request.
- Checked who made the answer key: a computational linguistics researcher and two crowd workers, not lawyers. That makes my own spot-checks more important.
- Spot-checked one NDA on two statements and agreed with the annotators.
- Added a credit note for the dataset (`eval/SOURCE.md`, CC BY 4.0) and committed the test set.

**Questions**

1. An answer key is the correct answer for each example, decided in advance by people, here the ContractNLI annotators. Using one written by someone else keeps me from agreeing with the AI after I see its answers. But it can be wrong, especially since the annotators were not lawyers.
2. No solicitation had the most lopsided mix: 19 of 20 NDAs do not mention it. So a reviewer that always answered NotMentioned would score 95 percent on it without reading anything, and a high score there means little.
3. I agreed with the annotators on my one spot-check. That is a small sample, so I will keep checking when the reviewer and the key disagree.

## Week 3, Session 2 (December 8, 2026)

- Wrote version 1 of the evaluation instructions (`prompts/eval_prompt_v1.txt`), deliberately simple so later versions can be measured against it.
- Wrote `evaluate.py`. In plain English: for each of the 15 development NDAs, it sends my instructions, the five statements, and the NDA to Claude (Haiku) with a schema; checks that Claude finished (`stop_reason`); compares each answer with the annotators' answer; prints the overall and per-statement scores; and saves the run.
- Each run is saved under its own date and time (`eval/runs/2026-12-08_121148_dev.json`), so results are never overwritten. Last week, `review_nda.py` always saved to the same file name, so each run replaced the last.
- Plain Python handles everything mechanical (looping, comparing, counting, saving); Claude does only the reading.

**Baseline results (prompt v1, Haiku, 15 NDAs)**

- Overall: 54 of 75 correct (72%). I predicted just over 70%.
- By statement: Permissible development 14 of 15; No solicitation 13 of 15; Verbally conveyed information 11 of 15; Return of confidential information 8 of 15; Permissible post-agreement possession 8 of 15.
- I predicted return or destroy would be hardest because it seemed the most vague. The two return-related statements tied for lowest.
- Cost: 64,351 tokens in and 8,298 out, about 1 cent for 15 NDAs (about 70 cents per 1,000 NDAs).

**What the mistakes show**

- 18 of the 21 mistakes run one way: the annotators said NotMentioned, and Claude said the NDA addressed the statement. Claude reads more generously than the annotators. This may be over-reading by Claude or under-reading by the annotators; that is a real question for Session 3.
- That pattern explains the two lowest scores: the return-related statements are the ones the annotators most often marked NotMentioned.
- Only 2 mistakes went the other way (both NDA 21: Claude said NotMentioned where the key said Entailment), and 1 mixed up Contradiction and Entailment (NDA 5, verbally conveyed information).
- A high score on a lopsided statement can mislead: on No solicitation, a reviewer that never read the NDAs and always answered NotMentioned would score about 14 of 15. Claude scored 13 of 15, slightly worse than not reading at all. By contrast, 14 of 15 on Permissible development, an evenly split statement, is genuinely good.

**Questions**

1. My baseline accuracy was 72%. The hardest statements were the two about return or destruction, at 8 of 15 each.
2. Most mistakes were Claude finding support for a statement where the annotators found none: false positives, from reading more generously than the key.
3. The program saves each run under its own name so I can compare runs: two identical runs to measure consistency, version 1 against version 2, and one model against another. If each run replaced the last, there would be nothing to compare.

## Week 3, Session 3 (December 9, 2026)

**Consistency**

- Ran the baseline again with nothing changed. I guessed the score would differ, and it did: 72% the first time, 75% the second.
- Wrote `compare_runs.py` to compare two runs answer by answer: 6 of 75 answers changed between two identical runs. That is my noise level: a change smaller than about 6 answers could be luck.

**Studying the mistakes**

- Wrote `show_nda.py` to save one NDA's text to a file so I could read the actual clause. I never change the run files; they are a record.
- Kinds of mistakes, used to sort each disagreement between Claude and the answer key:
  - Kind A, Claude was wrong: the NDA is clear, and Claude misread it.
  - Kind B, the answer key is wrong or arguable: the annotators' answer does not match the NDA, or reasonable lawyers could disagree.
  - Kind C, the instructions were unclear: Claude's answer followed from a gap in my instructions; one more sentence of guidance would have fixed it. Only kind C can be fixed by improving the instructions.
- Studied three mistakes and sorted them in `eval/mistake_notes.md`:
  - NDA 4, Return (kind C): the NDA requires return on request, not upon termination. The instructions did not say how strictly to read the statement's conditions.
  - NDA 18, post-agreement possession (kind C): the NDA is silent on keeping copies, but Claude inferred from the duty to return that keeping copies was prohibited.
  - NDA 21, permissible development (kind B): the NDA has no exclusions or development language at all, so the answer key appears wrong and Claude was right.
- On NDA 21, the answer key looked wrong or questionable on 3 of its 5 statements. I did not change the key; I recorded it as a limit of the test set.

**Version 2 of the instructions**

- Copied version 1 to `prompts/eval_prompt_v2.txt` and added general rules from the kind C mistakes: support the statement as worded, including conditions such as "upon termination"; answer Contradiction only if the NDA expressly says the opposite; treat silence as NotMentioned rather than inferring the opposite. No rule names a specific NDA.

**Results**

- Development set (15 NDAs): 72% to 87% (65 of 75). The gain of 11 answers is well above the noise level of about 6.
  - Return: 8 to 15 of 15. Post-agreement possession: 8 to 15 of 15.
  - Trade-off: permissible development fell from 14 to 9 of 15. The stricter "clearly supports" wording likely made Claude stop treating an independently developed exclusion as support.
- Held-out set (5 NDAs I never examined): version 1 scored 68% (17 of 25); version 2 scored 88% (22 of 25).
  - Version 2 improved in the same places (Return 3 to 5; post-agreement possession 1 to 5) and slipped slightly in the same place (permissible development 5 to 4), so the rules appear to work on new NDAs rather than being tuned to the first 15.
  - 25 answers is a small sample, so this is supporting evidence, not proof.

**Questions**

1. 6 of 75 answers changed between two identical runs. That number matters because a change in score smaller than it could be chance; only a bigger change is evidence of real improvement.
2. Of the three mistakes I studied, two were kind C (the instructions were unclear) and one was kind B (the answer key was wrong). Kind A, Claude simply misreading a clear clause, did not appear in the three I studied.
3. Version 2 helped on the held-out NDAs: 68% to 88%, in the same places it helped on the development set. I am fairly confident the improvement is real, but the held-out set is small, and the rules cost some accuracy on permissible development, which a future version should address and test on new NDAs.

## Week 3, Session 4 (December 11–12, 2026)

- Ran the same evaluation (prompt version 2, the same 15 development NDAs) with a larger model, Claude Sonnet, and compared it with Haiku using `compare_runs.py`.
- Results: Haiku 87% (65 of 75); Sonnet 92% (69 of 75). Sonnet fixed permissible development (15 of 15, against Haiku's 9 of 15) but was no better elsewhere, and slightly worse on Return and No solicitation.
- Cost: Haiku about $0.012 for the run (about $0.81 per 1,000 NDAs); Sonnet about $0.146 (about $9.72 per 1,000 NDAs), about 12 times as much. Sonnet wrote far fewer output tokens, which is why it was not 20 times as much.
- Decision: Haiku. The 4-answer difference is below my noise level of about 6, Sonnet costs about 12 times as much, and Haiku's errors mostly cause over-flagging, which a lawyer quickly catches, while Sonnet missed a non-solicit on one NDA. I would rerun this test whenever a new model is released.
- Wrote `EVAL.md`: what I tested, the test set, results, consistency, what the mistakes taught me (kinds A, B and C, with examples), the model choice, limits, and next steps.
- Wrote `README.md`, the repository's first front page, describing what the Contract Intake Agent does and how it was built. GitHub displays `README.md` automatically.

**Questions**

1. I chose Haiku: Sonnet's lead is within the noise, it costs about 12 times as much, and with human review built in, Haiku's errors (mostly over-flagging) are the safer kind.
2. The most important limit is the answer key: it was made by trained annotators, not lawyers, and on one NDA it was wrong or questionable on 3 of 5 statements, so part of any score reflects errors in the key rather than in Claude.
3. For a General Counsel: before relying on an AI tool, you need to know how often it is right, where it goes wrong, and whether its mistakes are the safe kind or the risky kind. This evaluation answers those questions with numbers, and it can be rerun whenever the instructions or the model change.

## Week 3, Flex Day (December 13, 2026)

- Self-check: answered all eight questions without notes. Points I tightened:
  - This week's evaluation tested Claude against the answer key, not my playbook. My playbook only guided which five statements I chose.
  - An answer key must be written in advance by someone else; if I wrote it after seeing Claude's answers, I would be tempted to agree with them on close calls.
  - Give the numbers first: baseline 72%; version 2 87% (development) and 88% (held out).
  - One overall number can hide a weak statement: version 2's 87% hid permissible development falling to 9 of 15, because the return statements gained 14 answers while development lost 5.
  - On a lopsided statement, a high score means little: on No solicitation, always answering NotMentioned would score about 14 of 15, and Claude scored 13 of 15. The real test is the rare NDA that has a non-solicit.
  - Apply the noise level to my own results: version 2's gain (11 answers) is real; Sonnet's lead over Haiku (4 answers) is within the noise of about 6.
  - When describing a program, cover it from start to finish, including the report and the save.

**Roadmap: `evaluate.py` in one view**

| Section | In plain English | Key lines to spot | Why it exists |
|---|---|---|---|
| Setup (top) | Bring in the packages; load the key; create the connection to Claude | `import`, `load_dotenv()`, `client = anthropic.Anthropic()` | Nothing can reach Claude without the key and the connection |
| A. Settings | Choose the model, the prompt version, and which NDAs | `MODEL`, `PROMPT_FILE`, `SPLIT` | One place to change between runs |
| B. Load | Read the test set and the instructions; pick the 15 development or 5 held-out NDAs | `open("eval/test_set.json")`, `questions = ...`, `[:15]` or `[15:]` | Every run tests the same NDAs against the same answer key |
| C. Schema | Build the answer form: one field per statement, three allowed answers | `for name in questions:`, `"enum"` | Guarantees the shape of every answer, so it can be compared |
| D. Function | For one NDA: assemble the message, send it to Claude, check it finished, hand back the answers | `def ask_claude(...)`, `message = ... + ...`, `stop_reason` | Written once, used for every NDA |
| E. The test | For each NDA: ask Claude, then compare each answer with the annotators', keeping count and recording mistakes | `for nda in ndas:`, `if got == expected:`, `mistakes.append(...)` | This is where the scoring happens |
| F. Report | Print the overall score, the score for each statement, and the tokens used | `print(f"Overall: ...")` | Shows the result, and where it is weak |
| G. Save | Save everything to a file named with the date and time | `stamp = datetime.now()...`, `json.dump(run, ...)` | No run is ever overwritten, so runs can be compared |

- Week 3 synopsis:
  - I built an evaluation for my NDA reviewer. I tested it on 20 real NDAs against a published answer key, improved its instructions from 72% to 87% accuracy, and confirmed the gain on 5 NDAs I had held back. Along the way, I found that the answer key itself was wrong on some NDAs, which is why a lawyer's review belongs in any evaluation. I also compared two Claude models and showed that the more expensive one was not worth twelve times the cost for this task.

## Week 4, Session 1 (December 14, 2026)

- Created a Contract Intake folder in my Google Drive and uploaded the Falcon NDA (`falcon_nda.txt`).
- Added `credentials.json` and `token.json` to `.gitignore` before either file existed.
- In Google Cloud, set up a project, turned on the Drive API, and registered my program as a desktop app in testing mode, with myself as the only allowed user.
- Wrote `drive_tools.py`, which signs in to Google and lists everything in the intake folder, and `drive_check.py`, which tests that tool.
- On the first try, I approved read-only access in my browser, and the program found the NDA. On the second try, it reused the saved permission and skipped the browser step.

**Questions**

1. OAuth is a way for a program to read my Google Drive without ever having my password. After I approve access in my browser, Google gives the program a token, a kind of permission slip. A password would open everything in my account and cannot be limited. A token can be limited to read-only Drive access, and I can revoke it at any time.
2. The read-only scope lets the agent look at my files, but not change, delete, or share them. That is least privilege in practice.
3. `credentials.json` and `token.json` must never reach GitHub. The first holds my program's ID and a secret code, which identify the app to Google. The second holds the permission I granted. If it leaked, someone could read my entire Drive without signing in.

## Week 4, Session 2 (December 15, 2026)

- Added `read_contract` to `drive_tools.py`. It reads one file from the intake folder.
- Wrote `reviewer.py`, which turns my Week 2 NDA reviewer into a function, `review_nda_text`, that works on any NDA text. `review_nda.py` stays unchanged as the Week 2 record.
- Wrote `tools_check.py`, which ran the three tools by hand in the order the agent will use them. It listed the folder, read the Falcon NDA, and checked it against my playbook.
- The results matched my Week 2 output, including the low-severity Notices issue.
- Added an instruction so issues are listed in the order the clauses appear in the NDA.

**Limit**

- `read_contract` handles only Google Docs and plain text files. Word and PDF files, which make up most real contracts, come back as unreadable and go to a lawyer.
- I kept the scope narrow to focus on the agent design. Adding Word and PDF is the first improvement I would make.

**Questions**

1. Testing each tool by hand proves each piece works on its own. When the agent runs, Claude chooses the steps, so if something breaks, I will know the problem is in the agent and not in a tool.
2. When `read_contract` gets a file it cannot open, such as a Word file or a PDF, it returns None instead of guessing. The agent then sends that document to a lawyer. That is safer because a contracts manager should never approve a document the system was unable to read.
3. In Week 2, the reviewer was a script that handled one fixed file and saved one fixed output. Now it is a function that takes any NDA text and hands back the review. It no longer prints or saves anything, so whatever calls it decides what to do with the result.

## Week 4, Session 3 (December 16, 2026)

- Wrote `agent.py`, the Contract Intake Agent itself. I give it one instruction, to process the intake folder, and Claude decides the steps.
- It listed the folder, read the Falcon NDA, reviewed it against my playbook, and recorded a routing decision in the audit log (`outputs/intake_log.jsonl`).
- Claude took the steps in the order I predicted. That order came from the instructions I wrote in Section B, not from code.
- The review is a separate Claude call, and it is the only one that sees my playbook.

**Result**

- Final routing: needs_lawyer, decided by Rule 3 (at least one issue needs a lawyer).
- Claude recommended the same thing, so no rule overrode it.
- Claude's reasons led with the two high-severity issues, residuals (Section 7) and the bar on dealing with Portfolio Companies (Section 9.4). I chose to keep high-severity issues first in the reasons.

**Questions**

1. The agent loop is a cycle. Claude reads its instructions and the tool menu, then asks for one tool. My code runs that tool and sends the result back. Claude reads the result and asks for the next tool, until every document has a recorded decision. The loop ends when Claude says it is done or after 30 steps, a guardrail so it cannot run forever.
2. Instructions guide Claude, but they are not a guarantee. Claude could misread a review, skip a step, label a document wrongly, or be tricked by text inside a contract. My code applies three rules after Claude recommends, using the saved review's true/false flags rather than Claude's words. If any rule applies, the document goes to a lawyer, whatever Claude said.
3. For each document, the audit log records the time, the file, the document type, Claude's recommendation, the final routing, whether a rule overrode Claude, which rule applied, and the reasons. Each decision is added as a new line, and earlier lines are never rewritten. A legal team needs this because an automated decision must be explainable later. If anyone asks why a contract was routed a certain way, the answer is written down.

**How the logic works**

![How the Contract Intake Agent routes a document](images/week4-agent-logic.png)

## Week 4, Session 4 (December 17, 2026)

- Added four test documents to my Contract Intake folder, alongside the Falcon NDA: a clean NDA written to match my playbook (`clean_nda.txt`), a real NDA from ContractNLI (`contractnli_nda_4.txt`), a consulting agreement with a confidentiality clause (`consulting_agreement.txt`), and a Word file the agent cannot read (`test-nda-project-falcon.docx`).
- Ran the agent once on all five documents and checked each routing decision against my own expectation.
- Updated `README.md` with the agent, a Guardrails section, and a credit for ContractNLI (CC BY 4.0).

**Results**

- Five documents, five decisions. Every routing matched my expectation, and no rule overrode Claude.
- The Falcon NDA and ContractNLI NDA 4 went to a lawyer because at least one issue needed one.
- The clean NDA went to the contracts manager. The review found no issues, so there was no over-flagging.
- The consulting agreement went to a lawyer under Rule 1. The agent recognized that its confidentiality clause did not make it an NDA.
- The Word file went to a lawyer under Rule 1 because it could not be read.
- The audit log also holds the Falcon run from Session 3. The log is append-only, so earlier runs stay on record.

**Gaps I found**

- Rule 1 says "not a readable NDA" for both a readable non-NDA and an unreadable file. It should name the two cases separately.
- For ContractNLI NDA 4, the reasons listed a medium issue before the high-severity one (an indefinite term). High-severity issues should come first.
- The agent reads only Google Docs and plain text.

**Questions**

1. No routing surprised me. The closest was the consulting agreement. The decision was right, but the rule's wording ("not a readable NDA") did not fit a document that was readable and simply not an NDA.
2. No rule overrode Claude. Claude got all five right on its own, so the rules never had to act. That shows the instructions work, but it does not test the rules. Five documents is a small sample, and a real test would include cases designed to make Claude slip.
3. The first thing I would change is support for Word and PDF files, since most real contracts arrive in those formats. Before a legal team relied on it, I would also test it on many more NDAs and have a lawyer spot-check its decisions.

## Week 4, Flex Day (December 18, 2026)

**Summary**

This week I turned my NDA reviewer into an intake agent. It reads new contracts from a Google Drive folder with read-only access, decides what each one is, reviews the NDAs against my playbook, and routes each one to a contracts manager or a lawyer. The routing rules are enforced in code rather than left to the model, and every decision goes into an audit log. I tested it on five documents chosen to exercise every path, including one that is not an NDA and one it cannot read.

**Questions**

1. A fixed program follows steps my code sets. An agent is given a goal and tools and decides its own next step. My agent is told only to process the folder, and Claude decides to list, read, classify, review, and record.
2. My program sends Claude the instructions, the tool menu, and the conversation so far. Claude names a tool and its inputs, my code runs it and sends back the result, and this repeats until Claude says it is done or the 30-step limit is reached. Claude never touches Drive itself.
3. OAuth lets a program get permission without my password. I approve in the browser, and Google gives the program a token. A password would open everything and cannot be limited. The read-only scope lets the agent see files but not change, delete, or share them.
4. `.env`, `credentials.json`, and `token.json`. They hold my API key, my program's identity, and the permission I granted. All three are in `.gitignore`, and I check `git status` before every commit.
5. Instructions are followed well but not guaranteed. My code applies three rules to the saved review's flags, whatever Claude recommends. In my test, Rule 1 caught the consulting agreement and the unreadable Word file, and Rule 3 caught both flawed NDAs.
6. For each document, the time, the document type, Claude's recommendation, the final routing, the rule applied, whether it overrode Claude, and the reasons. It makes each automated decision explainable, and appending keeps the record complete.
7. RAG means retrieving the relevant documents first and then having the model answer from them. In my agent, retrieval is finding the contracts in Drive and reading them before review. Larger systems search big collections, such as a clause library, by meaning.
8. Yes, for first-pass intake under human review, because it only recommends, its rules are in code, and it logs everything. First I would add Word and PDF support, then test it on many more NDAs.

**How this week maps to the AI Legal Engineer skills**

| Skill | What I can point to |
| --- | --- |
| Multi-step agentic workflows | `agent.py`, where Claude chooses the steps through tool use |
| Workflow automation | Intake from Drive to a routing decision, with no copying and pasting |
| Human review checkpoints and guardrails | Routing rules in code, a step limit, "recommend only," and the audit log |
| Working with IT and InfoSec | OAuth with a read-only scope, with credentials kept out of Git |
| RAG concepts | Retrieval in the agent (finding and reading documents before review), and how larger RAG systems extend it |

**How the parts fit together**

| Part | What it is | Where it runs | What it does |
| --- | --- | --- | --- |
| My program | My Python files (`agent.py`, `drive_tools.py`, `reviewer.py`) | My Mac | Runs the tools, reads Drive, enforces the routing rules, writes the audit log |
| The agent | My program and Claude working together in a loop | My Mac and Anthropic | Takes one goal and decides its own steps |
| Anthropic | The company that makes and runs Claude | Its servers | Answers my program's requests through the API and bills for tokens |
| Claude (agent) | The Claude conversation in `agent.py` | Anthropic | Chooses each next step and recommends a routing; never sees my playbook |
| Claude (reviewer) | A separate Claude call from `reviewer.py` | Anthropic | Checks one NDA against my playbook and sets the `needs_lawyer` flags |

**Key takeaway**

- There are two Claude calls. One reviews the NDA with my playbook, and the other runs the agent and never sees the playbook.
- My code has no understanding of contracts. It applies a fixed rule to the review's flags, so Claude's mistakes cannot reach a contracts manager.
