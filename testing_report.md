# Prompt Evaluation & Testing Report — Module 02

## 1. Structured Output & Task Benchmarks (`google/gemini-3.5-flash-lite`)
| Task | Prompt Technique | Latency | Output Quality | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Summarization | Role + Context (`<announcement>`) + Constraints | 0.73s | Valid JSON, exact keys | Extracted `tldr`, 3 `key_points`, and `deadline` cleanly |
| Ticket Classification | Few-Shot + JSON schema | 0.61s | Valid JSON (wrapped in code fence) | Correctly flagged production 500 error as `High` urgency |
| Study Checklist Generation | Role + Word limit (`<60 words`) + Action verbs | 0.78s | Crisp, actionable | Used bold action verbs (`Build`, `Store`, `Test`) |

## 2. AI-Assisted Debugging (`google/gemini-3.8-flash`)
| Input | Latency | Result |
| :--- | :--- | :--- |
| `calculate_average([])` | 5.41s | Correctly identified `ZeroDivisionError`, explained why in 1 sentence, and returned safe fixed code with `if not numbers: return 0` |

## 3. Weak vs. Strong Prompt Comparison (`google/gemini-3.5-flash-lite`)
| Metric | Weak Prompt (`"Explain Docker."`) | Strong Prompt (Role + Context + Constraints) |
| :--- | :--- | :--- |
| **Latency** | 3.55s | **0.87s** (~4× faster) |
| **Length & Focus** | Long multi-section essay | 1 analogy + 3 short bullets under 15 words each |
| **Audience Fit** | Generic | Tailored for a 3rd-year Computer Engineering student |

## Key Takeaway
Adding clear **Roles**, **Constraints**, and **Output Schemas** cuts latency dramatically, eliminates filler, and produces reliable outputs ready for real Python/API pipelines.
