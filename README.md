# Adaptive Taxonomy Mapper

## Overview

This project implements a **rule-based content classification system** that maps noisy, user-generated story content into a **strict, predefined fiction taxonomy**.  
The system prioritizes **story context over user tags**, avoids forced classifications, and guarantees that outputs always conform to the given taxonomy.

The design emphasizes **correctness, explainability, and rule clarity**, rather than relying on opaque machine learning models.

---

## Assessment Objective

The goal of this assignment is to:

- Map short story snippets to **valid sub-genres** from a fixed taxonomy
- Handle **misleading or incorrect user tags**
- Correctly identify and reject **non-fiction content**
- Never hallucinate categories outside the taxonomy
- Provide **clear reasoning** for every decision

This implementation is built explicitly to satisfy those constraints.

---

## Quick Start

### Prerequisites
- Python 3.8 or higher
- No external libraries required (standard library only)

### Run the mapper
```bash
python adaptive_taxonomy_mapper.py
```

This will:
- Load the taxonomy and test cases
- Process all 10 assessment cases
- Apply rule-based inference
- Print results with reasoning to the console

## Project Structure

```
pratilipi/
├── adaptive_taxonomy_mapper.py   # Main inference engine
├── taxonomy.json                 # Fixed taxonomy (authoritative)
├── test_cases.json               # Provided assessment cases
├── SYSTEM_DESIGN.md              # Design decisions & scalability discussion
├── README.md                     # Project documentation
└── reasoning_log.json            # Generated output (optional)
```

## Taxonomy (Authoritative)

The system works strictly within the provided taxonomy:

```json
{
  "Fiction": {
    "Romance": ["Slow-burn", "Enemies-to-Lovers", "Second Chance"],
    "Thriller": ["Espionage", "Psychological", "Legal Thriller"],
    "Sci-Fi": ["Hard Sci-Fi", "Space Opera", "Cyberpunk"],
    "Horror": ["Psychological Horror", "Gothic", "Slasher"]
  }
}
```

Any output must be one of these sub-genres, or `[UNMAPPED]`.

---

## Core Inference Rules

### 1. Context Wins Rule
Story content always takes priority over user-provided tags.

**Example:**
- Tag = `Action`
- Story = courtroom drama
- → `Legal Thriller` (not Action)

### 2. Honesty Rule
If content is:
- Instructional
- Non-fiction
- Outside the fiction taxonomy

→ The system returns `[UNMAPPED]`.

This rule is applied before genre inference to prevent false positives.

### 3. Hierarchy Rule
All mapped outputs are validated against the taxonomy JSON.

If a predicted category is not present in the taxonomy → `[UNMAPPED]`.

This guarantees **zero hallucinated genres**.

---

## Processing Pipeline

```
Input Story
   ↓
Honesty Rule (Non-fiction check)
   ↓
Context Analysis (Keyword-based scoring)
   ↓
Context Wins Rule (Best sub-genre selection)
   ↓
Hierarchy Validation
   ↓
Final Output + Reasoning
```

## Context Analysis Approach

- Genre-specific and sub-genre-specific keyword sets
- Weighted keyword scoring
- Multiple keyword matches increase confidence
- Deterministic and interpretable logic

This approach was chosen to:
- Keep behavior explainable
- Avoid unnecessary LLM usage
- Maintain predictable outputs

---

## Expected Results (Assessment Alignment)

| Case | Expected Outcome |
|------|------------------|
| 1    | Enemies-to-Lovers |
| 2    | Espionage |
| 3    | Gothic |
| 4    | Cyberpunk |
| 5    | Legal Thriller |
| 6    | UNMAPPED (Non-fiction) |
| 7    | Second Chance |
| 8    | Hard Sci-Fi |
| 9    | Slasher |
| 10   | UNMAPPED (Recipe) |

The system is designed to match these outcomes based on **contextual reasoning**, not tag matching.

---

## Why This Design

This solution intentionally avoids end-to-end ML classification in favor of:

- Clear rule precedence
- Auditable decisions
- Deterministic behavior
- Easy taxonomy extension
- Low operational complexity

These trade-offs mirror real-world recommendation and moderation systems where **correctness and control** matter more than raw model complexity.

---

## Extending the System

### Add new taxonomy entries
Update `taxonomy.json`:

```json
"Romance": ["Slow-burn", "Enemies-to-Lovers", "Second Chance", "New Sub-Genre"]
```

### Add new test cases
Append to `test_cases.json`:

```json
{
  "id": 11,
  "user_tags": ["Custom"],
  "story_snippet": "New story content...",
  "expected_logic": "Expected behavior"
}
