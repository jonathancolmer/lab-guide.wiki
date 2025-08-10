# Writing Clean, Replicable, and Efficient Code

## Why Code Matters
A couple of decades ago, empirical research required expensive, underpowered computers and large teams. Today, powerful machines, accessible data, and excellent software tools lets you replicate most classical papers in an afternoon.

Almost all modern economics research involves **coding**: writing clear, unambiguous instructions for a computer. Like "a mischievous genie" (Arthur Turrell), a computer will interpret instructions literally. If your instructions are even slightly ambiguous your work will lead to errors. Get the instructions right though and you can unlock powerful results.

Your code is not just a means to an end. It is part of your research output and as much an end as the paper itself.

Think of yourself as writing **recipes** (scripts, folder structures, documentation) that others can follow to create excellent **meals** (high-quality research papers). An excellent RA is a great recipe writer not a great chef. Good recipes help future collaborators —- and your future self —- reproduce and build on the work.

https://www.youtube.com/watch?v=XWe4iohhmIw
---

## General Principles

For collaborative or long-term projects, **consistency is key**:
- Organize files in a logical, documented structure.
- Agree on naming conventions and stick to them.
- Write code that is **runnable** (works out of the box) and **readable** (easy to follow).

Short-lived personal projects can be less formal, but good habits pay off.

---

## What Makes Code Clean and Reproducible
- Organized file and folder structures.
- Consistent formatting and style.
- Descriptive names for files, variables, and functions.
- Minimal repetition (“DRY”: Don’t Repeat Yourself).
- Clear logical flow: one main task per script or function.
- Modular structure: distinct components with clear inputs and outputs.

## Feelings to Avoid

<img width="1085" height="1043" alt="xkcd_1" src="https://github.com/user-attachments/assets/59f85a89-989d-4f0c-aaea-30b637cfd835" />

<img width="1506" height="539" alt="xkcd_2" src="https://github.com/user-attachments/assets/75ce9899-a2db-494c-a381-5b9fcd366f81" />

---

## Folder and File Structure
A typical project might include:
- **code/**: split into modules (e.g., `tidy`, `clean`, `map`) with numbered scripts (`01_`, `02_`…) to indicate execution order.
- A **README.md** at each level explaining what to run, in what order, and what each script does.
- A **master script** to run the full workflow in sequence.
- Optional: a **global paths script** to define all file paths in one place.

Within scripts:
- Start with a **preamble**: file name, author, purpose, date updated, inputs, and outputs.
- Load inputs at the top, save outputs at the end.
- Keep scripts short enough to follow but long enough to do the job — if it’s 1,000+ lines, reconsider structure.

---

## Style and Formatting
Readable code is easier to debug, share, and maintain:
- Keep lines to ~80 characters.
- Use indentation for nested logic.
- Add whitespace and blank lines to separate sections.
- Use descriptive variable names that make sense in context.
- Pick a naming convention (e.g., `lowerCamelCase` or `underscore_separated`) and apply it consistently.

---

## Common Pitfalls to Avoid
- Reinstalling packages repeatedly or with inconsistent versions.
- Confusing IDs or allowing duplicates in keys.
- Setting random seeds inside loops.
- Copy-paste errors.
- Dropping observations without noticing.
- Recreating the same dataset in multiple places — create once upstream and reuse downstream.

---

## Reproducibility Checklist
- Automate everything with scripts — avoid manual steps.
- Document your workflow in READMEs and comments.
- Use version control (Git).
- Use package managers or virtual environments for reproducible dependencies.
- Make projects “one-click” runnable from the master script.

---

## Efficiency Guidelines
Focus on correctness first. Only optimize when needed:
- Avoid loops if vectorization is possible.
- Preallocate memory.
- Skip redundant computations.
- Don’t over-engineer — “fast enough” is often fine.

---

## Habits for Sustainable Coding
- Commit early and often, with informative messages.
- Write for your future self and collaborators — lower the “switching cost” to pick up the work later.
- Keep code modular and testable.
- Always maintain a detailed README or changelog.
- Read other people’s code and seek feedback.
- Use tools (including AI) for suggestions, but review all generated code carefully.

---

## Final Advice
Code is part of your intellectual contribution. Treat it with the same care as your writing.  
Good code is a tool that others — and you — will rely on long after the project ends.