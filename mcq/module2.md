# MCQ Assessment – Module 2: Fundamentals of Prompt Engineering

## Section 1: Basic Prompt Structure (RCTFC)

Q1. What does the acronym RCTFC stand for?
A. Role, Context, Task, Format, Constraints
B. Reason, Code, Template, Function, Check
C. Response, Content, Token, File, Cost
D. Rule, Context, Tone, Feature, Category
✅ Answer: A

Q2. In the RCTFC framework, what is the purpose of the Role component?
A. To define token limits
B. To set the expertise and perspective of the AI
C. To choose the model version
D. To shorten the response
✅ Answer: B

Q3. Which component provides the background information the AI needs?
A. Task
B. Format
C. Context
D. Constraints
✅ Answer: C

Q4. What does the Task component define?
A. The output layout
B. The AI's personality only
C. What the AI should do
D. The API endpoint
✅ Answer: C

Q5. What is the main purpose of the Format component?
A. To make the response shorter
B. To define how the output should be structured
C. To increase creativity
D. To reduce cost
✅ Answer: B

Q6. Which example best represents Constraints?
A. "Act as a Senior QA Engineer"
B. "The app uses React and Node.js"
C. "Generate test cases"
D. "Use Python, include only positive and negative cases, and keep the answer under 300 words"
✅ Answer: D

Q7. Which prompt element is missing here: "Act as a Playwright expert. Create login tests in a markdown table."?
A. Context
B. Role
C. Format
D. Task
✅ Answer: A

## Section 2: Parameters and Settings

Q8. What does temperature primarily control?
A. Response length
B. Randomness and creativity of the output
C. Number of examples in the prompt
D. Network speed
✅ Answer: B

Q9. Which task is best suited to a low temperature setting (0.1-0.3)?
A. Brainstorming unusual product names
B. Writing a creative story
C. Generating consistent automation code
D. Exploring alternative design ideas
✅ Answer: C

Q10. What is the typical effect of a high temperature setting?
A. More predictable outputs
B. More random and varied outputs
C. Smaller context window
D. Fewer tokens used
✅ Answer: B

Q11. What does max_tokens control?
A. The structure of the response
B. The length of the response
C. The level of expertise
D. The temperature range
✅ Answer: B

Q12. According to the module, what is the main rule when using `temperature` and `top_p`?
A. Always set both as high as possible
B. Use both together for better creativity
C. Use either temperature or top_p, not both as main controls
D. Never use either one
✅ Answer: C

Q13. What does a stop sequence help with?
A. Setting the AI role
B. Stopping the response at a specified point
C. Increasing context size
D. Improving factual accuracy
✅ Answer: B

## Section 3: Best Practices

Q14. Which of the following is one of the "10 Commandments" of prompt engineering?
A. Avoid all examples
B. Always verify output
C. Use only short prompts
D. Never define output format
✅ Answer: B

Q15. Which best practice is especially useful for complex tasks?
A. Remove all constraints
B. Break the task into smaller steps
C. Ask for maximum creativity only
D. Avoid examples
✅ Answer: B

Q16. Why does the module recommend including examples in prompts?
A. Examples reduce the need for task definition
B. Examples help guide the AI toward the expected pattern or format
C. Examples always shorten the response
D. Examples replace context
✅ Answer: B

Q17. What is a strong example of specifying output format?
A. "Write something helpful"
B. "Answer however you want"
C. "Format the answer as a markdown table with columns: ID, Description, Steps, Expected Result"
D. "Keep it interesting"
✅ Answer: C

Q18. Why are constraints useful in prompts?
A. They guide the output within required limits
B. They eliminate the need for task definition
C. They make the AI more random
D. They are only useful for creative writing
✅ Answer: A

Q19. Which practice helps build long-term consistency across repeated tasks?
A. Changing the format every time
B. Maintaining a prompt library
C. Avoiding documentation
D. Using vague prompts
✅ Answer: B

Q20. Which prompt best reflects the module's best-practice guidance?
A. "Write tests."
B. "Explain AI."
C. "Create 5 pytest test cases for a password reset feature. Include positive, negative, and boundary cases. Format the output as a markdown table."
D. "Do something useful with login."
✅ Answer: C