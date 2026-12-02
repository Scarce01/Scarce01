<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/banner-dark-m.png">
  <source media="(max-width: 700px)" srcset="assets/banner-light-m.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img alt="Xu Zi Yu. Quantum and classical methods for the failures that rarely happen." src="assets/banner-light.png">
</picture>

Mechanical Engineering at Universiti Malaya, Dean's List. I work on rare-event risk: the joint failures that plain Monte Carlo almost never samples, and the systems that have to price or survive them. I use quantum methods where they can be tested against a classical baseline, and classical ones everywhere else.

I work part-time as an AI & ML engineer at Huntier. Outside work I build BunkerGuard AI and run operations for Quantum Wings (量子之翼), a quantum literacy group for schools and universities. I have taught VQE and QSVM in Qiskit at IBM Qiskit Fall Fest in Singapore, run with the NUS, NTU and SMU quantum clubs, and co-presented a quantum finance session at Qiskit Fall Fest Malaysia.

### Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://adb-quantum-challenge.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/joint-tail-dark.jpg"><img src="assets/joint-tail-light.jpg" width="100%" alt="Drawing: two mountain ranges, their loss curves, and the shared tail where both fail at once"></picture></a>

**Joint-Tail** · [site](https://adb-quantum-challenge.vercel.app) · [repo](https://github.com/CL0908/adb-quantum-challenge)<br>ADB Quantum Innovation Challenge, with Tan Chun Loong. Both Central Asian disaster bonds exhausted together: about 1 in 31,600. A quantum stage would need hardware 1.4×10⁶ to 1.7×10⁸ times faster to win.
</td>
<td width="50%" valign="top">
<a href="https://scarce01.github.io"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/qcontagion-dark.jpg"><img src="assets/qcontagion-light.jpg" width="100%" alt="Drawing: a shock spreading through a network of Southeast Asian markets"></picture></a>

**QContagion** · [live demo](https://scarce01.github.io) · SEA Quantathon 2026, Vietnam<br>Honorable Mention, top 8, as one of six Malaysian representatives. A Hawkes contagion model for ASEAN markets; three quantum parts were each benchmarked against a classical baseline, and the Hawkes core won. The demo runs on synthetic data; the engine code is private.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://bunkerguard-ai.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/bunkerguard-dark.jpg"><img src="assets/bunkerguard-light.jpg" width="100%" alt="Drawing: a bunker barge fuelling a ship, with the flow meter compared against the delivery note"></picture></a>

**BunkerGuard AI** · [site](https://bunkerguard-ai.vercel.app) · private<br>SuperAI NEXT 2026, Singapore: one of five winning teams. Checks bunker delivery notes against mass-flow-meter data and flags discrepancies, with a six-stage agent pipeline and blockchain-notarised records.
</td>
<td width="50%" valign="top">
<a href="https://qu3ee-chainlink-proof.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/qu3ee-dark.jpg"><img src="assets/qu3ee-light.jpg" width="100%" alt="Drawing: an intruder touches a decoy wallet and three exchange vaults lock at once"></picture></a>

**Qu3ee** · [proof page](https://qu3ee-chainlink-proof.vercel.app)<br>TOKEN2049 Origins Hackathon, Chainlink CRE track, team of five. A touched decoy wallet freezes the exchange vaults on chain in about 10 s; the evidence trail traces one address to all 51 FBI-listed Bybit wallets.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Scarce01/VQE-TUTORIAL"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/vqe-dark.jpg"><img src="assets/vqe-light.jpg" width="100%" alt="Drawing: an H₂ molecule, a two-qubit circuit and an energy curve settling to its minimum"></picture></a>

**VQE tutorial** · [repo](https://github.com/Scarce01/VQE-TUTORIAL)<br>The H₂ ground state in Qiskit, step by step: Hamiltonian, Jordan–Wigner mapping, variational loop, then a check against the exact energy.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Scarce01/flood_rescue_robot"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/flood-dark.webp"><img src="assets/flood-light.webp" width="100%" alt="Line drawing of the flood rescue boat turning slowly, rendered from its SolidWorks model"></picture></a>

**Flood rescue robot** · [repo](https://github.com/Scarce01/flood_rescue_robot)<br>Twin-hull autonomous boat, drawn from my SolidWorks assembly: life-jacket box and lights in amber. It finds stranded people, drops a buoyancy aid and reports their position.
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fs-car-dark.webp"><img src="assets/fs-car-light.webp" width="100%" alt="Line drawing of the UM Racing Formula Student car turning slowly; the body panels are traced in amber"></picture>

**UM Racing, Formula Student Malaysia 2026** · champion team<br>As head of body panel I led the body geometry, its CFD validation and the carbon fibre and fibreglass layup, and coordinated packaging with the chassis and electrical teams. Body panels in amber.
</td>
</tr>
</table>

### More private work

The code is private because of licensed data, competition rules or partner terms. I can walk through any of it.

- **ADIA Lab Structural Break Challenge.** Online detection of regime breaks in streaming time series. The breaks turned out to be weak changes in dispersion that show in the tails, so the model works on AR residuals with per-series calibration. Rank 64 of 1,217 on the live leaderboard; 40 experiments logged, failed ones included.
- **Aurelius.** An XAU/USD trading system, run on a demo account: a three-tier reinforcement-learning hierarchy (SAC for direction, PPO for tactics, an execution agent; 380K parameters, under 10 ms inference), a seven-state HSMM regime detector and a FinBERT news ensemble.
- **MCP server for MetaTrader 5.** Over 60 tools that let an LLM agent run multi-timeframe analysis and order-flow checks and manage live positions, with three tiers of persistent memory.

### Tools

`Qiskit` `Python` `PyTorch` `NumPy/SciPy` `LightGBM` `TypeScript` `React` `Next.js` `three.js` `FastAPI` `PostgreSQL` `SolidWorks` `ANSYS Fluent` `MATLAB` `Blender`

### The past year, in commits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-3d-contrib/city-dark.svg">
  <img alt="Contribution calendar drawn as a 3D city" src="profile-3d-contrib/city-light.svg">
</picture>
<br><br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Scarce01/Scarce01/output/snake-dark.svg">
  <img alt="A snake crossing the contribution grid" src="https://raw.githubusercontent.com/Scarce01/Scarce01/output/snake-light.svg">
</picture>

[Portfolio](https://xuziyuportfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/xuziyu126/)
