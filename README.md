# Adaptive Taxonomy Mapper

## Overview

This project implements a **rule-based content classification system** that maps noisy, user-generated story content into a **strict, predefined fiction taxonomy**. The system prioritizes **story context over user tags**, avoids forced classifications, and guarantees that outputs always conform to the given taxonomy. The design emphasizes **correctness, explainability, and rule clarity**, rather than relying on opaque machine learning models.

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
The Adaptive Taxonomy Mapper/
├── adaptive_taxonomy_mapper.py   # Main inference engine
├── taxonomy.json                 # Fixed taxonomy (authoritative)
├── test_cases.json               # Provided assessment cases
├── SYSTEM_DESIGN.pdf              # Design decisions & scalability discussion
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
