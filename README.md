<div align="center">

<img src="assets/header.svg" alt="Abhishek: Turning ideas into working code" width="100%"/>

**B.E. Computer Science & Engineering · MVJCE, Bangalore · Class of 2027**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abhishek--hassan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhishek-hassan)
![Open to](https://img.shields.io/badge/Open%20to-Internships%20%26%20Collabs-40e0be?style=for-the-badge)

</div>

---

## 🧭 The thread through my work

I build software around one question: **can you trust it?**

```mermaid
flowchart LR
    Q(["Can you trust it?"]):::q
    Q --> R["Records<br/>EHR · AcademiChain"]
    Q --> C["Claims<br/>De-Influence"]
    Q --> M["Money<br/>Wander Wallet"]
    Q --> T["Text & Wellbeing<br/>KeyLens · Healing Hub"]
    classDef q fill:#40e0be,stroke:#0b1020,color:#0b1020,font-weight:bold
```

---

## 🚀 Projects (click to expand)

<details>
<summary><b>🎓 AcademiChain</b> — tamper-proof academic credentials</summary>
<br/>

Issues W3C-style Verifiable Credentials using DIDs, signed JSON VCs and an on-chain anchoring contract, so a degree can be verified in seconds and a fake one can't pass.

- **University portal:** generate an issuer DID, issue signed credentials, anchor the hash on-chain
- **Student wallet:** import, export and present credentials (JSON/QR), with selective disclosure
- **Employer verifier:** checks signatures and revocation and shows VALID / REVOKED / INVALID
- **Smart contract:** `DIDRegistry.sol` to register, anchor, revoke and query

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white) ![Hardhat](https://img.shields.io/badge/Hardhat-FFF100?style=flat-square&logoColor=black)

🔗 [View repo](https://github.com/Abhishek14-3/AcademiChain)

</details>

<details>
<summary><b>🏥 EHR System</b> — blockchain + ML health records</summary>
<br/>

Hospital records usually sit in one central database that can be breached or altered. This platform keeps them on a blockchain, shares them only with authorized doctors, and adds ML-based disease risk prediction.

- **Patient portal:** upload records, view history, get AI disease prediction, download reports
- **Doctor portal:** access authorized records, upload prescriptions
- **Blockchain:** Hyperledger Fabric with Go chaincode for immutable records and smart contracts
- **ML:** risk prediction, analytics, preprocessing and model evaluation

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Hyperledger](https://img.shields.io/badge/Hyperledger%20Fabric-2F3134?style=flat-square&logo=hyperledger&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

🔗 [View repo](TODO_EHR_REPO_LINK)

</details>

<details>
<summary><b>🔬 De-Influence</b> — fact-checks health claims from influencers</summary>
<br/>

Pulls health and fitness claims out of text or transcripts, checks them against PubMed and Semantic Scholar, and returns a verdict: *Strong Support, Mixed Evidence, Contradicted, Insufficient Evidence* or *No Health Claim*.

- **Web app:** React + Vite + TypeScript with a glassmorphism UI
- **Chrome extension (MV3):** adds a "Check Claim" button inside YouTube Shorts
- **Supabase Edge Function:** serverless LLM analysis with result caching
- **Local Node server:** run and test the whole pipeline offline

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![Chrome](https://img.shields.io/badge/Chrome%20Extension-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

🔗 [View repo](TODO_DEINFLUENCE_REPO_LINK)

</details>

<details>
<summary><b>💸 Wander Wallet</b> — group travel budget & expense companion</summary>
<br/>

A group trip planner where the numbers always add up: zero-drift minor-unit math, greedy debt simplification (fewer payments to settle up), an AI "Group CFO", and interactive maps.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)

🔗 [View project](https://github.com/Abhishek14-3/Collegeprojects/blob/main/02-wander-wallet-travel-planner)

</details>

<details>
<summary><b>🔑 KeyLens</b> — NLP keyword extractor</summary>
<br/>

Upload a document and get its keywords and key-phrases using TF-IDF, RAKE, TextRank and a custom hybrid algorithm, so you can compare methods side by side.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

🔗 [View project](https://github.com/Abhishek14-3/Collegeprojects/blob/main/01-keylens-keyword-extractor)

</details>

<details>
<summary><b>🌿 Healing Hub</b> — mental wellness companion</summary>
<br/>

A gentle space for emotional well-being: mood tracking, CBT-based journaling (*Soul Scribbles*), cycle tracking (*Luna*), guided breathing, a gratitude garden, weekly insights, a therapist finder, and an AI companion named Sage.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

🔗 [View repo](https://github.com/Abhishek14-3/healing)

</details>

---

## 🛠 Toolbox

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

---

<div align="center">

**Got an idea that needs building?** Let's talk →
[LinkedIn](https://www.linkedin.com/in/abhishek-hassan)

</div>
<!--
**Abhishek14-3/Abhishek14-3** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
