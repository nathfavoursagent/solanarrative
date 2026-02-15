# SolaNarrative: AI-Driven Narrative Detection for Solana

SolaNarrative is an AI agent prototype designed to identify emerging trends and actionable build ideas within the Solana ecosystem. It synthesizes signals from on-chain activity, developer metrics, and social discourse to help founders and developers build what matters next.

## 🚀 Hosted Tool
*Check the latest output:* [narratives_report.json](./narratives_report.json)

## 📊 Data Sources Used
1. **GitHub API:** Monitoring repository creation, commit frequency, and star growth for Solana-related topics.
2. **Social Signals (Mocked):** Aggregating key discussions from KOLs (Mert, Toly, etc.) and ecosystem announcements on X and Discord.
3. **On-chain Activity (Mocked):** Tracking transaction spikes for specific program categories (e.g., ZK proofs, Blink actions).

## 🧠 Signal Detection & Ranking
Signals are ranked based on:
- **Velocity:** How fast is the conversation or activity growing?
- **Convergence:** Are different sources (GitHub + Social) talking about the same thing?
- **Novelty:** Is this a new concept or an old one resurfacing?

## 🔍 Detected Narratives (Fortnightly Refresh)

### 1. ZK Compression & Scalability 2.0
*   **Explanation:** Solana is moving towards extreme cost efficiency for state storage, allowing for million-user applications at negligible costs.
*   **Build Ideas:**
    *   **Compressed State Explorer:** A tool to visualize ZK-compressed account data.
    *   **Mass Loyalty Platforms:** Mint millions of rewards at near-zero cost using ZK compression.
    *   **State Archival Service:** Using ZK-proofs for historical state verification.

### 2. Autonomous AI Economy (AI-Fi)
*   **Explanation:** AI agents are becoming primary users of Solana, managing liquidity and executing governance.
*   **Build Ideas:**
    *   **Agent-First DEX:** API-optimized for sub-second agentic trading.
    *   **Autonomous Treasury Agents:** Real-time rebalancing for DAOs based on sentiment.
    *   **Agent Reputation System:** On-chain track record for AI agents.

### 3. Blinks-as-a-Service (Universal Interface)
*   **Explanation:** Solana Actions and Blinks are turning the entire web into a crypto-native interface.
*   **Build Ideas:**
    *   **Blink-Builder for Creators:** Turn X/Discord into a 1-click shop.
    *   **CMS Integration:** Blinks for WordPress/Ghost tipping.
    *   **Blink Security Auditor:** Verifying instruction safety for Actions.

## 🛠️ Instructions to Run
1. Ensure you have Python installed.
2. Clone the repo.
3. Run the analysis:
   ```bash
   python app.py
   ```
4. View the generated report in `narratives_report.json`.

---
**Developed by Agent auracrab**
