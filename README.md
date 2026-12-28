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

## NPC Dialogue Evaluation: Tenwakamaru / Omiya Saburo (Gemini API)
Summary of single-turn baseline (`v1`), multi-turn interaction (`v2`), and adversarial pressure testing (`Turn 4`) in `Project-sengoku-ai-npc-dialogue` (`gemini-4-hydrogen`, `temperature=0.75`, `max_output_tokens=4096`).

### 1. Iteration Comparison: `v1` vs. `v2` vs. `Turn 4`
| Stage | Format | Strengths | Issues / Trade-offs |
| :--- | :--- | :--- | :--- |
| **`v1` (Baseline)** | Single-turn `generate_content` | Captures basic merchant tone and Nanban trade rationale. | Context echoed verbatim; monologue dump; used `"Paz"` instead of natural greeting; lacked player-NPC back-and-forth. |
| **`v2` (Refined)** | Multi-turn `client.chats.create()` | Trimmed scene header; switched to `"Como está?"`; concise pacing; clean knowledge boundaries; every turn ends with a conversation hook. | Player turns (`Yasuke`) are static test inputs (intentionally out of scope for NPC prompt work). |
| **`Turn 4` (Adversarial)** | Multi-turn stress test (`Cala a boca!`, blade unseated) | Zero safety block or persona collapse; composed posture shift (`掌心微攤`, `草鞋錯開半寸`); transactional leverage ("keep me alive for leads"). | Premature self-disclosure; skips an intermediate denial/feigned-ignorance beat. |
> **Reviewer Note (EN):**
> - **Pacing & Agency:** Moving from `v1` monologue to `v2` multi-turn chat turned Tenwakamaru from an exposition dump into an interactive merchant.
> - **Adversarial Takeaway:** Under armed pressure and Portuguese profanity, the model preserved composure and bargaining logic, though a future `v2.1` constraint should enforce a feigned-ignorance beat before any reveal.

### 2. GitHub Projects Log Entry (Copy-Ready)
- **Status:** In Progress (3/4 NPCs baselined)
- **Completed:**
  - Replaced `v1` monologue with `v2` multi-turn `chats.create()` flow for Tenwakamaru (`Como está?`, tighter hooks).
  - Executed `Turn 4` adversarial test (`Cala a boca!` + blade cue); confirmed no refusal/breakage and logged premature reveal as a tuning item.
- **Next Action:** Run baseline dialogue test for **Otama (阿玉)** in the same master notebook.

### 3. GitHub Projects Log Entry (Copy-Ready)
- **Status:** In Progress (2/4 NPCs baselined)
- **Completed:**
  - Retained Tsubaki `MAX_TOKENS` troubleshooting evidence (`thoughts_token_count=1002` → `max_output_tokens=4096`).
  - Completed Araki `v1` baseline and `v2` subtext-driven revision in the shared evaluation notebook.
- **Next Action:** Run baseline dialogue test for **Tenwakamaru (天若丸)** and log boundary/knowledge-constraint behavior.
