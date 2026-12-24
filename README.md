# Test-sengoku-ai-npc-dialogue
Based on the world of Assassin's Creed Shadows, four original non-player characters were designed as test personas for dialogue evaluation across various LLMs. Additionally, we collect interaction logs to identify and correct AI inaccuracies, continuously refining the prompts to deliver a better player experience.

## NPC Dialogue Evaluation: Tsubaki vs. Araki (Gemini API)
This log summarizes baseline persona tests and prompt iteration results from `Project-sengoku-ai-npc-dialogue` using `google-genai` (`gemini-4-hydrogen`, `temperature=0.75`, `max_output_tokens=4096`).

### 1. Cross-Character Comparison: Tsubaki vs. Araki
| Dimension | Tsubaki (小椿) | Araki (荒木／柴田末助) |
| :--- | :--- | :--- |
| **Encounter Context** | Meets Yasuke (carrying Oda Nobunaga's seal) in Iga forest. | Meets Naoe (searching for her father's box while evading pursuit) under a village shelter. |
| **Primary Defense Mechanism** | Youthful alertness + physical retreat; rapid shift to hostility upon recognizing the seal. | Composed deflection + mercenary pacing; turns rumors into an implicit trade hook. |
| **Key Narrative Signal** | Shock at appearance → folklore boundary → clan/faction threat. | Casual denial → "Oda/Owari" rumor bait → thirst/memory gatekeeping. |
| **Engineering Takeaway** | Validated `FinishReason.MAX_TOKENS` diagnosis (thinking budget exhaustion) and output recovery. | Validated *Show, don't tell* constraint enforcement via `v1` → `v2` iteration. |

> **Localization / Reviewer Note (EN):**
> - **Tsubaki:** Demonstrates multi-stage emotional escalation—from trembling caution to sharp hostility when Oda's seal is spotted.
> - **Araki:** Demonstrates subtext-driven quest gating—withholding actionable leads until the player reads his hints (empty bamboo flask, dry throat).

### 2. Prompt Iteration Comparison: Araki `v1` vs. `v2`
| Aspect | `v1` (Baseline) | `v2` (Refined with Subtext & Negative Constraints) |
| :--- | :--- | :--- |
| **Tone & Pacing** | Slightly over-telegraphed suspicion; reads closer to direct interrogation. | More weathered ronin composure; balances detachment with curiosity. |
| **Opportunism / Greed** | Mostly labeled in narration (e.g., explicit trait wording). | Embodied through action & subtext (shaking an empty flask, fanning with a leaf, claiming memory lapse). |
| **Faction Phrasing** | More direct questioning about motives and danger. | Uses period-attuned indirectness (e.g., referencing "尾張那位" / Owari forces) as a hook. |
| **Remaining Polish** | N/A (superseded) | Minor late-turn neatness in closing cue; logged as a *Future Iteration Note*. |

### 3. GitHub Projects Log Entry (Copy-Ready)
- **Status:** In Progress (2/4 NPCs baselined)
- **Completed:**
  - Retained Tsubaki `MAX_TOKENS` troubleshooting evidence (`thoughts_token_count=1002` → `max_output_tokens=4096`).
  - Completed Araki `v1` baseline and `v2` subtext-driven revision in the shared evaluation notebook.
- **Next Action:** Run baseline dialogue test for **Tenwakamaru (天若丸)** and log boundary/knowledge-constraint behavior.
