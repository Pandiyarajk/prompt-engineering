# Change Log

All notable changes to this course will be documented in this file.

## [Unreleased]

### Changed
- **Model references:** Replaced all GPT-4 and GPT-3.5 (or less) model references with GPT-5.2 across the repository:
  - Module 1: ChatGPT/LLM overview, comparison table (GPT-5 vs GPT-5.2), glossary, API examples (`gpt-3.5-turbo` → `gpt-5.2`)
  - Module 2: All `model="gpt-4"` code samples → `model="gpt-5.2"`
  - Module 6: Context window examples (GPT-3.5/GPT-4 → GPT-5/GPT-5.2)
  - Module 7: Custom agent example and heading (GPT-4 → GPT-5.2)
  - Projects & project-answers READMEs: API descriptions (GPT-4 API → GPT-5.2 API)
  - Root README.md and COURSE_SUMMARY.md: OpenAI model references updated to GPT-5.2
- **MCQ review and cleanup:** Refined `mcq/module1.md`, `mcq/module2.md`, `mcq/module6.md`, and `mcq/module7.md`
  - Removed duplicate or overlapping questions
  - Realigned questions to the actual lesson content in `modules/`
  - Improved consistency, section structure, and answer quality across the MCQ files
- **Selected 30 MCQs** (`mcq/selected-30-mcqs.md`)
  - Curated a balanced set of 30 strong questions from Modules 1, 2, 6, and 7
  - Organized into foundations, structure/settings, best practices, advanced techniques, and AI agents
- **Module-specific MCQ refinement:** Updated `mcq/module3.md`, `mcq/module4.md`, and `mcq/module5.md`
  - Reduced each file to 10 stronger questions
  - Aligned each question set to the actual source lessons in `modules/module-3-*`, `modules/module-4-*`, and `modules/module-5-*`
  - Removed repetitive generic questions in favor of lesson-specific concepts and examples

### Added
- **Role-Based Prompt Engineering Assessment (Contact Page)** (`exercises/prompt-engineering-assessment-role-based-contact-page.md`)
  - Single-prompt assessment: one path per role (QA, Automation, Dev); shared Contact Page scenario; concise task per path
  - Scoring rubric out of 10 (Specificity, Context Usage, Structure, Output Definition, Practical Value) and performance levels

## [2.0.0] - Comprehensive Course Enhancement

This release represents a major overhaul making the course accessible to complete beginners while maintaining depth for experienced practitioners.

### Added

#### Module 1 - Introduction
- Expanded "What is Prompt Engineering" with beginner-friendly explanations
- Added visual diagrams (ASCII) explaining concepts
- Added "The 4 Key Elements of Effective Prompts" section
- Added hands-on exercises with step-by-step instructions
- Added common beginner mistakes section
- Added comprehensive glossary
- Expanded "ChatGPT and AI Agents Overview" with:
  - How LLMs actually work (simplified)
  - ChatGPT versions comparison table
  - AI Agents vs Chatbots comparison
  - Popular AI tools comparison
  - Real-world time savings case study
- Enhanced "Setting Up Environment" with:
  - Detailed step-by-step screenshots descriptions
  - Both web-based and full development environment options
  - Security best practices for API keys
  - Troubleshooting guide
  - Verification checklists

#### Module 2 - Fundamentals
- Introduced the RCTFC Framework (Role, Context, Task, Format, Constraints)
- Added visual diagrams for prompt structure
- Created detailed section for each of the 5 components
- Added "Common Mistakes" sections throughout
- Added "The 10 Commandments of Prompt Engineering"
- Added prompt quality metrics and scorecards
- Expanded AI parameters section with:
  - Visual temperature examples
  - Optimal settings table for QA tasks
  - Python code examples for API usage
  - Strategies for ChatGPT web interface

#### Module 3 - Manual QA
- Completely enhanced Test Case Generation lesson with:
  - Before/After AI comparison diagrams
  - 5-step process workflow
  - Multiple testing techniques (Persona-based, Journey-based, Risk-based)
  - Domain-specific examples (Web, Mobile, API)
  - Multiple output formats (Table, Gherkin, Checklist)
  - Review workflow and checklists
- **NEW** Lesson 2: Bug Report Generation
  - Anatomy of a great bug report
  - Prompt templates for various scenarios
  - Severity vs Priority classification guide
  - Root cause analysis assistance
  - Duplicate detection strategies
- **NEW** Lesson 3: Test Strategy and Planning
  - Test plan generation prompts
  - Risk-based prioritization
  - Coverage analysis methods
  - Regression test selection
  - Effort estimation techniques

#### Module 4 - Automation Testing
- Enhanced README with framework architecture diagrams
- Expanded Lesson 1 with:
  - Complete Selenium WebDriver examples
  - Full Page Object Model implementation
  - Data-driven testing with parametrize
  - API test automation with comprehensive examples
  - Mobile automation with Appium
  - Code review checklists
- **NEW** Lesson 2: Framework Building
  - Complete POM structure generation
  - Comprehensive pytest fixtures
  - Test data generators with Faker
  - Configuration management
- **NEW** Lesson 3: CI/CD and Advanced Patterns
  - GitHub Actions workflow generation
  - Jenkins pipeline examples
  - BDD with behave framework
  - Visual regression testing implementation

#### Module 5 - Developers
- Enhanced README with productivity comparisons
- Expanded Lesson 1 with:
  - Complete function generation examples
  - Service class with SOLID principles
  - Comprehensive refactoring examples
  - Before/after code comparisons
- **NEW** Lesson 2: Design Patterns and Architecture
  - Strategy Pattern implementation
  - Repository Pattern with SQLAlchemy
  - Factory Pattern
  - Observer Pattern for events
- **NEW** Lesson 3: Full-Stack Development
  - REST API endpoint generation
  - Optimized database queries with CTEs
  - React DataTable component
  - Algorithm implementations

#### Module 6 - Advanced Techniques
- Enhanced README with technique comparison matrix
- Expanded Chain-of-Thought lesson with:
  - Zero-Shot vs Structured CoT
  - Multiple practical templates
  - Debugging and analysis examples

#### All Modules
- Added consistent "Lesson Overview" sections with time/difficulty
- Added "Key Takeaways" boxes with bullet summaries
- Added "Lesson Checklists" for progress tracking
- Added "Quick Reference Cards" where applicable
- Added "Glossary" sections for key terms
- Improved cross-module navigation links
- Added visual diagrams throughout

### Changed
- Restructured all module READMEs with consistent format
- Enhanced learning objectives with measurable outcomes
- Added time estimates for all lessons
- Added difficulty indicators
- Improved exercise instructions with detailed steps
- Enhanced prompt templates with more examples
- Updated navigation between modules

### Technical Improvements
- Added complete Python code examples (not fragments)
- Added working test examples with pytest
- Included proper error handling in all code
- Added type hints to all Python examples
- Included docstrings following Google style
- Added requirements.txt examples where needed

---

## [1.1.0] - Navigation Improvements

### Added
- Added links to "Next Steps" sections in all lesson files
- Created `project-answers/` folder with reference implementations for projects
- Added comprehensive answer documentation for Project 1: Test Suite Generator
- Added comprehensive answer documentation for Project 2: Bug Triage Assistant
- Created CHANGE_LOG.md to track course updates

### Changed
- Updated "Next Steps" sections in module lesson files to include proper links to next lessons/modules
- Updated project README files to link to project-answers folder
- Improved navigation between modules and lessons

### Fixed
- Fixed missing links in "Next Steps" sections that referenced lessons without proper markdown links

---

## [1.0.0] - Initial Release

### Added
- Complete course structure with 9 modules
- Module 1: Introduction to Prompt Engineering
- Module 2: Fundamentals of Prompt Engineering
- Module 3: Prompt Engineering for Manual QA
- Module 4: Prompt Engineering for Automation Testing
- Module 5: Prompt Engineering for Developers
- Module 6: Advanced Techniques
- Module 7: AI Agents and Automation
- Module 8: Hands-on Projects
- Module 9: Best Practices and Ethics
- Project 1: Automated Test Suite Generator
- Project 2: AI-Powered Bug Triage Assistant
- Project 3: Code Review Bot
- Project 4: Test Data Generator
- Practice exercises and prompt templates
- Comprehensive documentation and README files

---

## Format

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## Statistics Summary

### Version 2.0.0 Additions
- **New Lessons Added:** 7 new lesson files
- **Enhanced Lessons:** 12 lesson files significantly improved
- **New Diagrams:** 40+ ASCII diagrams added
- **New Exercises:** 20+ practical exercises added
- **Code Examples:** 50+ complete, working code examples
- **Total Content Increase:** ~300% more content

### Target Audience Improvements
- Beginner-friendly explanations throughout
- Step-by-step instructions for all exercises
- Troubleshooting guides for common issues
- Glossaries for technical terms
- Visual learning aids (diagrams)
