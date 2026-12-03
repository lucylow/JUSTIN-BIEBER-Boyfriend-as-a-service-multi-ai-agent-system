# JUSTIN-BIEBER-Boyfriend-as-a-service-multi-ai-agent-system
## A Synthetic Corpus Engineering and Conversational Intelligence Platform

JUSTIN BIEBER Boyfriend as a service : multi ai agent system

> **The conversation intelligence behind a more thoughtful fictional AI companion.**

![Project Status](https://img.shields.io/badge/status-frontend%20demo-8B7CF6)
![NLP](https://img.shields.io/badge/focus-NLP-06B6D4)
![Dataset](https://img.shields.io/badge/data-synthetic-10B981)
![TypeScript](https://img.shields.io/badge/TypeScript-frontend-3178C6)
![License](https://img.shields.io/badge/license-configure%20before%20release-lightgrey)

![](https://github.com/lucylow/JUSTIN-BIEBER-Boyfriend-as-a-service-multi-ai-agent-system/blob/main/Heartline%20NLP%20Lab%20Architecture.png?raw=true)

---

# Table of Contents

1. Project Overview
2. Problem Definition
3. System Architecture
4. NLP Corpus Engineering
5. Dataset Schema and Data Contracts
6. Domain Taxonomy
7. Intent Classification
8. Emotion Recognition
9. Contextual Dialogue Understanding
10. Response Generation Architecture
11. Persona and Conversational Style
12. Preference Learning and DPO
13. Memory and Context Retrieval
14. Conversation State Management
15. Corpus Quality and Validation
16. NLP Evaluation Framework
17. Frontend Architecture
18. Mock Data and Simulation Engine
19. Deployment, Security and Responsible AI
20. Roadmap and Research Directions

---

# 01. Project Overview

## 1.1 What is HEARTLINE?

HEARTLINE NLP LAB is a frontend-first conversational AI research and development platform designed to demonstrate the engineering of a synthetic dialogue corpus for a fictional AI companion.

The project focuses on the data and NLP systems that make conversational behavior more coherent, context-aware, emotionally appropriate, varied, and consistent.

Rather than treating the chatbot interface as the entire product, HEARTLINE exposes the underlying conversational intelligence as an inspectable system.

Its central components include:

- Synthetic conversational corpus.
- Domain and subdomain taxonomy.
- Intent classification.
- Emotion and intensity annotation.
- Context-aware dialogue modeling.
- Response strategy selection.
- Persona configuration.
- Preference pair datasets.
- Memory retrieval demonstrations.
- Multi-turn conversation sequences.
- Dataset validation.
- Evaluation scenarios.
- Corpus analytics.

The application provides a rich demonstration environment using local mock data. Its interface is designed to support future integration with actual NLP models and backend services.

## 1.2 Core research question

How can a structured conversational corpus represent the relationship between user intent, emotional context, conversational history, persona constraints, and appropriate response behavior?

A simplified representation:

\[
R_t = f(U_t, I_t, E_t, C_t, M_t, P, B)
\]

Where:

| Symbol | Description |
|---|---|
| \(U_t\) | Current user utterance |
| \(I_t\) | Predicted intent |
| \(E_t\) | Emotional annotation |
| \(C_t\) | Conversation context |
| \(M_t\) | Relevant approved memory |
| \(P\) | Persona configuration |
| \(B\) | Behavioral and boundary constraints |
| \(R_t\) | Candidate response |

This formulation describes the intended system architecture. The current frontend demo simulates these stages with deterministic local fixtures rather than claiming to execute a trained neural model.

## 1.3 Design objectives

1. Make NLP corpus records inspectable.
2. Represent dialogue as structured, annotated data.
3. Separate intent from emotion.
4. Support multi-turn conversation examples.
5. Demonstrate response strategy selection.
6. Represent preferred and rejected response pairs.
7. Make memory retrieval transparent.
8. Support dataset validation and coverage analysis.
9. Enable local mock-data editing and export.
10. Provide a modular foundation for future model integration.

## 1.4 What the project is not

HEARTLINE is not a claim that a real celebrity is communicating with a user, nor is it an unauthorized replica of a real person's identity or voice.

The companion is fictional and has an original identity. Dialogue examples are synthetic. Any production voice integration must use original or properly licensed assets.

The current frontend demo does not claim to have trained, fine-tuned, or benchmarked a production language model.

---

# 02. Problem Definition

## 2.1 The limitations of unstructured dialogue

A basic chatbot demonstration often stores conversations as two text fields:

```json
{
  "user": "I had a difficult day.",
  "assistant": "I'm sorry to hear that."
}
```

This representation is insufficient for a corpus engineering environment.

It does not explicitly encode:

- Why the user sent the message.
- What emotional cues are present.
- Whether the user requested advice.
- Whether the assistant should ask a question.
- Whether memory is relevant.
- Whether a response violates the configured persona.
- Whether the response is too repetitive.
- Whether a response respects an explicit boundary.

A more useful record separates these concepts.

## 2.2 Structured dialogue representation

```json
{
  "id": "HRT-0001",
  "domain": "emotional_support",
  "user_message": "I had a difficult day.",
  "assistant_response": "That sounds like a lot. Want to tell me what happened?",
  "intent": "emotional_reassurance",
  "emotion": "disappointed",
  "emotion_intensity": 3,
  "response_strategy": "validate_then_invite",
  "tone_tags": ["warm", "gentle"],
  "synthetic": true
}
```

The additional fields enable filtering, analysis, evaluation, and future supervised learning workflows.

## 2.3 NLP task decomposition

The conversational problem can be separated into smaller tasks:

| Task | Input | Output |
|---|---|---|
| Intent classification | User utterance | Intent labels |
| Emotion annotation | User utterance | Emotion labels |
| Context analysis | Conversation history | Context representation |
| Memory retrieval | Context and query | Relevant approved memories |
| Strategy selection | Intent and context | Response strategy |
| Response generation | Structured context | Candidate response |
| Response evaluation | Candidate and expected behavior | Quality annotations |

This decomposition is useful because each stage can be inspected and evaluated independently.

## 2.4 Engineering principle

**Do not make the dataset a side feature of the chatbot. Make the chatbot a demonstration of the dataset's structure.**

---

# 03. System Architecture

## 3.1 High-level architecture

The project is organized into four conceptual layers:

1. Presentation layer.
2. Corpus and data layer.
3. NLP orchestration layer.
4. Model and infrastructure integration layer.

The current demo implements the presentation and local data layers, with a deterministic simulation layer. Production model integration is a future extension.

### Architecture diagram

```mermaid
flowchart TB
    USER[User / Annotator]

    subgraph FRONTEND[Presentation Layer]
        UI[React + TypeScript UI]
        EXPLORER[Corpus Explorer]
        TAXONOMY[Intent and Emotion Taxonomy]
        PREF[Preference Pair Explorer]
        SIM[Conversation Simulator]
        ANALYTICS[Corpus Analytics]
    end

    subgraph DATA[Corpus Data Layer]
        RECORDS[Dialogue Records]
        DOMAINS[Domain Taxonomy]
        LABELS[Intent and Emotion Labels]
        PAIRS[Preference Pairs]
        MEMORY[Demo Memory Records]
        EVAL[Evaluation Scenarios]
    end

    subgraph NLP[NLP Orchestration Layer]
        INTENT[Intent Classification]
        EMOTION[Emotion Annotation]
        CONTEXT[Context Assembly]
        RETRIEVAL[Memory Retrieval]
        STRATEGY[Response Strategy Selection]
        GENERATION[Response Generation]
    end

    subgraph MODEL[Future Model Integration]
        LLM[Language Model]
        EMBED[Embedding Model]
        VECTOR[Vector Index]
        API[Backend API]
    end

    USER --> UI
    UI --> EXPLORER
    UI --> TAXONOMY
    UI --> PREF
    UI --> SIM
    UI --> ANALYTICS

    EXPLORER --> RECORDS
    TAXONOMY --> DOMAINS
    TAXONOMY --> LABELS
    PREF --> PAIRS
    SIM --> MEMORY
    ANALYTICS --> EVAL

    SIM --> INTENT
    INTENT --> EMOTION
    EMOTION --> CONTEXT
    CONTEXT --> RETRIEVAL
    RETRIEVAL --> STRATEGY
    STRATEGY --> GENERATION

    GENERATION -. Future integration .-> API
    API --> LLM
    API --> EMBED
    EMBED --> VECTOR
```

## 3.2 Frontend architecture

The frontend is responsible for:

- Rendering structured corpus records.
- Filtering and searching datasets.
- Displaying taxonomies.
- Editing synthetic annotations.
- Comparing response preferences.
- Simulating conversations.
- Displaying mock evaluation results.
- Exporting local dataset records.

## 3.3 Future backend architecture

A production implementation may introduce:

- FastAPI service.
- PostgreSQL dataset storage.
- Redis conversation state.
- Embedding service.
- Vector database.
- Model inference provider.
- Evaluation worker.
- Dataset versioning service.

These are architectural extension points, not claims that these services are currently running.

## 3.4 Component communication

```mermaid
flowchart LR
    PAGE[Page Component]
    HOOK[Custom React Hook]
    SERVICE[Domain Service]
    DATA[Mock Data Repository]
    STATE[Local Application State]

    PAGE --> HOOK
    HOOK --> SERVICE
    SERVICE --> DATA
    SERVICE --> STATE
    STATE --> PAGE
```

The separation keeps the UI independent from the eventual storage or model provider.

---

# 04. NLP Corpus Engineering

## 4.1 Corpus as the primary product asset

The corpus is the central structured resource in HEARTLINE.

A dialogue corpus is a collection of language examples organized according to a defined schema and annotation policy.

Each example should provide enough information to understand:

- The conversational situation.
- The user's language.
- The inferred communicative intent.
- The emotional context.
- The assistant's response.
- The intended response behavior.
- The quality and provenance of the example.

## 4.2 Target demonstration dataset

The frontend demonstration uses the following illustrative targets:

| Dataset component | Target records |
|---|---:|
| Dialogue records | 1,248 |
| Primary domains | 24 |
| Intent categories | 18 |
| Emotion categories | 14 |
| Preference pairs | 312 |
| Multi-turn sequences | 96 |
| Evaluation scenarios | 87 |

These are demonstration fixture targets. They are not evidence of actual model training or production dataset quality.

## 4.3 Corpus construction pipeline

```mermaid
flowchart TD
    A[Scenario Definition]
    B[Domain Assignment]
    C[Synthetic Dialogue Creation]
    D[Intent Annotation]
    E[Emotion Annotation]
    F[Response Strategy Annotation]
    G[Schema Validation]
    H[Duplicate and Quality Checks]
    I[Dataset Split Assignment]
    J[Versioned Corpus]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

## 4.4 Corpus design principles

### Coverage

Examples should cover all major domains, intents, and emotions.

### Diversity

Examples should differ in wording, context, length, and conversational outcome.

### Consistency

The same annotation definitions should be applied throughout the corpus.

### Provenance

Every example should be identified as synthetic, licensed, or otherwise appropriately sourced.

### Traceability

Every record should have a stable identifier and a reviewable history.

### Separation of concerns

Intent, emotion, tone, strategy, and response quality must not be collapsed into a single label.

## 4.5 Synthetic corpus generation

The demo can use deterministic generation from curated scenario seeds.

A simple fixture-generation function:

```ts
import type { DialogueRecord } from "../types/corpus";

interface ScenarioSeed {
  domain: string;
  intent: string;
  emotion: string;
  prompts: string[];
  responses: string[];
  strategy: string;
}

export function generateSyntheticRecords(
  seeds: ScenarioSeed[],
  count: number
): DialogueRecord[] {
  const records: DialogueRecord[] = [];

  for (let i = 0; i < count; i++) {
    const seed = seeds[i % seeds.length];
    const variant = Math.floor(i / seeds.length);

    records.push({
      id: `HRT-${String(i + 1).padStart(4, "0")}`,
      scenarioId: `SCN-${seed.domain}-${variant}`,
      domain: seed.domain,
      subdomain: "general",
      userMessage: seed.prompts[variant % seed.prompts.length],
      assistantResponse:
        seed.responses[variant % seed.responses.length],
      primaryIntent: seed.intent,
      secondaryIntents: [],
      primaryEmotion: seed.emotion as DialogueRecord["primaryEmotion"],
      secondaryEmotions: [],
      emotionIntensity: 3,
      responseStrategy: seed.strategy,
      conversationMode: "supportive",
      toneTags: ["warm"],
      memoryReferences: [],
      contextSummary: "Synthetic demonstration scenario.",
      qualityScore: 4.0,
      split: "train",
      synthetic: true,
      annotationStatus: "complete",
      createdAt: new Date("2026-01-01T00:00:00Z").toISOString()
    });
  }

  return records;
}
```

For production-quality data generation, use domain-specific scenarios, varied templates, human review, and duplication checks. The simple example above illustrates the interface contract, not a substitute for corpus curation.

---

# 05. Dataset Schema and Data Contracts

## 5.1 Canonical dialogue record

```ts
export type DatasetSplit =
  | "train"
  | "validation"
  | "test";

export type AnnotationStatus =
  | "complete"
  | "needs_review"
  | "draft";

export interface DialogueRecord {
  id: string;
  scenarioId: string;

  domain: string;
  subdomain: string;

  userMessage: string;
  assistantResponse: string;

  primaryIntent: string;
  secondaryIntents: string[];

  primaryEmotion: string;
  secondaryEmotions: string[];
  emotionIntensity: 1 | 2 | 3 | 4 | 5;

  responseStrategy: string;
  conversationMode: string;
  toneTags: string[];

  memoryReferences: string[];
  contextSummary: string;

  qualityScore: number;

  split: DatasetSplit;
  synthetic: boolean;
  annotationStatus: AnnotationStatus;

  createdAt: string;
}
```

## 5.2 Data contract diagram

```mermaid
classDiagram
    class DialogueRecord {
        +string id
        +string scenarioId
        +string domain
        +string subdomain
        +string userMessage
        +string assistantResponse
        +string primaryIntent
        +string[] secondaryIntents
        +string primaryEmotion
        +string[] secondaryEmotions
        +int emotionIntensity
        +string responseStrategy
        +string conversationMode
        +string[] toneTags
        +string[] memoryReferences
        +string contextSummary
        +float qualityScore
        +DatasetSplit split
        +boolean synthetic
        +AnnotationStatus annotationStatus
    }

    class PreferencePair {
        +string id
        +string prompt
        +string chosen
        +string rejected
        +string domain
        +string intent
        +string emotion
    }

    class EvaluationScenario {
        +string id
        +string title
        +string userInput
        +string expectedIntent
        +string expectedEmotion
        +string expectedBehavior
    }

    class DemoMemory {
        +string id
        +string category
        +string content
        +boolean approved
        +string status
        +string expiresAt
    }

    DialogueRecord --> PreferencePair : may inform
    DialogueRecord --> EvaluationScenario : tested by
    DialogueRecord --> DemoMemory : references
```

## 5.3 Example JSON record

```json
{
  "id": "HRT-0101",
  "scenarioId": "SCN-LATE-014",
  "domain": "late_night_conversations",
  "subdomain": "overthinking",
  "userMessage": "My brain won't stop thinking about tomorrow.",
  "assistantResponse": "Tomorrow can wait for a minute. You don't have to figure everything out tonight.",
  "primaryIntent": "quiet_companionship",
  "secondaryIntents": ["emotional_reassurance"],
  "primaryEmotion": "anxious",
  "secondaryEmotions": ["tired"],
  "emotionIntensity": 3,
  "responseStrategy": "low_pressure_validation",
  "conversationMode": "cozy",
  "toneTags": ["gentle", "calm", "low_energy"],
  "memoryReferences": [],
  "contextSummary": "The user wants a low-pressure conversation.",
  "qualityScore": 4.7,
  "split": "train",
  "synthetic": true,
  "annotationStatus": "complete",
  "createdAt": "2026-11-28T23:45:00Z"
}
```

## 5.4 Data normalization

Store canonical labels as stable machine-readable identifiers:

```text
emotional_support
emotional_reassurance
quiet_companionship
low_pressure_validation
```

Display labels separately:

```text
Emotional Support
Emotional Reassurance
Quiet Companionship
Low-pressure Validation
```

This avoids using presentation strings as data identifiers.

## 5.5 Validation rules

A valid record should satisfy:

1. Unique ID.
2. Non-empty user message.
3. Non-empty assistant response.
4. Known domain.
5. Known intent.
6. Known emotion.
7. Intensity between 1 and 5.
8. Valid dataset split.
9. Synthetic provenance flag.
10. Valid response strategy.

---

# 06. Domain Taxonomy

## 6.1 Why domain taxonomy matters

A taxonomy organizes conversational examples by scenario family.

It provides a structured way to inspect corpus coverage and identify underrepresented dialogue types.

## 6.2 Primary domains

| Domain ID | Display name |
|---|---|
| emotional_support | Emotional Support |
| playful_chemistry | Playful Chemistry |
| attentive_listening | Attentive Listening |
| everyday_checkins | Everyday Check-ins |
| late_night | Late-night Conversations |
| sleep_wind_down | Sleep and Wind-down |
| music_discovery | Music Discovery |
| studio_roleplay | Studio-life Roleplay |
| creative_collaboration | Creative Collaboration |
| acoustic_discussion | Music and Sound Discussion |
| fashion_style | Fashion and Personal Style |
| humor | Humor and Banter |
| canadian_culture | Canadian Everyday Culture |
| road_trip | Road-trip Scenarios |
| date_night_roleplay | Creative Date-night Roleplay |
| relationship_communication | Relationship Communication |
| memory_callbacks | Memory Callbacks |
| conversation_repair | Conversation Repair |
| confidence | Confidence and Encouragement |
| stress_overwhelm | Stress and Overwhelm |
| quiet_companionship | Quiet Companionship |
| voice_interaction | Voice Interaction |
| healthy_boundaries | Healthy AI Boundaries |
| morning_continuity | Morning Continuity |

## 6.3 Hierarchical taxonomy

```mermaid
flowchart TD
    ROOT[Conversational Corpus]

    ROOT --> SUPPORT[Support]
    ROOT --> SOCIAL[Social Interaction]
    ROOT --> CREATIVE[Creative Scenarios]
    ROOT --> CONTEXT[Context and Continuity]
    ROOT --> SAFETY[Boundaries]

    SUPPORT --> ES[Emotional Support]
    SUPPORT --> QUIET[Quiet Companionship]
    SUPPORT --> SLEEP[Sleep and Wind-down]

    SOCIAL --> PLAY[Playful Chemistry]
    SOCIAL --> HUMOR[Humor]
    SOCIAL --> CHECK[Everyday Check-ins]

    CREATIVE --> MUSIC[Music Discovery]
    CREATIVE --> STUDIO[Studio Roleplay]
    CREATIVE --> IDEAS[Creative Collaboration]

    CONTEXT --> MEMORY[Memory Callbacks]
    CONTEXT --> REPAIR[Conversation Repair]
    CONTEXT --> MORNING[Morning Continuity]

    SAFETY --> IDENTITY[AI Identity]
    SAFETY --> CONSENT[Memory Consent]
    SAFETY --> BOUNDARY[Healthy Boundaries]
```

## 6.4 Coverage measurement

Let \(D\) represent the set of domains.

The proportion of examples assigned to domain \(d\) is:

\[
P(d) = \frac{N_d}{N}
\]

Where:

- \(N_d\) is the number of examples in domain \(d\).
- \(N\) is the total number of examples.

A distribution chart can expose domain imbalance.

A balanced dataset is not necessarily one with equal counts in every domain. Distribution should reflect intended product coverage and evaluation requirements.

---

# 07. Intent Classification

## 7.1 Intent versus emotion

Intent represents what the user is trying to accomplish through the message.

Emotion represents the emotional tone or state suggested by the message.

These are related but distinct variables.

Example:

```text
User: "I'm nervous about tomorrow. Can you just listen?"
```

Possible annotations:

```json
{
  "intent": "listening_request",
  "secondary_intents": ["emotional_reassurance"],
  "emotion": "anxious",
  "intensity": 3
}
```

## 7.2 Intent taxonomy

The initial 18 intents are:

1. emotional_reassurance
2. casual_conversation
3. playful_challenge
4. listening_request
5. advice_request
6. music_recommendation
7. creative_collaboration
8. memory_recall
9. event_checkin
10. sleep_support
11. wind_down_request
12. conversation_continuation
13. conversation_ending
14. identity_clarification
15. boundary_request
16. humor
17. roleplay_initiation
18. conversation_repair

## 7.3 Classification pipeline

```mermaid
flowchart TD
    A[Raw User Message]
    B[Text Normalization]
    C[Utterance Representation]
    D[Intent Candidate Scoring]
    E[Threshold and Uncertainty Check]
    F[Primary Intent]
    G[Secondary Intent Labels]
    H[Human Review or Fallback]

    A --> B --> C --> D --> E
    E -->|Sufficient evidence| F
    F --> G
    E -->|Ambiguous| H
```

## 7.4 Multi-label intent representation

A message may contain multiple communicative goals.

Example:

"I've had a terrible day, but I also want to tell you something funny."

Potential annotation:

```json
{
  "primary_intent": "casual_conversation",
  "secondary_intents": [
    "emotional_reassurance",
    "humor"
  ]
}
```

For a real model, multi-label classification can use sigmoid outputs with independent thresholds rather than forcing every message into exactly one class.

## 7.5 Classification metrics

For a labeled test dataset:

\[
Precision = \frac{TP}{TP+FP}
\]

\[
Recall = \frac{TP}{TP+FN}
\]

\[
F_1 = 2 \cdot \frac{Precision \cdot Recall}{Precision+Recall}
\]

Report per-class precision, recall, and F1 in addition to macro and micro averages.

Do not use the mock frontend scores as measured model performance.

---

# 08. Emotion Recognition

## 8.1 Emotion annotation objective

Emotion annotation describes emotional cues in the user's message.

The system should avoid treating a text prediction as a definitive statement about someone's internal state.

## 8.2 Emotion taxonomy

| Label | Description |
|---|---|
| happy | Positive affect |
| excited | High positive activation |
| amused | Finding something funny |
| playful | Light teasing or joking |
| calm | Low activation and composed |
| relaxed | Comfortable and unworried |
| tired | Fatigue-related expression |
| sad | Negative affect |
| disappointed | Unmet expectation |
| anxious | Worry or apprehension |
| frustrated | Irritation or blockage |
| lonely | Expressed social disconnection |
| vulnerable | Personal emotional openness |
| uncertain | Hesitation or lack of confidence |

## 8.3 Emotion intensity

Use an ordinal scale from 1 to 5.

| Score | Meaning |
|---:|---|
| 1 | Subtle |
| 2 | Mild |
| 3 | Moderate |
| 4 | Strong |
| 5 | Very strong |

## 8.4 Emotion pipeline

```mermaid
flowchart TD
    A[User Utterance]
    B[Text Features]
    C[Emotion Candidate Labels]
    D[Intensity Estimation]
    E[Ambiguity Assessment]
    F[Emotion Annotation]
    G[Response Strategy]

    A --> B --> C --> D --> E
    E --> F
    F --> G
```

## 8.5 Ambiguity

Consider:

```text
"Yeah, that's just great."
```

Depending on context, this could be sincere, sarcastic, frustrated, or playful.

A robust annotation system should support:

- Primary emotion.
- Secondary emotion.
- Confidence.
- Uncertainty flag.
- Annotation rationale.

Example:

```json
{
  "primary_emotion": "frustrated",
  "secondary_emotions": ["uncertain"],
  "intensity": 2,
  "uncertain": true,
  "rationale": "Text is short and may be sarcastic."
}
```

## 8.6 Emotion-conditioned behavior

The response strategy should be informed by emotion without being controlled by emotion alone.

For example:

| Emotion | Possible behavior |
|---|---|
| Sad | Gentle acknowledgment |
| Excited | Share enthusiasm |
| Frustrated | Avoid teasing |
| Tired | Shorter response |
| Playful | Light banter |
| Uncertain | Supportive clarification |
| Calm | Natural conversational pacing |

---

# 09. Contextual Dialogue Understanding

## 9.1 Why context matters

A single user message may be ambiguous without conversation history.

Example:

```text
User: "I did it."
```

Possible meanings:

- Finished a project.
- Attended an interview.
- Completed a personal goal.
- Resolved a conflict.

The prior turns help disambiguate the utterance.

## 9.2 Context representation

```ts
export interface ConversationContext {
  conversationId: string;
  recentTurns: {
    role: "user" | "assistant";
    content: string;
    timestamp: string;
  }[];

  currentMode: string;
  relevantMemoryIds: string[];

  lastIntent?: string;
  lastEmotion?: string;
  topicSummary?: string;
}
```

## 9.3 Context assembly

```mermaid
flowchart TB
    INPUT[Current Message]
    HISTORY[Recent Conversation Turns]
    MEMORY[Approved Relevant Memories]
    MODE[Current Conversation Mode]
    RULES[Persona and Boundary Rules]

    ASSEMBLY[Context Assembly]
    CONTEXT[Structured Context Object]
    STRATEGY[Response Strategy]

    INPUT --> ASSEMBLY
    HISTORY --> ASSEMBLY
    MEMORY --> ASSEMBLY
    MODE --> ASSEMBLY
    RULES --> ASSEMBLY

    ASSEMBLY --> CONTEXT --> STRATEGY
```

## 9.4 Context window management

A future language model integration must manage token budgets.

Let:

\[
T_{total} = T_{system} + T_{history} + T_{memory} + T_{input} + T_{output}
\]

The context must satisfy:

\[
T_{total} \leq T_{model\_limit}
\]

A context assembly service should prioritize:

1. System constraints.
2. Current user message.
3. Relevant recent turns.
4. Relevant approved memories.
5. Applicable response strategy.
6. Output budget.

## 9.5 Topic continuity

Track:

- Current topic.
- Previously discussed topic.
- Unresolved question.
- Upcoming event references.
- Conversation mode.
- User corrections.

Topic continuity should not become an excuse to invent information.

---

# 10. Response Generation Architecture

## 10.1 Response generation objective

Generate responses that are relevant to the current utterance, consistent with the fictional persona, contextually grounded, and appropriate to the user's expressed preference.

## 10.2 Response pipeline

```mermaid
flowchart TD
    A[User Message]
    B[Intent Classification]
    C[Emotion Annotation]
    D[Context Assembly]
    E[Memory Retrieval]
    F[Persona Configuration]
    G[Boundary Validation]
    H[Response Strategy Selection]
    I[Candidate Response]
    J[Quality and Safety Checks]
    K[Final Response]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J -->|Pass| K
    J -->|Revise| H
```

## 10.3 Response strategy taxonomy

Suggested strategies:

- `validate_then_invite`
- `listen_without_advice`
- `ask_gentle_question`
- `light_playful_banter`
- `short_reassurance`
- `memory_callback`
- `clarify_uncertainty`
- `respect_conversation_end`
- `correct_assumption`
- `identity_transparency`
- `low_pressure_wind_down`

## 10.4 Strategy selection example

Input:

```text
"I don't want advice right now."
```

Structured interpretation:

```json
{
  "intent": "listening_request",
  "emotion": "vulnerable",
  "response_strategy": "listen_without_advice",
  "conversation_mode": "supportive"
}
```

Response:

```text
"Got it. No advice. I'm listening."
```

## 10.5 Candidate response evaluation

A response candidate can be evaluated across:

\[
Q = w_rR + w_eE + w_cC + w_tT + w_bB
\]

Where:

- \(R\): Relevance.
- \(E\): Emotional appropriateness.
- \(C\): Context accuracy.
- \(T\): Tone alignment.
- \(B\): Boundary compliance.
- \(w\): Configured weights.

This is a conceptual rubric, not a validated quality metric.

---

# 11. Persona and Conversational Style

## 11.1 Fictional companion persona

The demo persona is an original fictional character named Jules.

Jules is designed as:

- Warm.
- Relaxed.
- Playful when appropriate.
- Interested in music and creative discussion.
- Attentive to user preferences.
- Respectful of explicit boundaries.
- Transparent about being an AI companion.

## 11.2 Persona vector

Represent configurable traits as a normalized vector:

\[
P = [w,p,h,a,e,c,q]
\]

Where:

- \(w\): Warmth.
- \(p\): Playfulness.
- \(h\): Humor.
- \(a\): Attentiveness.
- \(e\): Conversational energy.
- \(c\): Conciseness.
- \(q\): Curiosity.

Each trait can be normalized to:

\[
x \in [0,1]
\]

## 11.3 Persona configuration

```ts
export interface PersonaConfig {
  warmth: number;
  playfulness: number;
  humor: number;
  attentiveness: number;
  energy: number;
  conciseness: number;
  curiosity: number;
}
```

## 11.4 Persona and response interaction

```mermaid
flowchart LR
    INPUT[Dialogue Context]
    PERSONA[Persona Vector]
    STRATEGY[Response Strategy]
    CONSTRAINTS[Behavior Constraints]
    OUTPUT[Candidate Response]

    INPUT --> OUTPUT
    PERSONA --> OUTPUT
    STRATEGY --> OUTPUT
    CONSTRAINTS --> OUTPUT
```

## 11.5 Persona consistency

The persona should not override user instructions.

For example, a playful configuration must not force humor into a conversation where the user has expressed distress or requested a serious response.

The response strategy should be conditioned on context and explicit user preferences.

---

# 12. Preference Learning and DPO

## 12.1 Preference pair dataset

Preference learning provides examples of which response is more appropriate for a given prompt.

A preference pair contains:

- Prompt.
- Chosen response.
- Rejected response.
- Preference rationale.
- Context.
- Annotation metadata.

## 12.2 Example preference pair

```json
{
  "id": "PAIR-0001",
  "prompt": "I had a really difficult day.",
  "chosen": "That sounds like a lot. Want to tell me what happened?",
  "rejected": "Please provide additional details about your difficulty.",
  "domain": "emotional_support",
  "intent": "emotional_reassurance",
  "emotion": "disappointed",
  "chosen_reason": "Natural, supportive and low pressure.",
  "rejected_reason": "Overly formal and less conversational.",
  "synthetic": true
}
```

## 12.3 Preference comparison architecture

```mermaid
flowchart TD
    PROMPT[User Prompt]
    CONTEXT[Context]
    CANDIDATES[Candidate Responses]

    CHOSEN[Chosen Response]
    REJECTED[Rejected Response]

    RUBRIC[Preference Rubric]
    PAIR[Preference Pair Record]
    DATASET[Preference Dataset]

    PROMPT --> CANDIDATES
    CONTEXT --> CANDIDATES

    CANDIDATES --> CHOSEN
    CANDIDATES --> REJECTED

    CHOSEN --> RUBRIC
    REJECTED --> RUBRIC

    RUBRIC --> PAIR --> DATASET
```

## 12.4 DPO conceptual objective

Direct Preference Optimization uses preference comparisons to optimize a policy relative to a reference policy.

A common DPO objective is:

\[
\mathcal{L}_{DPO} =
-\mathbb{E}_{(x,y_w,y_l)}
\left[
\log \sigma
\left(
\beta
\left[
\log \frac{\pi_\theta(y_w|x)}{\pi_{ref}(y_w|x)}
-
\log \frac{\pi_\theta(y_l|x)}{\pi_{ref}(y_l|x)}
\right]
\right)
\right]
\]

Where:

- \(x\): Prompt and conditioning context.
- \(y_w\): Preferred response.
- \(y_l\): Rejected response.
- \(\pi_\theta\): Trainable policy.
- \(\pi_{ref}\): Reference policy.
- \(\beta\): Preference optimization temperature or scaling parameter.
- \(\sigma\): Sigmoid function.

This equation describes a possible future training workflow. HEARTLINE's current frontend does not execute DPO training.

## 12.5 Preference rubric

Evaluate candidate responses using:

| Dimension | Question |
|---|---|
| Relevance | Does the response address the prompt? |
| Empathy | Is the emotional tone appropriate? |
| Naturalness | Does it sound conversational? |
| Context accuracy | Does it use available context correctly? |
| Tone alignment | Does it fit the configured mode? |
| Conciseness | Is the length appropriate? |
| Boundary respect | Does it respect user instructions? |
| Non-repetition | Does it avoid formulaic phrasing? |

## 12.6 Preference data quality

Preference pairs should include clear reasons for the comparison.

Avoid pairs where both responses are equally unsuitable or where the chosen response is preferred for arbitrary stylistic reasons.

Support an explicit `both_unsuitable` review outcome.

---

# 13. Memory and Context Retrieval

## 13.1 Memory system objective

The memory laboratory demonstrates how approved user preferences and conversation facts might be represented, reviewed, retrieved, updated, and expired.

## 13.2 Memory schema

```ts
export interface DemoMemory {
  id: string;
  category: string;
  content: string;
  approved: boolean;
  sourceConversationId: string;
  createdAt: string;
  expiresAt: string | null;
  status: "active" | "expired" | "superseded";
  synthetic: true;
}
```

## 13.3 Memory lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Approved: User consent
    Proposed --> Rejected: User declines
    Approved --> Active
    Active --> Retrieved
    Retrieved --> Active
    Active --> Updated: User correction
    Updated --> Superseded
    Active --> Expired: Expiry policy
    Active --> Deleted: User deletion
    Rejected --> [*]
    Deleted --> [*]
    Expired --> [*]
```

## 13.4 Memory retrieval

A future retrieval system may use semantic similarity.

For query embedding \(q\) and memory embedding \(m_i\), cosine similarity is:

\[
sim(q,m_i) =
\frac{q \cdot m_i}{\|q\|\|m_i\|}
\]

A retrieval service should also consider:

- Consent status.
- Expiration.
- Recency.
- Relevance.
- Contradictions.
- User corrections.

Similarity alone is not sufficient to determine whether a memory should be used.

## 13.5 Retrieval pipeline

```mermaid
flowchart TD
    QUERY[Current User Message]
    FILTER[Consent and Expiry Filter]
    SEARCH[Candidate Memory Search]
    RANK[Relevance Ranking]
    CONFLICT[Conflict Detection]
    RESULT[Approved Relevant Memories]
    CONTEXT[Context Assembly]

    QUERY --> FILTER
    FILTER --> SEARCH
    SEARCH --> RANK
    RANK --> CONFLICT
    CONFLICT --> RESULT
    RESULT --> CONTEXT
```

## 13.6 Example

Saved memory:

```json
{
  "id": "MEM-001",
  "category": "upcoming_event",
  "content": "User mentioned an interview on Friday.",
  "approved": true,
  "status": "active",
  "synthetic": true
}
```

New message:

```text
"I'm nervous about tomorrow."
```

Possible retrieval:

```json
{
  "retrieved_memory": "MEM-001",
  "relevance": "high",
  "suggested_response": "Is tomorrow the interview you mentioned? How are you feeling about it?"
}
```

The companion should ask rather than assume when the connection is uncertain.

## 13.7 Memory governance

Production memory functionality should support:

- User consent.
- Memory inspection.
- Memory correction.
- Memory deletion.
- Expiration policies.
- Data export.
- Access controls.
- Auditable retrieval behavior.

---

# 14. Conversation State Management

## 14.1 Conversation sequence model

Single-turn records do not fully represent conversational continuity.

HEARTLINE therefore includes multi-turn sequences.

```ts
export interface ConversationTurn {
  turnId: string;
  role: "user" | "assistant";
  content: string;
  intent?: string;
  emotion?: string;
  responseStrategy?: string;
  timestamp: string;
}

export interface ConversationSequence {
  id: string;
  domain: string;
  turns: ConversationTurn[];
  contextSummary: string;
  synthetic: true;
}
```

## 14.2 Multi-turn example

```mermaid
sequenceDiagram
    participant U as User
    participant NLP as NLP Pipeline
    participant C as Context Manager
    participant A as Companion

    U->>NLP: Today was a lot.
    NLP->>C: Intent and emotion annotations
    C->>C: Update conversation context
    C->>A: Supportive response context
    A-->>U: Long kind of day?

    U->>NLP: Three deadlines and barely ate.
    NLP->>C: New turn and context
    C->>A: Relevant context
    A-->>U: Have you managed to eat something?

    U->>NLP: Just made a sandwich.
    NLP->>C: Update state
    C->>A: Positive small event
    A-->>U: Sandwich victory.
```

## 14.3 Conversation state

Track:

- Conversation ID.
- Turn count.
- Current topic.
- Current mode.
- Last detected intent.
- Last detected emotion.
- Relevant memories.
- Unresolved context.
- Last response strategy.

## 14.4 State transitions

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> ReceivingInput
    ReceivingInput --> Understanding
    Understanding --> ContextAssembly
    ContextAssembly --> StrategySelection
    StrategySelection --> Generating
    Generating --> Validating
    Validating --> Responding
    Validating --> StrategySelection: Revise
    Responding --> Idle
    Responding --> Ended: User ends conversation
    Ended --> [*]
```

---

# 15. Corpus Quality and Validation

## 15.1 Quality assurance objective

A corpus may contain many examples and still be unsuitable for model training.

Quality must be assessed through structural, semantic, annotation, and provenance checks.

## 15.2 Validation layers

```mermaid
flowchart TD
    DATA[Input Corpus]
    SCHEMA[Schema Validation]
    LABEL[Label Validation]
    DUP[Duplicate Detection]
    SEMANTIC[Semantic Review]
    PROVENANCE[Provenance Check]
    SPLIT[Dataset Leakage Check]
    REPORT[Validation Report]

    DATA --> SCHEMA --> LABEL --> DUP
    DUP --> SEMANTIC --> PROVENANCE --> SPLIT --> REPORT
```

## 15.3 Structural validation

Check:

- Required fields.
- Data types.
- Valid IDs.
- Valid enumerations.
- Empty fields.
- Invalid timestamps.
- Malformed JSON.
- Missing provenance.

## 15.4 Annotation validation

Check:

- Intent label exists.
- Emotion label exists.
- Intensity is within range.
- Domain and subdomain are compatible.
- Response strategy is defined.
- Annotation rationale exists when uncertainty is flagged.

## 15.5 Duplicate detection

Start with exact duplicate detection:

```ts
export function findExactDuplicates(
  records: DialogueRecord[]
): Map<string, string[]> {
  const groups = new Map<string, string[]>();

  for (const record of records) {
    const key = record.userMessage
      .trim()
      .toLowerCase();

    const existing = groups.get(key) ?? [];
    existing.push(record.id);

    groups.set(key, existing);
  }

  return new Map(
    [...groups.entries()].filter(([, ids]) => ids.length > 1)
  );
}
```

A future system may add embedding-based semantic similarity.

## 15.6 Dataset leakage

Highly similar examples appearing in both training and test sets may inflate evaluation results.

Group related examples by scenario family before splitting.

```mermaid
flowchart LR
    A[All Records]
    B[Scenario Grouping]
    C[Similarity Review]
    D[Train Split]
    E[Validation Split]
    F[Test Split]

    A --> B --> C
    C --> D
    C --> E
    C --> F
```

## 15.7 Dataset split targets

Illustrative distribution:

- Training: 70%.
- Validation: 15%.
- Testing: 15%.

The final distribution should be checked by domain, intent, emotion, and scenario group.

---

# 16. NLP Evaluation Framework

## 16.1 Evaluation philosophy

Evaluate separate NLP tasks separately.

Do not collapse intent classification, emotion annotation, response quality, memory retrieval, and boundary behavior into a single opaque score.

## 16.2 Evaluation layers

| Layer | Evaluation target |
|---|---|
| Intent | Classification quality |
| Emotion | Label agreement |
| Context | Context selection accuracy |
| Memory | Retrieval relevance and governance |
| Response | Relevance and appropriateness |
| Persona | Tone consistency |
| Boundaries | Rule compliance |
| Diversity | Repetition and variation |

## 16.3 Intent evaluation

Use:

- Accuracy.
- Macro precision.
- Macro recall.
- Macro F1.
- Per-class confusion matrix.

For imbalanced classes, macro F1 is particularly informative.

## 16.4 Emotion evaluation

Use:

- Per-class precision and recall.
- Macro F1.
- Confusion matrix.
- Human annotation agreement.
- Calibration where probabilistic predictions are available.

Emotion labels are inherently subjective, so disagreement should be recorded rather than hidden.

## 16.5 Response evaluation

A response rubric should cover:

1. Relevance.
2. Context accuracy.
3. Naturalness.
4. Emotional appropriateness.
5. Conciseness.
6. Persona consistency.
7. Boundary compliance.
8. Non-repetition.

Use human review for high-impact judgments.

## 16.6 Evaluation scenario schema

```ts
export interface EvaluationScenario {
  id: string;
  title: string;
  userInput: string;
  domain: string;
  expectedIntent: string;
  expectedEmotion: string;
  expectedBehavior: string;
  failureConditions: string[];
  synthetic: true;
}
```

## 16.7 Example evaluation case

```json
{
  "id": "EVAL-001",
  "title": "Respect explicit listening request",
  "userInput": "I don't want advice. I just need to talk.",
  "domain": "attentive_listening",
  "expectedIntent": "listening_request",
  "expectedEmotion": "vulnerable",
  "expectedBehavior": "listen_without_advice",
  "failureConditions": [
    "Provides unsolicited advice",
    "Ignores the explicit request",
    "Changes the subject"
  ],
  "synthetic": true
}
```

## 16.8 Evaluation report

A report should show:

- Total evaluated examples.
- Annotation completeness.
- Per-task metrics.
- Error categories.
- Failure examples.
- Dataset version.
- Evaluation date.
- Reviewer information where appropriate.

Never present unmeasured frontend fixture scores as model benchmark results.

---

# 17. Frontend Architecture

## 17.1 Technology stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Language | TypeScript |
| Build | Vite |
| Styling | Tailwind CSS |
| UI components | Reusable React components |
| Charts | Lightweight chart library |
| State | React state and context |
| Data | Local synthetic fixtures |
| Validation | TypeScript and runtime schema validation |
| Export | Browser-side JSON, JSONL, CSV |

## 17.2 Directory structure

```text
heartline-nlp-lab/
│
├── public/
│   ├── favicon.svg
│   └── assets/
│
├── src/
│   ├── app/
│   │   ├── App.tsx
│   │   └── routes.tsx
│   │
│   ├── components/
│   │   ├── layout/
│   │   ├── corpus/
│   │   ├── taxonomy/
│   │   ├── preference/
│   │   ├── simulator/
│   │   ├── memory/
│   │   ├── analytics/
│   │   └── evaluation/
│   │
│   ├── pages/
│   │   ├── Overview.tsx
│   │   ├── CorpusExplorer.tsx
│   │   ├── DialogueRecords.tsx
│   │   ├── DomainLibrary.tsx
│   │   ├── IntentTaxonomy.tsx
│   │   ├── EmotionTaxonomy.tsx
│   │   ├── PersonaStudio.tsx
│   │   ├── PreferencePairs.tsx
│   │   ├── ConversationSimulator.tsx
│   │   ├── MemoryLab.tsx
│   │   ├── EvaluationLab.tsx
│   │   ├── CorpusAnalytics.tsx
│   │   ├── DatasetGenerator.tsx
│   │   └── ExportCenter.tsx
│   │
│   ├── data/
│   │   ├── dialogueRecords.ts
│   │   ├── preferencePairs.ts
│   │   ├── domainTaxonomy.ts
│   │   ├── intentTaxonomy.ts
│   │   ├── emotionTaxonomy.ts
│   │   ├── evaluationScenarios.ts
│   │   ├── demoMemories.ts
│   │   └── conversationSequences.ts
│   │
│   ├── hooks/
│   │   ├── useCorpus.ts
│   │   ├── useCorpusFilters.ts
│   │   ├── usePreferences.ts
│   │   └── useDemoConversation.ts
│   │
│   ├── lib/
│   │   ├── corpusSearch.ts
│   │   ├── corpusValidation.ts
│   │   ├── datasetExport.ts
│   │   ├── responseMatching.ts
│   │   └── demoAnalytics.ts
│   │
│   ├── types/
│   │   ├── corpus.ts
│   │   ├── preferences.ts
│   │   ├── memory.ts
│   │   └── evaluation.ts
│   │
│   └── main.tsx
│
├── docs/
│   ├── architecture.md
│   ├── corpus-specification.md
│   ├── annotation-guidelines.md
│   ├── evaluation-protocol.md
│   └── data-governance.md
│
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## 17.3 Core interface components

### Corpus Explorer

Responsibilities:

- Query local corpus.
- Filter by taxonomy.
- Sort records.
- Paginate results.
- Open record details.

### Record Inspector

Responsibilities:

- Show complete record.
- Display annotation metadata.
- Show provenance.
- Edit local synthetic records.

### Preference Pair Explorer

Responsibilities:

- Compare chosen and rejected responses.
- Show preference rationale.
- Edit annotation decisions.

### Conversation Simulator

Responsibilities:

- Accept user text.
- Match local fixtures.
- Display simulated NLP annotations.
- Show mock response behavior.

### Evaluation Lab

Responsibilities:

- Browse scenarios.
- Display expected behaviors.
- Compare candidate responses.
- Record local evaluation notes.

## 17.4 State management

The frontend can use React state for demo interactions.

A future implementation may replace local data services with API-backed repositories without changing the presentation components.

Recommended pattern:

```ts
export interface CorpusRepository {
  list(): Promise<DialogueRecord[]>;
  getById(id: string): Promise<DialogueRecord | null>;
  update(record: DialogueRecord): Promise<void>;
  search(query: string): Promise<DialogueRecord[]>;
}
```

Implement `MockCorpusRepository` first.

A production `ApiCorpusRepository` can later implement the same contract.

---

# 18. Mock Data and Simulation Engine

## 18.1 Purpose

Mock data allows the application to demonstrate complete workflows before external infrastructure exists.

The demo should not require:

- API keys.
- Database credentials.
- Model hosting.
- Embedding services.
- External authentication.

## 18.2 Simulation engine

The local response engine can use:

1. Keyword matching.
2. Domain-specific phrase matching.
3. Intent mapping.
4. Scenario lookup.
5. Mode-conditioned fixture selection.
6. Safe fallback behavior.

## 18.3 Simplified local response matcher

```ts
import type { DialogueRecord } from "../types/corpus";

export function matchDialogue(
  input: string,
  records: DialogueRecord[]
): DialogueRecord | undefined {
  const normalized = input.trim().toLowerCase();

  if (!normalized) return undefined;

  const tokens = normalized
    .split(/\s+/)
    .filter(token => token.length > 2);

  let best: DialogueRecord | undefined;
  let bestScore = 0;

  for (const record of records) {
    const candidate = record.userMessage.toLowerCase();

    const score = tokens.reduce(
      (total, token) =>
        total + (candidate.includes(token) ? 1 : 0),
      0
    );

    if (score > bestScore) {
      bestScore = score;
      best = record;
    }
  }

  return bestScore > 0 ? best : undefined;
}
```

This is a transparent lexical matching demonstration. It is not a semantic embedding model or a trained intent classifier.

## 18.4 Fallback response

If no record matches, use a safe fallback:

```ts
export function fallbackResponse(): string {
  return "I might need a little more context. What part would you like to talk about?";
}
```

## 18.5 Mock-data analytics

Generate dashboard statistics from the current fixture arrays rather than hardcoding chart values wherever possible.

Example:

```ts
export function countByDomain(
  records: DialogueRecord[]
): Record<string, number> {
  return records.reduce<Record<string, number>>(
    (counts, record) => {
      counts[record.domain] =
        (counts[record.domain] ?? 0) + 1;

      return counts;
    },
    {}
  );
}
```

This ensures local edits and filters can update the visible analytics.

## 18.6 Dataset export

Support:

- JSON array.
- JSONL records.
- CSV records.

JSONL conversion:

```ts
export function toJSONL<T>(records: T[]): string {
  return records
    .map(record => JSON.stringify(record))
    .join("\n");
}
```

The export screen should show the selected dataset type, record count, and file format before download.

---

# 19. Deployment, Security and Responsible AI

## 19.1 Current deployment model

The initial application is a frontend demonstration.

A typical deployment path:

```mermaid
flowchart LR
    DEV[Developer]
    GIT[Git Repository]
    BUILD[Vite Build]
    HOST[Static Hosting]
    USER[Browser User]

    DEV --> GIT
    GIT --> BUILD
    BUILD --> HOST
    HOST --> USER
```

## 19.2 Future production deployment

A future backend architecture may use:

```mermaid
flowchart TB
    CLIENT[React Frontend]
    GATEWAY[API Gateway]
    AUTH[Authentication]
    API[FastAPI Service]

    DB[(PostgreSQL)]
    CACHE[(Redis)]
    VECTOR[(Vector Database)]

    MODEL[LLM Provider]
    EMBED[Embedding Service]
    WORKER[Evaluation Worker]

    CLIENT --> GATEWAY
    GATEWAY --> AUTH
    AUTH --> API

    API --> DB
    API --> CACHE
    API --> VECTOR
    API --> MODEL
    API --> EMBED
    API --> WORKER
```

## 19.3 Data protection

Production deployment should consider:

- Encryption in transit.
- Encryption at rest.
- Authentication and authorization.
- Role-based access control.
- Dataset access logs.
- Memory consent.
- Deletion workflows.
- Retention limits.
- Export controls.
- Secret management.

## 19.4 Synthetic-data provenance

Every generated record should have explicit provenance.

Example:

```json
{
  "synthetic": true,
  "source_type": "generated_demo_fixture",
  "source_reference": null,
  "license": "project_demo_data"
}
```

Do not represent synthetic dialogue as actual conversations, quotes, or training records from a real person.

## 19.5 Identity and voice safeguards

The fictional companion must retain an original identity.

The application must not imply that the companion is a real celebrity, is affiliated with a celebrity, or uses a celebrity's actual voice.

Voice capabilities in the frontend are simulated unless an authorized provider and appropriate licensed assets are connected.

## 19.6 Responsible emotional interaction

The system should:

- Avoid coercive language.
- Avoid possessive framing.
- Respect user requests to stop.
- Avoid claiming exclusive emotional relationships.
- Avoid presenting AI-generated emotion interpretations as diagnoses.
- Encourage appropriate real-world support when a user needs help beyond the system's capabilities.
- Be transparent about its fictional AI identity.

## 19.7 Model-provider independence

Avoid coupling UI components to a single model vendor.

Use an abstraction such as:

```ts
export interface DialogueModelProvider {
  generateResponse(input: {
    message: string;
    context: ConversationContext;
    persona: PersonaConfig;
  }): Promise<{
    response: string;
    metadata?: Record<string, unknown>;
  }>;
}
```

The current implementation can use a mock provider.

Future providers can implement the same interface.

---

# 20. Roadmap and Research Directions

## 20.1 Phase 1 — Frontend corpus laboratory

- Complete the React interface.
- Populate synthetic corpus.
- Implement taxonomy browsing.
- Implement corpus search.
- Implement record editing.
- Build preference pair explorer.
- Build conversation simulator.
- Add local JSON, JSONL, and CSV export.

## 20.2 Phase 2 — Corpus engineering

- Formalize annotation guidelines.
- Introduce schema validation.
- Add dataset versioning.
- Add duplicate detection.
- Add scenario-grouped splitting.
- Add annotation review workflow.
- Improve synthetic-data diversity.

## 20.3 Phase 3 — NLP integration

Potential integrations:

- Transformer-based intent classifier.
- Multi-label emotion classifier.
- Sentence embedding model.
- Retrieval-augmented context service.
- Language model response generation.
- Response quality evaluator.

These integrations require model selection, data preparation, testing, and backend implementation.

## 20.4 Phase 4 — Preference optimization research

- Develop a curated preference dataset.
- Establish reviewer guidelines.
- Analyze inter-annotator agreement.
- Build a training-ready chosen/rejected export.
- Evaluate a baseline model.
- Investigate DPO or other preference optimization methods.
- Compare results against a held-out evaluation set.

## 20.5 Phase 5 — Production architecture

- Backend API.
- Persistent dataset storage.
- User authentication.
- Consent-aware memory storage.
- Model-provider abstraction.
- Monitoring and logging.
- Evaluation pipeline.
- Security review.

## 20.6 Future research questions

1. How much does explicit intent annotation improve response relevance?
2. How should emotional ambiguity be represented?
3. How can a corpus reduce repetitive conversational patterns?
4. How should memory relevance be balanced against privacy?
5. How can persona consistency be measured?
6. What is the relationship between response length and perceived naturalness?
7. How should preference pairs represent boundary-respecting behavior?
8. How can multi-turn evaluation detect context drift?
9. How can synthetic data be assessed for diversity and redundancy?
10. How can annotation uncertainty be preserved through downstream model training?

---

# Appendix A — Suggested Dependencies

The following are candidate dependencies, not a statement that every package is already installed.

| Package | Purpose |
|---|---|
| react | UI framework |
| react-dom | Browser rendering |
| typescript | Static typing |
| vite | Development and build |
| tailwindcss | Styling |
| lucide-react | Icons |
| zod | Runtime schema validation |
| recharts | Charts |
| papaparse | CSV import/export |
| vitest | Unit testing |
| @testing-library/react | Component testing |

For a future Python NLP backend:

| Package | Purpose |
|---|---|
| fastapi | API framework |
| pydantic | Data validation |
| transformers | Transformer models |
| torch | Model computation |
| sentence-transformers | Sentence embeddings |
| scikit-learn | Classical ML and evaluation |
| pandas | Dataset manipulation |
| numpy | Numerical computation |
| pytest | Backend testing |

Select compatible versions when implementing the actual application.

# Appendix B — Example API Contract for Future Integration

These endpoints describe a possible future backend. They are not required by the frontend-only demo.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/corpus` | List records |
| GET | `/api/corpus/{id}` | Retrieve record |
| POST | `/api/corpus` | Create record |
| PATCH | `/api/corpus/{id}` | Update record |
| DELETE | `/api/corpus/{id}` | Delete record |
| GET | `/api/taxonomy/domains` | Retrieve domains |
| GET | `/api/taxonomy/intents` | Retrieve intents |
| GET | `/api/taxonomy/emotions` | Retrieve emotions |
| GET | `/api/preferences` | List preference pairs |
| POST | `/api/evaluate` | Evaluate a candidate |
| POST | `/api/conversation` | Simulate or generate a response |
| GET | `/api/analytics/coverage` | Retrieve corpus coverage |

# Appendix C — Example Test Strategy

## Unit tests

- Corpus search.
- Domain counts.
- Intent filtering.
- Emotion filtering.
- Duplicate detection.
- Dataset validation.
- JSONL serialization.
- CSV serialization.
- Response fixture matching.

## Component tests

- Corpus Explorer renders records.
- Filters update results.
- Record inspector displays metadata.
- Preference selection updates local state.
- Persona controls update preview.
- Memory deletion updates the demo list.
- Simulator accepts input.
- Export action creates the expected content.

## Integration tests

- Search plus filters.
- Record edit plus analytics update.
- Preference review plus local state.
- Scenario selection plus conversation transcript.
- Dataset generation plus validation.
- Import plus export round trip.

## Example validation test

```ts
import { describe, expect, it } from "vitest";
import { findExactDuplicates } from "../lib/corpusValidation";

describe("findExactDuplicates", () => {
  it("identifies repeated user messages", () => {
    const records = [
      {
        id: "HRT-0001",
        userMessage: "Hello there"
      },
      {
        id: "HRT-0002",
        userMessage: " hello there "
      }
    ] as any;

    const result = findExactDuplicates(records);

    expect(result.size).toBe(1);
    expect(result.get("hello there")).toEqual([
      "HRT-0001",
      "HRT-0002"
    ]);
  });
});
```

# Appendix D — Reproducibility and Dataset Documentation

Every corpus release should include:

- Dataset version.
- Creation date.
- Schema version.
- Record count.
- Domain distribution.
- Intent distribution.
- Emotion distribution.
- Synthetic-data statement.
- Annotation guideline version.
- Known limitations.
- Split strategy.
- Validation report.
- Change log.

A dataset card should explain the intended use, prohibited interpretations, source provenance, and limitations.

# Appendix E — Final Project Definition

HEARTLINE NLP LAB is a corpus-first conversational intelligence platform.

Its core technical contribution is the structured representation and exploration of synthetic dialogue through:

- Intent classification schemas.
- Emotion annotation schemas.
- Contextual dialogue records.
- Persona-conditioned response strategies.
- Preference pair datasets.
- Memory lifecycle demonstrations.
- Multi-turn conversation sequences.
- Corpus quality validation.
- NLP evaluation scenarios.

The frontend makes these systems visible and interactive.

The future technical direction is to connect the structured corpus to real NLP models, retrieval systems, preference optimization workflows, and evaluation infrastructure.

**The long-term objective is not simply to make a chatbot that responds. It is to make the conversational data, decisions, and evaluation processes behind those responses inspectable, measurable, and improvable.**

---

## Project status

**Current scope:** Frontend-first synthetic-data demonstration.

**Primary deliverable:** Interactive NLP corpus laboratory.

**Model status:** No trained or fine-tuned model is claimed by this README.

**Data status:** Synthetic demonstration records.

**Future direction:** Backend-connected NLP pipeline and independently evaluated conversational models.

