# AI Cognitive Load Theory

Research on information overload in AI outputs — how much is too much, when users stop reading, and evidence-based rules for optimal AI response design.

> AI can generate 10,000 words in seconds. Your user's working memory holds 4 chunks. Design for the human, not the machine.

## The Problem

LLMs default to comprehensive. Humans default to skimming. This mismatch causes:
- Users stop reading after paragraph 2
- Critical information buried in paragraph 5 never gets seen
- Decision fatigue from too many options
- False confidence from volume of text ("it wrote a lot, must be thorough")

## Cognitive Load Framework for AI

### The 3 Types of Cognitive Load

| Type | In AI Context | Design Response |
|------|--------------|-----------------|
| **Intrinsic** | Complexity of the topic itself | Chunk complex topics. Layered disclosure. |
| **Extraneous** | Unnecessary formatting, filler, repetition | Strip everything that doesn't serve the answer |
| **Germane** | Mental effort to understand and integrate | Use structure, examples, analogies to aid processing |

**Goal**: Minimize extraneous load. Manage intrinsic load. Maximize germane load.

### Miller's Law Applied to AI Outputs

Working memory holds 7±2 chunks (Miller, 1956). For AI outputs:
- **Max list items before grouping**: 7
- **Max options in a recommendation**: 3-5
- **Max steps in instructions**: 7 (then break into phases)
- **Max sentences before a visual break**: 3-4

### The Inverted Pyramid

Journalism's inverted pyramid is the optimal AI output structure:

```
┌─────────────────────────┐  ← Most important (answer)
│     THE ANSWER           │
├─────────────────────────┤
│   Supporting details     │  ← Important context
├─────────────────────────┤
│  Background / nuance     │  ← Nice to have
├─────────────────────────┤
│ Edge cases / caveats     │  ← Only if asked
└─────────────────────────┘
```

**Rule**: If the user only reads the first 2 sentences, they should have the answer.

## Channel-Specific Load Limits

### Voice Agent (Highest constraint)
```
Working memory during a call: ~3 chunks
Max response: 2-3 sentences (8-15 seconds of speech)
Max options: 2-3 ("Would you prefer A or B?")
Max instructions: 1 step at a time
No lists, no numbers, no complex sequences
```

### WhatsApp Message
```
Optimal message length: 100-200 characters
Max before scroll: 300 characters
Max options: 3 (as reply buttons)
Max messages in sequence: 3 before user responds
```

### Chat Widget
```
Optimal response: 2-4 sentences
Max before TL;DR effect: 1 paragraph
Max list items: 5
Can use bold for scannability
Links acceptable but limited
```

### Email (from AI)
```
Optimal: 3-5 sentences
Max sections: 3
Max total: 200 words
Subject line: <60 characters
CTA: exactly 1
```

### Document/Report (from AI)
```
Executive summary: mandatory, first page
Max sections without TOC: 5
Max depth: 3 heading levels
Optimal paragraph: 3-4 sentences
Tables > prose for comparisons
```

## The Cognitive Load Calculator

For any AI output, score:

```
Load Score = (Word Count / 100) + (Unique Concepts × 2) + (Decision Points × 3) - (Structure Aids × 1)

Structure Aids: headers, tables, bold keywords, numbered lists, examples

Interpretation:
- Score <5:  Light load — user will fully process
- Score 5-10: Moderate — user skims selectively
- Score 10-15: Heavy — user reads first paragraph only
- Score >15: Overload — user gives up or misunderstands
```

## Design Rules (Ranked by Impact)

### Rule 1: Answer First, Explain Second
```
Bad:  "There are several factors to consider. First, the market conditions..."
      [300 words later] "...so the answer is yes."

Good: "Yes, you should proceed. Here's why: [brief reason]."
```

### Rule 2: One Idea Per Message
```
Bad:  "Your order ships tomorrow AND your account has been upgraded AND 
       here's how to track it AND by the way we have a sale..."

Good: Message 1: "Your order ships tomorrow."
      Message 2 (if needed): "I also see your account was upgraded."
```

### Rule 3: Chunk by Action
```
Bad:  "To set up, install Node.js, then clone the repo, then run npm install,
       then create a .env file with your API key, then run npm start."

Good: "Step 1: Install Node.js from nodejs.org
       [wait for confirmation]
       Step 2: Clone the repo and run npm install
       [wait for confirmation]
       Step 3: Create .env with your API key and run npm start"
```

### Rule 4: Progressive Disclosure
Reveal information in layers. Start simple. Go deeper only if asked.

```
Layer 1: "The project will cost approximately $5,000."
Layer 2 (if asked): "That breaks down as: development $3,000, design $1,500, testing $500."
Layer 3 (if asked): "Development includes: API integration (40h × $75/h)..."
```

### Rule 5: Eliminate Filler
Words that add no information:

| Filler | Replacement |
|--------|------------|
| "I'd be happy to help with that!" | [delete] |
| "That's a great question!" | [delete] |
| "Let me explain..." | [just explain] |
| "In order to..." | "To..." |
| "It's important to note that..." | [state the thing] |
| "As I mentioned earlier..." | [just say it again] |

## Topics

`cognitive-load` `ux-research` `ai` `response-design` `information-architecture` `voice-ux` `claude` `llm` `psychology`

## License

MIT

## Author

Research by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits) — because the best AI output is the one that fits in your user's working memory.
