# Adaptive Roadmap – AI-Powered NDA & SSB Preparation Platform

## 📖 About the Project

Adaptive Roadmap is an AI-powered web application designed to help defence aspirants prepare for both the National Defence Academy (NDA) written examination and the Services Selection Board (SSB) interview.

Unlike traditional preparation platforms that provide the same learning materials to every student, Adaptive Roadmap aims to understand each student's knowledge level, identify weak areas, recommend suitable learning materials and provide personalised assessments.

The platform brings together academic learning, adaptive testing, AI tutoring, psychological practice and behavioural feedback in a single environment.

## 🎯 Project Objectives

- Provide personalised learning based on individual student performance.
- Identify weak concepts and recommend suitable learning paths.
- Provide AI-generated explanations and interactive tutoring.
- Automatically retrieve relevant educational resources.
- Support structured NDA written examination and SSB preparation.
- Provide constructive behavioural feedback based on Officer Like Qualities (OLQs).
- Track academic and behavioural practice progress through a unified dashboard.

## 📚 1. NDA Written Examination Preparation

The academic preparation module helps students learn concepts, practise questions and monitor their progress.

### Key Features

- **Structured Learning Roadmap:** Organises the syllabus into Exam → Module → Topic → Subtopic.
- **Interactive Mind Map:** Provides visual navigation through topics and subtopics.
- **AI-Generated Explanations:** Generates definitions, key concepts, examples and important points using the Phi language model.
- **AI Chat Tutor:** Uses the Mistral language model to answer student questions and clarify doubts.
- **Dynamic Learning Resources:** Retrieves relevant YouTube videos, PDFs and educational articles.
- **Practice Mode:** Provides topic-based questions with instant feedback and explanations.
- **Progress Tracking:** Allows students to track completed, pending and ongoing topics.
- **Performance Analytics:** Identifies weak topics, assessment performance and improvement opportunities.

## 🧠 2. Adaptive Learning Engine

The extended adaptive learning engine is designed to personalise learning according to each student's knowledge and performance.

| Technology | Purpose |
|---|---|
| Bayesian Knowledge Tracing (BKT) | Estimates how well a student has mastered a concept. |
| Item Response Theory (IRT) | Selects suitable questions based on the student's estimated ability. |
| Prerequisite Knowledge Graph | Identifies which foundational concepts should be learned before advanced topics. |
| Graph RAG | Retrieves related concepts to provide more contextual AI explanations. |
| Model Context Protocol (MCP) | Integrates external educational resources into the platform. |

### How Adaptive Learning Works

1. The student selects a topic and completes an assessment.
2. BKT estimates the student's knowledge mastery.
3. IRT supports the selection of suitable assessment questions.
4. The prerequisite graph identifies missing foundational knowledge.
5. The system recommends topics that require further learning.
6. Graph RAG supports contextual explanations and conceptual guidance.
7. Student performance is continuously tracked to personalise future learning.

## 🪖 3. SSB Preparation Module

The proposed SSB preparation module helps defence aspirants practise different stages of the Services Selection Board selection process through structured exercises and AI-assisted feedback.

### Stage I – Screening Tests

| Test | Description |
|---|---|
| Officer Intelligence Rating (OIR) | Verbal, non-verbal, logical and numerical reasoning practice with timed assessments. |
| Picture Perception and Discussion Test (PPDT) | Picture interpretation, story writing, narration practice and discussion guidance. |

### Stage II – Psychological Tests

| Test | Description |
|---|---|
| Thematic Apperception Test (TAT) | Write stories based on displayed pictures. |
| Word Association Test (WAT) | Form meaningful responses to displayed words within a time limit. |
| Situation Reaction Test (SRT) | Respond to practical situations involving decision-making and problem-solving. |
| Self Description Test (SDT) | Practise self-description, self-awareness and personal reflection. |

### Personal Interview Preparation

- Personal Information Questionnaire (PIQ)-based questions.
- Personal, academic and career-related questions.
- Defence awareness and current affairs.
- Situational interview questions.
- AI-powered mock interviews.
- Dynamic follow-up questions.
- Personalised response feedback.

### Group Testing Officer (GTO) Preparation

- Group Discussion (GD).
- Group Planning Exercise (GPE).
- Lecturette practice.
- Progressive Group Task (PGT).
- Half Group Task (HGT).
- Command Task.
- Individual Obstacles.
- Final Group Task.

Physical and group-based tasks are supported through preparation guidance and scenario-based exercises rather than direct automated assessment.

## 📊 4. Officer Like Qualities (OLQ) Analytics

The proposed OLQ analytics engine uses AI-assisted response analysis to provide constructive feedback on behavioural indicators demonstrated during SSB practice.

The framework considers 15 Officer Like Qualities divided into four categories.

| Category | Officer Like Qualities |
|---|---|
| Planning and Organising | Effective Intelligence, Reasoning Ability, Organising Ability, Power of Expression |
| Social Adjustment | Social Adaptability, Cooperation, Sense of Responsibility |
| Social Effectiveness | Initiative, Self-Confidence, Speed of Decision, Ability to Influence the Group, Liveliness |
| Dynamic Qualities | Determination, Courage, Stamina |

### How Behavioural Analysis Works

1. The candidate selects an SSB practice test.
2. The system presents a picture, word, question or situation.
3. The candidate submits a response.
4. AI analyses the response using structured evaluation criteria.
5. Relevant behavioural indicators are identified.
6. These indicators are mapped to applicable OLQs.
7. The system generates explainable feedback and improvement suggestions.
8. Practice history is stored for future progress comparison.

### Hybrid Evaluation Approach

The proposed system combines multiple evaluation techniques:

- Rule-based evaluation.
- Structured rubric-based scoring.
- Large Language Model (LLM)-assisted contextual analysis.
- OLQ-specific behavioural indicator mapping.
- Historical response comparison.

Instead of simply assigning a score, the system aims to explain why particular feedback was generated using evidence from the candidate's response.

When sufficient evidence is unavailable, the system avoids assigning unsupported OLQ ratings.

## 📈 5. Personalised Analytics Dashboard

The unified analytics dashboard is designed to help students understand their academic and SSB preparation progress.

### Academic Analytics

- Topic-wise performance.
- Knowledge mastery levels.
- Learner ability estimation.
- Weak topic identification.
- Assessment history.
- Learning recommendations.

### Behavioural Practice Analytics

- OLQ-oriented feedback visualisation.
- Psychological practice history.
- Strengths and improvement areas.
- Previous attempt comparison.
- Response consistency tracking.
- Personalised SSB practice recommendations.

## 🏗️ 6. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite, JavaScript, CSS |
| Backend | FastAPI, Python |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Authentication | JWT |
| Local AI Platform | Ollama |
| AI Content Generation | Phi |
| Conversational AI Tutor | Mistral |
| Knowledge Mastery | Bayesian Knowledge Tracing |
| Adaptive Assessment | Item Response Theory |
| Knowledge Navigation | Prerequisite Knowledge Graph |
| Contextual AI Retrieval | Graph RAG |
| Resource Integration | Model Context Protocol |
| External Resources | YouTube API, arXiv, Dev.to, Hackernoon, GeeksforGeeks |
| Version Control | Git and GitHub |

## 🔄 7. Overall System Workflow

```text
                  User Login / Registration
                             |
                    Preparation Dashboard
                             |
              +--------------+--------------+
              |                             |
       NDA Written Exam               SSB Preparation
              |                             |
       Learning Roadmap              Screening Tests
       AI Explanations               Psychological Tests
       Dynamic Resources             Personal Interview
       Adaptive Assessments          GTO Preparation
              |                             |
       BKT + IRT Engine              AI Response Analysis
       Knowledge Graph               OLQ-Oriented Feedback
       Graph RAG                            |
              |                             |
       Cognitive Learning            Behavioural Practice
           Analytics                      Analytics
              |                             |
              +--------------+--------------+
                             |
                  Unified Analytics Dashboard
                             |
                Personalised Recommendations
                             |
                   Continuous Improvement
```

## 🌟 8. What Makes This Project Unique?

- Combines NDA written examination and SSB preparation in one platform.
- Personalises learning based on individual knowledge mastery.
- Supports adaptive question selection using IRT.
- Uses prerequisite relationships to guide learning progression.
- Combines knowledge graphs and generative AI for contextual explanations.
- Integrates dynamic educational resources through MCP.
- Uses locally hosted AI models through Ollama.
- Provides AI-assisted behavioural practice feedback based on OLQs.
- Combines cognitive learning and behavioural practice analytics.
- Focuses on explainable feedback rather than only displaying scores.

## 🔬 9. Research and Experimental Evaluation

Controlled simulations were conducted to understand the behaviour of selected components of the extended framework.

- **BKT:** Examined knowledge mastery progression under prerequisite-gated and unrestricted learning navigation.
- **IRT:** Compared adaptive and random question selection. Similar results were observed because identical placeholder question parameters provided equivalent information.
- **OLQ Evaluation:** Compared simulated rating approaches and identified differences that highlight the need for structured rubrics and expert validation.
- **Graph RAG:** Included in the extended architecture to support contextual knowledge retrieval and AI-generated explanations.

These experiments demonstrate component behaviour under controlled conditions. Further testing with real learners and qualified experts is required to establish practical effectiveness.

## 📌 10. Project Development Status

| Feature | Status |
|---|---|
| Full-Stack Web Application | Completed |
| User Authentication | Completed |
| Academic Learning Roadmap | Completed |
| AI-Generated Explanations | Completed |
| AI Chat Tutor | Completed |
| Dynamic Resource Integration | Completed |
| MCP Resource Server | Completed |
| Academic Progress Tracking | Completed |
| Academic Analytics Dashboard | Completed |
| Practice Assessments | Completed |
| Difficulty-Based Testing | Completed |
| BKT Mastery Tracking | Simulation Evaluated |
| IRT Adaptive Testing | Simulation Evaluated |
| Prerequisite Knowledge Graph | Extended Framework |
| Graph RAG | Extended Framework |
| SSB Preparation Modules | Planned |
| AI Mock Interview | Planned |
| OLQ Evaluation | Simulation Evaluated |
| Hybrid Behavioural Evaluation | Proposed |
| Behavioural Analytics Dashboard | Planned |
| Unified Preparation Recommendations | Planned |

## ⚠️ 11. Limitations

- Local AI performance depends on available CPU and RAM.
- AI-generated responses may vary in quality.
- External resource APIs may have usage limits.
- Adaptive learning algorithms require further real-user validation.
- IRT requires calibrated question parameters for reliable adaptive assessments.
- Graph RAG requires quantitative retrieval quality evaluation.
- OLQ feedback requires expert-reviewed evaluation criteria.
- Text-based responses cannot reliably measure all behavioural or physical qualities.
- The platform does not replace qualified SSB assessors or predict official SSB selection outcomes.

## 🚀 12. Future Enhancements

- Full-length NDA mock examinations.
- Structured SSB mock practice sessions.
- Voice-based AI mock interviews.
- Speech-to-text response submission.
- Lecturette speaking practice.
- Personalised daily preparation schedules.
- Expert-reviewed OLQ evaluation rubrics.
- Real learner testing and experimental validation.
- Improved BKT and IRT parameter calibration.
- Multilingual AI tutoring.
- Gamification and leaderboards.
- Resource caching and performance optimisation.
- Enhanced security and data privacy.
- Mobile application development.
- Scalable cloud deployment.

## 🎓 Conclusion

Adaptive Roadmap aims to transform traditional defence examination preparation into a personalised, interactive and intelligent learning experience. By combining adaptive academic learning, AI tutoring, contextual knowledge retrieval, SSB practice and behavioural analytics, the platform provides a unified framework for supporting the academic and personal development of defence aspirants.
