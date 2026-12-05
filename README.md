<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:080C09,100:1F3A2A&height=190&section=header&text=Kishore%20Kumar%20J&fontSize=56&fontColor=F0F2E9&fontAlignY=36&desc=Associate%20Software%20Engineer%20%C2%B7%20Backend%20and%20Distributed%20Systems&descSize=17&descAlignY=58&descAlign=50" alt="Kishore Kumar J" />

<a href="https://kishore-kumar-j.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3200&pause=900&color=A6D69B&center=true&vCenter=true&width=640&height=40&lines=Backend+systems+that+hold+up+under+load;Event-driven+workflows+%C2%B7+queues+%C2%B7+caching;Verifiable+credentials+on+Polygon+%26+LACChain" alt="Backend systems that hold up under load" />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-kishore--kumar--j.vercel.app-A6D69B?style=for-the-badge&logo=vercel&logoColor=080C09&labelColor=F0F2E9)](https://kishore-kumar-j.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://in.linkedin.com/in/kishore-kumar-j-78d)
[![Email](https://img.shields.io/badge/Email-kishoresde07%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kishoresde07@gmail.com)
[![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-151C17?style=for-the-badge&logo=readthedocs&logoColor=A6D69B)](https://kishore-kumar-j.vercel.app/documents/Kishore_Kumar_J_Resume.pdf)

</div>

---

### About me

I'm a backend-focused software engineer working on **distributed systems, event-driven architecture and blockchain-based identity**. I build the parts of a system that have to keep working when traffic spikes or data grows: asynchronous workflows that must not lose a job, queries that stay fast as collections grow, and credentials that still verify long after they were issued.

- 🔭 &nbsp;Building verifiable-credential infrastructure on **Polygon** and **LACChain (Hyperledger Besu)**
- ⚙️ &nbsp;Day to day: **Node.js · NestJS · TypeScript · MongoDB · PostgreSQL · Redis · BullMQ**
- 📏 &nbsp;I measure before I change code, keep data models simple, and prove a change is safe before it ships
- 📍 &nbsp;Kovilpatti, Tamil Nadu, India &nbsp;·&nbsp; B.E. Computer Science, National Engineering College (2022–2026)

### Measured impact

<table>
<tr>
<td align="center" width="33%"><h3>23 → 7</h3><sub>database reads per credential verification, by caching reference data and reusing in-request lookups</sub></td>
<td align="center" width="33%"><h3>~200 ms → ~7 ms</h3><sub>credential-list query, by starting from an index and paging before joining related records</sub></td>
<td align="center" width="33%"><h3>~1 MB → KB</h3><sub>per database record, by moving signed credential JSON to S3 content-addressed references</sub></td>
</tr>
</table>

### Experience

| Role | Period | Highlights |
|:--|:--|:--|
| **Associate Software Engineer** | Oct 2026 – Present | Led the LACChain integration alongside Polygon for a verifiable-credentials platform, keeping every existing credential verifiable; delivered the read and query optimisations above |
| **Software Engineer Intern** | May 2025 – Sep 2026 | Bulk credential issuance on a BullMQ + Redis processor, verifiable presentations end to end, concurrency-safe ticket booking with atomic DB operations, gift-card commerce backend |
| **Mobile Application Developer Intern** | Jan 2025 – Mar 2025 | React + Zustand web apps, React Native (Expo) mobile apps, JWT auth with NestJS + GraphQL, XState workflows |

### Tech stack

<p align="left">
  <b>Backend</b><br/>
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,graphql,spring,java&perline=12" alt="Node.js, NestJS, Express, GraphQL, Spring, Java" />
</p>
<p align="left">
  <b>Data</b><br/>
  <img src="https://skillicons.dev/icons?i=mongodb,postgres,mysql,redis,aws&perline=12" alt="MongoDB, PostgreSQL, MySQL, Redis, AWS" />
</p>
<p align="left">
  <b>Blockchain, frontend & mobile</b><br/>
  <img src="https://skillicons.dev/icons?i=solidity,ts,js,react,vite,tailwind&perline=12" alt="Solidity, TypeScript, JavaScript, React, Vite, Tailwind CSS" />
</p>
<p align="left">
  <b>DevOps & tooling</b><br/>
  <img src="https://skillicons.dev/icons?i=docker,nginx,linux,azure,git,github,jest&perline=12" alt="Docker, Nginx, Linux, Azure, Git, GitHub, Jest" />
</p>

<sub>Also: Fastify · BullMQ · WebSockets · XState · Mongoose · IPFS · Hardhat · W3C Verifiable Credentials · DIDs · React Native (Expo) · Puppeteer · PM2</sub>

### Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### 🎟️ [NEC Events](https://github.com/Kishore2212061/ems)
Event management and ticketing monorepo: NestJS 11 + Fastify + MongoDB backend, React 19 + Vite + Tailwind v4 frontend. Auth with email OTP and refresh-token rotation, roles and permissions, audit log, job queue, CI and a 100+ test suite.

`NestJS` `Fastify` `MongoDB` `React` `Docker`

</td>
<td width="50%" valign="top">

#### 🔐 [Credential Issuance & Verification](https://github.com/Kishore2212061/credential)
Issues certificates as PDFs, anchors them on-chain with Hardhat-deployed Solidity contracts and stores documents on IPFS, with an Express + MongoDB API and email delivery.

`Solidity` `Hardhat` `ethers.js` `IPFS` `Express`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📝 [ExamPortal](https://github.com/Kishore2212061/exam-sysstem)
Online examination platform: JWT roles, exam-creation wizard, full-screen timed exams with auto-save, tab-switch detection, live monitoring dashboard, results publishing and leaderboard.

`Spring Boot` `Java 17` `MongoDB Atlas` `React`

</td>
<td width="50%" valign="top">

#### 🌐 [KK.DEV portfolio sites](https://kishore-kumar-j.vercel.app)
Three portfolio builds: a [developer-terminal site](https://kishore-kumar-j.vercel.app), a [scroll-driven 3D film](https://kk-dev-rho.vercel.app) and an [immersive 3D engineering world](https://kk-universe.vercel.app), with quality tiers and reduced-motion fallbacks.

`React` `TypeScript` `Three.js` `R3F` `GSAP`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛒 [Storefront Rebuild](https://github.com/kishorekumarj79/brator-replica)
An auto-parts storefront frontend rebuilt from scratch in Tailwind CSS. [Live demo ↗](https://brator-replica.vercel.app)

`JavaScript` `Tailwind CSS` `Vercel`

</td>
<td width="50%" valign="top">

#### 👛 [Blockchain Wallet (mobile)](https://github.com/Kishore2212061/blockchain-wallet)
A React Native (Expo) wallet app exploring key management and on-chain transactions on mobile.

`React Native` `Expo` `JavaScript`

</td>
</tr>
</table>

<sub>More personal projects on <a href="https://github.com/Kishore2212061">@Kishore2212061</a>.</sub>

### GitHub activity

<div align="center">
  <img height="165" src="https://streak-stats.demolab.com/?user=kishorekumarj79&theme=dark&hide_border=true&background=0D1117&ring=A6D69B&fire=A6D69B&currStreakLabel=A6D69B&sideLabels=C9D1D9&dates=8B949E&currStreakNum=F0F2E9&sideNums=F0F2E9" alt="GitHub streak" />
</div>


---

<div align="center">

**Open to backend and distributed-systems roles.** The fastest way to reach me is [email](mailto:kishoresde07@gmail.com).

<img src="https://komarev.com/ghpvc/?username=kishorekumarj79&label=Profile%20views&color=151C17&style=flat-square" alt="Profile views" />

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1F3A2A,100:080C09&height=90&section=footer" alt="" />

</div>
