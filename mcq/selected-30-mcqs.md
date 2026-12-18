
- Module 1: Introduction to Prompt Engineering  (8)
- Module 2: Fundamentals of Prompt Engineering  (14)
- Module 6: Advanced Prompting Techniques       (5)
- Module 7: AI Agents and Automation            (3)
            -----------------------------------------
            Total                               (30)
            -----------------------------------------


## Section 1: Foundations

Q1. What is prompt engineering?
A. Training an AI model from scratch
B. Crafting prompts to get better AI outputs
C. Managing GPUs for AI systems
D. Building backend APIs for chatbots
✅ Answer: B

Q2. Which characteristic most strongly improves prompt quality?
A. Using very long prompts
B. Adding unnecessary details
C. Clarity and specificity
D. Avoiding structure
✅ Answer: C

Q3. What is the main purpose of context in a prompt?
A. To increase response randomness
B. To give background that helps the AI understand the task
C. To reduce output length
D. To control the model version
✅ Answer: B

Q4. What is the value of iteration in prompt engineering?
A. Prompts should be reused without change
B. Good prompts are refined based on the output received
C. Prompt changes reduce AI accuracy
D. Iteration is only needed for creative writing
✅ Answer: B

Q5. Which prompt is the strongest?
A. "Test the app."
B. "Create 5 positive and 5 negative test cases for a login page with email and password fields. Format the output as a table."
C. "Write some tests."
D. "Explain software."
✅ Answer: B

Q6. What usually happens when a prompt is unclear?
A. The AI becomes more accurate
B. The AI ignores the request
C. The output may be generic or incorrect
D. The model stops responding
✅ Answer: C

Q7. Which statement best describes an LLM?
A. It is designed to understand and generate human language
B. It only executes scripts and workflows
C. It stores files and databases
D. It is a browser automation tool
✅ Answer: A


Q8. What is a defining characteristic of an AI agent?
A. It only answers one question at a time
B. It can plan and take actions to achieve a goal
C. It cannot use external tools
D. It only works as a rules engine
✅ Answer: B

## Section 2: Prompt Structure and Settings

Q9. What does the acronym RCTFC stand for?
A. Role, Context, Task, Format, Constraints
B. Reason, Code, Template, Function, Check
C. Response, Content, Token, File, Cost
D. Rule, Context, Tone, Feature, Category
✅ Answer: A

Q10. In the RCTFC framework, what is the purpose of the Role component?
A. To define token limits
B. To set the expertise and perspective of the AI
C. To choose the model version
D. To shorten the response
✅ Answer: B

Q11. Which component provides the background information the AI needs?
A. Task
B. Format
C. Context
D. Constraints
✅ Answer: C

Q12. What does the Task component define?
A. The output layout
B. The AI's personality only
C. What the AI should do
D. The API endpoint
✅ Answer: C

Q13. What is the main purpose of the Format component?
A. To make the response shorter
B. To define how the output should be structured
C. To increase creativity
D. To reduce cost
✅ Answer: B

Q14. Which example best represents Constraints?
A. "Act as a Senior QA Engineer"
B. "The app uses React and Node.js"
C. "Generate test cases"
D. "Use Python, include only positive and negative cases, and keep the answer under 300 words"
✅ Answer: D

Q15. What does temperature primarily control?
A. Response length
B. Randomness and creativity of the output
C. Number of examples in the prompt
D. Network speed
✅ Answer: B

Q16. Which task is best suited to a low temperature setting (0.1-0.3)?
A. Brainstorming unusual product names
B. Writing a creative story
C. Generating consistent automation code
D. Exploring alternative design ideas
✅ Answer: C

Q17. What does max_tokens control?
A. The structure of the response
B. The length of the response
C. The level of expertise
D. The temperature range
✅ Answer: B

Q18. According to the module, what is the main rule when using `temperature` and `top_p`?
A. Always set both as high as possible
B. Use both together for better creativity
C. Use either temperature or top_p, not both as main controls
D. Never use either one
✅ Answer: C

---

## Section 3: Prompting Best Practices

Q19. Which of the following is one of the "10 Commandments" of prompt engineering?
A. Avoid all examples
B. Always verify output
C. Use only short prompts
D. Never define output format
✅ Answer: B

Q20. Which best practice is especially useful for complex tasks?
A. Remove all constraints
B. Break the task into smaller steps
C. Ask for maximum creativity only
D. Avoid examples
✅ Answer: B

Q21. Why does the module recommend including examples in prompts?
A. Examples reduce the need for task definition
B. Examples help guide the AI toward the expected pattern or format
C. Examples always shorten the response
D. Examples replace context
✅ Answer: B

Q22. Which practice helps build long-term consistency across repeated tasks?
A. Changing the format every time
B. Maintaining a prompt library
C. Avoiding documentation
D. Using vague prompts
✅ Answer: B

---

## Section 4: Advanced Prompting Techniques

Q23. What is the main purpose of Chain-of-Thought prompting?
A. To reduce response length only
B. To guide the AI through intermediate reasoning steps
C. To remove the need for context
D. To maximize randomness
✅ Answer: B

Q24. Which phrase is highlighted in the module as a simple Zero-Shot CoT trigger?
A. "Answer in one line"
B. "Let's think step by step"
C. "Use high creativity"
D. "No explanation needed"
✅ Answer: B

Q25. What does few-shot learning mean?
A. Asking the AI to guess the format
B. Providing a few examples before asking for the real output
C. Limiting the answer to a few words
D. Using multiple AI models at once
✅ Answer: B

Q26. What is the purpose of role-based prompting?
A. To set API limits
B. To assign expertise, perspective, and communication style to the AI
C. To remove the need for a task
D. To shorten the output automatically
✅ Answer: B

Q27. Why does context management matter in long AI conversations?
A. It guarantees real-time knowledge
B. It helps preserve continuity and accuracy across longer tasks
C. It increases temperature automatically
D. It replaces summarization
✅ Answer: B

---

## Section 5: AI Agents and Automation

Q28. Which type of AI agent is best suited for generating page objects, utilities, and automation framework code?
A. Code generation agent
B. Test execution agent
C. Bug analysis agent
D. Memory agent
✅ Answer: A

Q29. Which type of AI agent would most likely re-run flaky tests and collect screenshots for failures?
A. Code generation agent
B. Test execution agent
C. Bug analysis agent
D. Design-only agent
✅ Answer: B

Q30. Why are AI agents valuable in testing workflows?
A. They remove the need for requirements entirely
B. They can automate planning, execution, analysis, and reporting across multiple steps
C. They only generate documentation
D. They work without any prompts or goals
✅ Answer: B
