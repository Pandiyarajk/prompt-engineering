# MCQ Assessment – Module 6: Advanced Prompting Techniques

## Section 1: Chain-of-Thought Prompting

Q1. What is the main purpose of Chain-of-Thought prompting?
A. To reduce response length only
B. To guide the AI through intermediate reasoning steps
C. To remove the need for context
D. To maximize randomness
✅ Answer: B
📌 Concept: Chain-of-Thought improves reasoning by breaking problems into steps.

Q2. Which phrase is highlighted in the module as a simple Zero-Shot CoT trigger?
A. "Answer in one line"
B. "Let's think step by step"
C. "Use high creativity"
D. "No explanation needed"
✅ Answer: B

Q3. What is the difference between Zero-Shot CoT and Structured CoT?
A. Zero-Shot uses examples, Structured CoT does not
B. Zero-Shot adds a reasoning cue, while Structured CoT gives explicit steps to follow
C. Zero-Shot is only for code, Structured CoT is only for testing
D. There is no difference
✅ Answer: B

Q4. Which of the following is a benefit of Chain-of-Thought mentioned in the module?
A. Smaller context window
B. Better transparency into how the answer was reached
C. Less need for clear instructions
D. Guaranteed correctness
✅ Answer: B

## Section 2: Few-Shot Learning

Q5. What does few-shot learning mean?
A. Asking the AI to guess the format
B. Providing a few examples before asking for the real output
C. Limiting the answer to a few words
D. Using multiple AI models at once
✅ Answer: B

Q6. According to the lesson, how many examples are typically effective for few-shot learning?
A. 0
B. 1
C. 2-5
D. 20+
✅ Answer: C

Q7. What is one major benefit of few-shot prompting?
A. It removes the need for format instructions
B. It improves consistency by showing the exact pattern to follow
C. It reduces the need for context in all cases
D. It always makes prompts shorter
✅ Answer: B

Q8. When should few-shot prompting be preferred over zero-shot prompting?
A. When the task requires a specific pattern or output style
B. When no examples are available
C. When you want the AI to ignore format
D. Only for image generation
✅ Answer: A

## Section 3: Role-Based Prompting

Q9. What is the purpose of role-based prompting?
A. To set API limits
B. To assign expertise, perspective, and communication style to the AI
C. To remove the need for a task
D. To shorten the output automatically
✅ Answer: B

Q10. Which prompt best demonstrates role-based prompting?
A. "Explain APIs."
B. "You are a Senior QA Engineer with 10 years of experience in web testing. Review this test plan."
C. "Make this better."
D. "Give a response."
✅ Answer: B

Q11. Which of the following is a best practice for role-based prompting?
A. Be vague about the role
B. Use unrelated roles for variety
C. Define the role clearly and include relevant expertise
D. Avoid mentioning the domain
✅ Answer: C

Q12. What is a valid advanced role-based technique from the module?
A. Combining roles for complex tasks
B. Removing context entirely
C. Using only generic titles like "expert"
D. Avoiding specific considerations
✅ Answer: A

## Section 4: Context Management

Q13. Why does context management matter in long AI conversations?
A. It guarantees real-time knowledge
B. It helps preserve continuity and accuracy across longer tasks
C. It increases temperature automatically
D. It replaces summarization
✅ Answer: B

Q14. Which strategy is recommended for managing long conversations?
A. Repeating the full conversation every time
B. Summarizing key information periodically
C. Avoiding any project context
D. Using random examples to refresh memory
✅ Answer: B

Q15. What is a "context document" in the module?
A. A log of hardware settings
B. A reusable summary of project details and current task
C. A list of model prices
D. A replacement for prompts
✅ Answer: B

Q16. Which is an example of modular conversations?
A. Using one chat for every topic and every project forever
B. Splitting a big task into separate conversations like strategy, test cases, and automation
C. Removing context after each message
D. Asking unrelated questions in the same thread
✅ Answer: B

Q17. What is the best approach when context is missing or overloaded?
A. Continue without clarifying anything
B. Provide a concise summary of the critical details and continue
C. Restart the entire project from scratch every time
D. Avoid mentioning the current task
✅ Answer: B

Q18. Which combination best reflects advanced prompting for complex work?
A. Short prompts only
B. High temperature only
C. Relevant context, examples, role, and step-by-step reasoning
D. Removing constraints and format
✅ Answer: C