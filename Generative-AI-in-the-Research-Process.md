# What is AI? 
1. **Rules-Based AI:** Systems that follow explicitly programmed instructions and logical “if–then” rules crafted by experts. Because these are hardcoded, they are fast, reliable, and transparent — but also inflexible and unable to adapt beyond their predefined logic.

2. **Predictive AI:**  Analyzes historical data using statistical and machine-learning techniques to uncover patterns and forecast future outcomes. Trained on labeled datasets, they learn relationships between inputs and outputs, making them invaluable for tasks like demand forecasting, risk assessment, and anomaly detection.

3. **Generative AI:** What most people think of when they hear “AI.” It uses complex neural networks to learn patterns from massive datasets and then creates text, images, or code based on those learned patterns.

# A Philosophy for Working with AI

To get the most out of AI, adopt an **augmentation mindset**—treat the system as a partner in your research rather than a shortcut to avoid thinking. Key principles include:

- **Treat AI as your research assistant**  
  Think of the model as a junior RA who can scaffold plans, draft text, crunch data, and suggest ideas. You guide its work, check its reasoning, and integrate its output into your own thinking.

- **Don’t outsource judgment**  
  AI can expose gaps in your reasoning or surface new angles, but you remain responsible for the conclusions. Always critically evaluate every suggestion, fact, or code snippet it produces.

- **Collaborate, don’t compete**  
  Ask follow-up questions, refine prompts, and push the model to explain its reasoning. The goal is to leverage “the best available AI” **and** “the best available human” in tandem—choosing whichever is most capable for each subtask.

- **Prompting is thinking**  
  Crafting clear, specific prompts forces you to articulate exactly what you want. That clarity both improves AI output and sharpens your own understanding of the problem.

- **Question everything**  
  Treat AI-generated content as provisional. Verify facts, test code, and probe assumptions—just as you would with any research assistant or source.

- **Document the process**  
  Record your prompts, iterations, and manual edits. Transparency ensures reproducibility and helps teammates understand how AI contributed to the final work.

- **Train it, then check it**  
  Provide examples and feedback to guide the model’s behavior. But always verify that it hasn’t “hallucinated,” overlooked nuance, or introduced bias.

By combining AI’s pattern-recognition and automation strengths with human judgment, context, and ethics, you’ll produce work that is more accurate, creative, and responsible than either could achieve alone.  

# AI Use in Practice
## AI-Augmented RA Task Pipeline  
Research assistants can work with AI through a structured, iterative workflow:

1. **Plan the Task:**  
   Clarify the goal, break it into modular sub-tasks, and confirm the plan with your PI. Writing a clear initial prompt ensures AI “understands” your objectives before you begin.

2. **Generate Initial AI Output:**  
   Use AI to scaffold your work—generate outlines, draft code snippets, or sketch an analysis plan. Quickly assess whether the AI’s approach aligns with your expectations.

3. **Execute:**  
   Collaborate with the AI to carry out each sub-task—whether that’s writing a literature summary, debugging code, or building a model.

4. **Review & Critically Assess:**  
   Evaluate the AI’s output for accuracy, completeness, and relevance. Identify any gaps or errors and note where you need deeper checks or domain expertise.

5. **Iterate & Refine:**  
   Provide targeted feedback and revised prompts to the AI. Repeat multiple rounds of prompting and correction to progressively improve the quality of the result.

6. **Finalize & Document:**  
   Integrate the AI-generated work into your write-up or codebase. **Document your prompts, the AI’s role, and any manual edits you made so that your process remains transparent and reproducible.**

---

## AI Models and their Best Uses

### ChatGPT
A versatile generative LLM that excels at drafting prose, summarizing literature, and explaining code. Always review its outputs for factual accuracy and refine prompts iteratively.

_Recommended for:_ Coding questions -- ranked highest for qualitative coding assistance.

_Key benefits:_ Contextual awareness across long discussions or documents, fast iteration on drafts and explanations  

---

### Gemini Flash (Pro)
Google’s general‐purpose assistant, capable of handling natural‐language queries, creative text generation, data extraction, and code generation.

_Recommended for:_  LaTeX / Overleaf support.

_Key benefits:_  Free for students, seamless integration with Google ecosystem.  

---

### Claude
An LLM tuned for safety and clarity. Great for exploratory research discussions, ethical reasoning, and long‐form brainstorming.

_Recommended for:_ Debugging and explaining Stata code.

_Key benefits:_ Free daily usage without subscription, strong guardrails against biased or unsafe content.  

---
### Copilot Pro
An IDE‐integrated assistant that suggests code completions and snippets in real time as you type.

_Recommended for:_ Any technical language supported in VS Code. 

_Key benefits:_  Reduces boilerplate, seamless debugging, autofills code as it is written.

---

### NotebookLM
A research‐focused generative AI optimized for ingesting PDFs and notebook files to produce summaries and cross‐document insights.

_Recommended for:_  Summarizing long texts and slide decks.

_Key benefits:_  Pairs well with Gemini for multi‐tool workflows, tight PDF and note‐taking integration, generates podcasts based on content (good for studying!).  

---
## Example Use Cases
### Summarizing Literature

- **Purpose:** Quickly get a first‐pass synthesis of long papers or articles.

- **Example Prompt:**  
  > “Summarize the core ideas of this paper in 5 bullet points.”

- **Best Practices:**  
  1. **Validate:** Skim the original document to confirm the bullets capture the main logic, key concepts, and any important nuance.  
  2. **Follow up:** If something seems unclear or missing, ask targeted questions like “Can you expand on the methodology?” or “What assumptions underpin their conclusions?”

---

### Coding Help

- **Purpose:** Use AI to understand, document, or generate code, while still owning the final solution.

- **Example Prompts:**  
  1. “What does this code do?”  
  2. “Please add comments explaining each step.”  
  3. “I am working with data that has the following structure...can you write Stata/R/python code to do X?”  

- **Best Practices:**  
  1. **Define your goal:** Clearly state your starting point and desired outcome before you prompt.  
  2. **Validate:** Don’t copy-paste blindly; read, test, and step through the generated code.  
  3. **Iterate:** If the first response isn’t quite right, refine your prompt—e.g. “Can you optimize this for large datasets?” or “Can you add error handling?”  
