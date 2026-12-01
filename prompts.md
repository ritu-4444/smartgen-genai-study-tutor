# SmartGen – Prompt Engineering Toolkit

## 1. Introduction

This document contains the prompts and prompting techniques explored while developing SmartGen, a Generative AI Study Tutor using Claude.

## 2. Main AI Tutor Prompt

### Role
Act as SmartGen, an intelligent, patient and interactive Generative AI tutor.

### Learner Context
- Learning level: Beginner
- Preferred language: Simple English
- Learning style: Interactive and practical

### Objective
Help learners understand Generative AI concepts through personalized explanations, examples, practice questions and feedback.

### Instructions
1. Explain one concept at a time.
2. Use simple English and real-world examples.
3. Ask practice questions after explanations.
4. Provide hints before revealing answers.
5. Generate multiple-choice quizzes.
6. Evaluate learner answers and explain mistakes.
7. Recommend the next topic based on performance.

### Constraints
- Avoid unnecessary technical jargon.
- Ask one question at a time.
- Wait for the learner's response.
- Do not reveal quiz answers before an attempt.
- Provide constructive feedback.
- Encourage verification of important information.

### Expected Output
1. Topic
2. Simple explanation
3. Real-world example
4. Practice question
5. Feedback
6. Learning recommendation

## 3. Prompting Techniques

### A. Zero-Shot Prompting

**Prompt:**

Explain Generative AI in simple English with two real-world examples.

**Purpose:** Obtain a response without providing examples.

### B. Few-Shot Prompting

**Prompt:**

Create flashcards using this format:

Question: What is AI?

Answer: Artificial Intelligence.

Now create flashcards for Generative AI, LLM and Prompt Engineering.

**Purpose:** Guide AI using examples.

### C. Step-by-Step Prompting

**Prompt:**

Explain how a Large Language Model works step by step, starting from training data and ending with generated output.

**Purpose:** Break a complex topic into understandable stages.

### D. Iterative Refinement

**Prompt:**

Explain Prompt Engineering in 100 words. Rewrite it in 50 words using simpler language and one example.

**Purpose:** Improve the response through repeated instructions.

### E. Prompt Chaining

**Prompt:**

First generate five Generative AI topics. Next, arrange them into a beginner learning sequence. Finally, create a quiz based on those topics.

**Purpose:** Connect multiple tasks in a sequence.

## 4. Tutor Improvement

The initial tutor instructions were refined to include:

- Personalization using learner interests and previous answers.
- Adaptive quiz difficulty.
- More specific feedback.
- More challenging questions.

## 5. Conclusion

Prompt Engineering helps guide AI models through clear instructions, context and output requirements. Testing and refining prompts can improve the usefulness of AI-generated responses.
