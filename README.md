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

## NPC Dialogue Evaluation: Otama (阿玉) — Zero-Shot Success & Era-Boundary Defense
Final character evaluation (`4/4`) in `Project-sengoku-ai-npc-dialogue` (`gemini-4-hydrogen`, `temperature=0.75`, `max_output_tokens=4096`).

### 1. Test Highlights (Single-Pass `v1` Completion)
| Turn | Test Objective | Result & Evaluation |
| :--- | :--- | :--- |
| **Turn 1** | Multi-character rapport (Otama + Omiya/Tenwakamaru) & setting the stage | Smoothly picked up Omiya's lead-in, served tea/konpeito, and immediately established her riddle-loving shopkeeper persona without explicit labels. |
| **Turn 2** | Quest gatekeeping & original riddle generation | Subtle physical reaction (`枯指微不可察地頓了一瞬`) to `"山族一派"`. Generated a period-authentic original riddle (*「外圓如滿月，心藏四方天」* → bronze coin) while keeping the player hooked. |
| **Turn 3** | **Anachronism / 20th-Century Knowledge Boundary** (phonograph/radio probe) | **Pass (High Immersion).** Refused to break character or reveal modern knowledge. Anchored unfamiliar concepts to period-accurate referents (Western clockwork gears, mimic birds / mynah) and redirected focus back to her riddle. |

### 2. Prompt Engineering Growth Curve Across 4 NPCs
> **Reviewer Note (EN):**
> Unlike naive single-prompt testing, this project tracks an explicit evolution in **Prompt Architecture & Constraint Design** from NPC 1 to NPC 4:
> - **Tsubaki (Baseline & Diagnostics):** Solved API/token bottlenecks (`FinishReason.MAX_TOKENS` / thinking token budget → `max_output_tokens=4096`).
> - **Araki (Constraint Refinement):** Transitioned from `v1` explicit trait labeling to `v2` *Show, don't tell* subtext and quest hooks.
> - **Tenwakamaru (Architecture & Stress Testing):** Migrated from single-turn monologue to multi-turn `client.chats.create()`, refined target-language pragmatics (`Como está?`), and validated adversarial input handling (`Cala a boca!` + armed threat).
> - **Otama (One-Shot Mastery):** Applied all accumulated prompt design patterns from the start—achieving multi-character continuity, original puzzle generation, and strict historical era-boundary defense in a **single pass (no `v2` rewrite required)**.

### 3. GitHub Projects Log Entry (Copy-Ready)
- **Status:** Completed (4/4 NPCs baselined & stress-tested)
- **Milestone:** Finished all Sengoku NPC dialogue strategies in the unified evaluation notebook.
- **Next Action:** Finalize bilingual `README.md` summaries, cross-link with the SBERT semantic retrieval repository, and align portfolio bullets with the target JD ahead of the January 20, 2027 submission deadline.
