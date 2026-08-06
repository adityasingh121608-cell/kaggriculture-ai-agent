# 🌾 Kaggriculture AI Agent

An autonomous, state-machine-driven agent built for Kaggle's **Kaggriculture** simulation competition.

---

## 📊 Performance & Milestones

| Version | Milestone Strategy | Score |
| :--- | :--- | :--- |
| **v1.0** | Basic Heuristic Baseline | $427.2 |
| **v2.0** | State-Key Mapping & Priority Maintenance | **$2,000.0+** |

---

## ⚙️ Core Architecture

The agent uses a deterministic priority queue to evaluate each in-game turn (720 turns / 30 days total):

1. **State Parsing:** Map real-time state attributes (`money`, `tiles`, `farmer`, `hands`, `market`).
2. **Priority 1 (Hydration & Harvesting):** Identify unwatered crop tiles to prevent weeds and harvest mature produce immediately.
3. **Priority 2 (Labor & Land Expansion):** Scale action capacity by hiring farm hands (`HIRE`) and unlocking new land quadrants (`BUY_LAND`) based on daily cash flow.
4. **Priority 3 (Phase-Aware Seed Engine):**
   - **Days 0–18:** Invest heavily in high-return crops (Tomatoes/Wheat).
   - **Days 19–25:** Reinvest in fast-turnaround crops (Carrots).
   - **Days 26–30:** Cease seed purchases to maximize liquid cash balance.
5. **Priority 4 (Market Liquidation):** Convert inventory to cash flow at optimal price thresholds.

---

## 🚀 Roadmap & Next Steps

- [x] Fix local simulation environment freezes
- [x] Map raw observation state keys (`farms`, `market`, `day`)
- [x] Reach $2,000+ benchmark score
- [ ] Implement A* pathfinding for minimal movement turn cost
- [ ] Implement adversarial market monitoring (track opponent inventory)
