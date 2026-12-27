<div align="center">

<img src="assets/hero-banner.svg" alt="Dineshkumar M — AI and Full Stack Developer, Embedded Systems Enthusiast, Electronics and Communication Engineering Student" width="100%" />

<br />

<p>
  <a href="#about">About</a> &nbsp;&middot;&nbsp;
  <a href="#selected-work">Selected Work</a> &nbsp;&middot;&nbsp;
  <a href="#technical-stack">Stack</a> &nbsp;&middot;&nbsp;
  <a href="#experience-and-recognition">Experience</a> &nbsp;&middot;&nbsp;
  <a href="#verified-credentials">Credentials</a> &nbsp;&middot;&nbsp;
  <a href="#github-activity">Activity</a> &nbsp;&middot;&nbsp;
  <a href="#connect">Connect</a>
</p>

<p>
  <a href="mailto:dineshguru0609@gmail.com">
    <img src="https://img.shields.io/badge/Email-dineshguru0609%40gmail.com-111827?style=flat-square&logo=gmail&logoColor=E09F5A&labelColor=0D1117" alt="Email Dineshkumar M" />
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/dineshkumar-m-9a6ba2312">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-111827?style=flat-square&labelColor=0A66C2" alt="LinkedIn Profile" />
  </a>
  &nbsp;
  <a href="https://leetcode.com/u/dinesh37518/">
    <img src="https://img.shields.io/badge/LeetCode-dinesh37518-111827?style=flat-square&logo=leetcode&logoColor=E09F5A&labelColor=0D1117" alt="LeetCode Profile" />
  </a>
  &nbsp;
  <a href="https://github.com/dinesh37518/CERTIFICATIONS">
    <img src="https://img.shields.io/badge/Credentials-Certificate%20Vault-111827?style=flat-square&logo=github&logoColor=34D399&labelColor=0D1117" alt="Certifications Repository" />
  </a>
</p>

</div>

<br />

<a id="about"></a>

## About

I am **Dineshkumar M**, an Electronics and Communication Engineering undergraduate at **V.S.B Engineering College, Karur**. My engineering work sits at the intersection of **artificial intelligence**, **full-stack software**, **embedded firmware**, and **semiconductor-focused computer vision** — turning hardware-software problems into verifiable, structured tools rather than black-box demos.

- **Core Focus:** AI &amp; Intelligent Systems &nbsp;&middot;&nbsp; Backend &amp; Full Stack Engineering &nbsp;&middot;&nbsp; Embedded Firmware &amp; Hardware Verification
- **Hardware &amp; ECE Interests:** VLSI &amp; Digital Design &nbsp;&middot;&nbsp; Internet of Things &nbsp;&middot;&nbsp; Computer Vision &nbsp;&middot;&nbsp; Wireless &amp; Computer Networks
- **Current Practice:** Designing evidence-driven engineering platforms, refining DSA problem solving in Java, and exploring isolated simulation workflows for microcontrollers.

<br />

<img src="assets/focus-domains.svg" alt="Core Engineering Domains: AI and Computer Vision, Full Stack and Backend, Embedded and Firmware, VLSI and Connected IoT" width="100%" />

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

<a id="selected-work"></a>

## Selected Work

Engineering builds verified directly against their source repositories. **Personal repositories** are presented first, followed by **collaborative and team projects** with honest ownership attribution.

### Personal Engineering Projects

<table>
  <tr>
    <td width="46%" valign="middle">
      <a href="https://github.com/dinesh37518/AI-Powered-Embedded-Firmware-Analysis-Debugging-System-Connection-Verification-Platform">
        <img src="assets/projects/semiconai.svg" alt="SemiconAI architecture schematic showing 6-MCU catalog, static firmware analysis, KiCad verification, and isolated Docker simulation worker" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <sub><strong>PROJECT 01 &nbsp;&middot;&nbsp; PERSONAL &nbsp;&middot;&nbsp; PRIVATE REPOSITORY</strong></sub>
      <h3>SemiconAI — Firmware Analysis &amp; Verification Platform</h3>
      <p>
        An evidence-driven embedded engineering workbench built around strict epistemic labels (<code>VERIFIED</code>, <code>SUSPECTED</code>, <code>USER_CONFIRMED</code>, <code>UNKNOWN</code>) to connect firmware, schematics, board photos, and isolated MCU simulation without unverified guesses.
      </p>
      <ul>
        <li><strong>Firmware &amp; Hardware Verification:</strong> Curated 6-MCU catalog (STM32F407VG, STM32F401RE, STM32F103C8, ATmega328P, RP2040, ESP32-WROOM-32), static C/C++ analysis (Clang, cppcheck, GCC, embedded rules), native KiCad netlist parsing, and <code>kicad-cli</code> validation.</li>
        <li><strong>Evidence &amp; Correction Loop:</strong> Phase 09 Evidence &amp; Consistency Graph, multimodal visual board inspection, Gemini-assisted clarification, approval-gated patch synthesis, and revalidation delta tracking.</li>
        <li><strong>Isolated Simulation (Phase 13.1):</strong> Ephemeral <code>--network=none</code>, read-only non-root Docker worker (<code>arm-none-eabi-gcc</code> + Renode 1.17.1, <code>avr-gcc</code> + SimAVR 1.6) returning <code>Simulated</code> epistemic results only.</li>
      </ul>
      <p>
        <code>Python</code> <code>FastAPI</code> <code>React 18</code> <code>TypeScript</code> <code>Supabase RLS</code> <code>Docker</code> <code>Renode</code> <code>SimAVR</code> <code>KiCad CLI</code> <code>Gemini API</code>
      </p>
      <p>
        <strong>Status:</strong> Active multi-phase build (Phases 00–13.1 implemented; 18 SQL migrations) &nbsp;&middot;&nbsp;
        <a href="https://github.com/dinesh37518/AI-Powered-Embedded-Firmware-Analysis-Debugging-System-Connection-Verification-Platform">Repository</a> <sub>(Private — access required)</sub>
      </p>
    </td>
  </tr>
  <tr>
    <td width="54%" valign="top">
      <sub><strong>PROJECT 02 &nbsp;&middot;&nbsp; PERSONAL &nbsp;&middot;&nbsp; PUBLIC REPOSITORY</strong></sub>
      <h3>RESTORE AI — Semiconductor Inspection Image Restoration</h3>
      <p>
        A PyTorch image restoration and 2&times; super-resolution pipeline built for the <strong>Semicon Hackathon</strong>, targeting noise, blur, and degradation in grayscale or RGB semiconductor inspection imagery (<code>128&times;128 &rarr; 256&times;256</code>).
      </p>
      <ul>
        <li><strong>Dual Restoration Models:</strong> Factory-selectable <code>UNetSR</code> (residual blocks with SE-style channel attention and skip connections) and <code>LightweightESRGAN</code> (RRDBNet), both using <code>PixelShuffle</code> 2&times; upsampling and global residual learning.</li>
        <li><strong>Composite Training Objective:</strong> Weighted <code>Charbonnier + SSIM</code> loss with optional VGG perceptual term, AdamW optimizer, CosineAnnealingLR scheduler, TensorBoard and CSV metrics logging.</li>
        <li><strong>Evaluation &amp; Data Pipeline:</strong> Synthetic speckle, downsampling, and Gaussian noise generator for reproducible testing, plus PSNR/SSIM evaluation scripts outputting comparison grids and pixel-intensity histograms.</li>
      </ul>
      <p>
        <code>Python</code> <code>PyTorch</code> <code>Torchvision</code> <code>NumPy</code> <code>OpenCV</code> <code>scikit-image</code> <code>SciPy</code> <code>Matplotlib</code> <code>TensorBoard</code>
      </p>
      <p>
        <strong>Status:</strong> Working hackathon prototype &nbsp;&middot;&nbsp;
        <a href="https://github.com/dinesh37518/AI-BASED-IMAGE-RESTORATION-FOR-SEMICONDUCTOR-INSPECTION-SEMICON-HACKATHON">Repository</a>
      </p>
    </td>
    <td width="46%" valign="middle">
      <a href="https://github.com/dinesh37518/AI-BASED-IMAGE-RESTORATION-FOR-SEMICONDUCTOR-INSPECTION-SEMICON-HACKATHON">
        <img src="assets/projects/restore-ai.svg" alt="RESTORE AI schematic illustrating noisy 128x128 input passing through UNetSR or RRDB PixelShuffle 2x network to restored 256x256 output" width="100%" />
      </a>
    </td>
  </tr>
</table>

<br />

### Collaborative &amp; Team Projects

<table>
  <tr>
    <td width="46%" valign="middle">
      <a href="https://github.com/praveena507/Loop">
        <img src="assets/projects/loop.svg" alt="Loop multi-portal architecture linking Landing, Customer, and Admin portals to Express API, Gemini triage, and 15-table Supabase schema" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <sub><strong>PROJECT 03 &nbsp;&middot;&nbsp; COLLABORATIVE &nbsp;&middot;&nbsp; CO-AUTHORED</strong></sub>
      <h3>Loop — AI-Powered Grievance &amp; Resolution Platform</h3>
      <p>
        A multi-portal customer feedback and grievance intelligence system co-authored with Sai Praveena in <a href="https://github.com/praveena507/Loop"><code>praveena507/Loop</code></a> (verified contributor history: 38 commits by <code>@dinesh37518</code>, 1 by <code>@praveena507</code>).
      </p>
      <ul>
        <li><strong>Three Decoupled Portals:</strong> Separate Landing Gateway, Customer/User Portal, and Admin &amp; Analyst Workbench powered by a shared Express REST API.</li>
        <li><strong>Intelligent Triage &amp; Workflows:</strong> Google Gemini-assisted triage and solution drafting, JWT + RBAC guards, inter-department queues, SLA analytics, EmailJS notifications, and CSV exports.</li>
        <li><strong>Relational Persistence:</strong> 15-table schema supporting SQLite local workflows and Supabase synchronization.</li>
      </ul>
      <p>
        <code>React 19</code> <code>Vite 6</code> <code>Tailwind CSS v4</code> <code>Node.js</code> <code>Express 4</code> <code>Gemini API</code> <code>Supabase</code> <code>SQLite</code> <code>Vercel</code> <code>Render</code>
      </p>
      <p>
        <strong>Status:</strong> Deployed &nbsp;&middot;&nbsp;
        <a href="https://github.com/praveena507/Loop">Repository</a> &nbsp;&middot;&nbsp;
        <a href="https://landing-portal-gupr.vercel.app">Landing Portal</a> &nbsp;&middot;&nbsp;
        <a href="https://user-portal-8vee-1.vercel.app/">User Portal</a> &nbsp;&middot;&nbsp;
        <a href="https://admin-analyst-portal-1.vercel.app/">Admin Portal</a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="54%" valign="top">
      <sub><strong>PROJECT 04 &nbsp;&middot;&nbsp; TEAM PROJECT &nbsp;&middot;&nbsp; HOSTED BY @anguabishek17</strong></sub>
      <h3>SATQUERY-AI — Satellite Geospatial Analysis Platform</h3>
      <p>
        A collaborative team platform built by <strong>Team SatNexus</strong> for Smart India Hackathon (<strong>SIH26167</strong>), hosted in <a href="https://github.com/anguabishek17/SATQUERY-AI"><code>anguabishek17/SATQUERY-AI</code></a>. Listed here as team work — I am not the repository owner or sole author, and public Git commits are recorded under the repository owner account.
      </p>
      <ul>
        <li><strong>8-Stage Grounded Pipeline:</strong> Routes natural-language geospatial queries to specialist tools, producing structured Evidence JSON before generating validated domain explanations.</li>
        <li><strong>Detection &amp; Fusion:</strong> Tiled <code>DeepLabV3+</code> and SpaceNet YOLO building segmentation, physical area/density calculations (m&sup2;, ha, km&sup2;), 7-feature road suppression for water masking, bi-temporal change detection, and Optical + SAR fusion with Lee despeckling.</li>
        <li><strong>GIS Outputs &amp; Console:</strong> React 18 + Leaflet/MapLibre mission console with GeoJSON vector layer export, automated PDF reporting (<code>FPDF2</code>), and regression test suites.</li>
      </ul>
      <p>
        <code>Python</code> <code>FastAPI</code> <code>PyTorch</code> <code>OpenCV</code> <code>Rasterio</code> <code>GDAL</code> <code>DeepLabV3+</code> <code>React 18</code> <code>Leaflet</code> <code>Docker</code>
      </p>
      <p>
        <strong>Status:</strong> Team hackathon repository &nbsp;&middot;&nbsp;
        <a href="https://github.com/anguabishek17/SATQUERY-AI">Repository</a>
      </p>
    </td>
    <td width="46%" valign="middle">
      <a href="https://github.com/anguabishek17/SATQUERY-AI">
        <img src="assets/projects/satquery-ai.svg" alt="SATQUERY-AI orbital scan schematic depicting AOI polygon, building footprint detection, Optical and SAR fusion, GeoJSON and PDF reporting" width="100%" />
      </a>
    </td>
  </tr>
</table>

<details>
  <summary><strong>Additional Public Repositories</strong> &nbsp;&mdash;&nbsp; 5 supporting projects in AI, full-stack systems, and Java DSA</summary>
  <br />

  | Repository | Summary | Primary Stack | Links |
  | :--- | :--- | :--- | :--- |
  | **[krikbuzz-live](https://github.com/dinesh37518/krikbuzz-live)** | Real-time cricket platform with sequence-fenced scorecards, leader-coordinated sync, moderated fan chat, and grounded Ask AI. | Python, FastAPI, React 19, TypeScript, Supabase, Redis | [Live](https://krikbuzz-live-8r3e.vercel.app) &middot; [Repo](https://github.com/dinesh37518/krikbuzz-live) |
  | **[LOG-FILE-ANALYSER](https://github.com/dinesh37518/LOG-FILE-ANALYSER)** | Log file anomaly explainer for AI-assisted root-cause analysis and observability workflows. | TypeScript, React 19, Node.js, ChromaDB, PostgreSQL, Gemini | [Live](https://log-anomaly-explainer-frontend.vercel.app/) &middot; [Repo](https://github.com/dinesh37518/LOG-FILE-ANALYSER) |
  | **[MEMORYVERSE-AI-PROJECT](https://github.com/dinesh37518/MEMORYVERSE-AI-PROJECT)** | Digital identity, document vault, and multi-tenant placement AI platform. | TypeScript, React, Supabase, Render, Vercel | [Live](https://memoryverse-ai-project.vercel.app) &middot; [Repo](https://github.com/dinesh37518/MEMORYVERSE-AI-PROJECT) |
  | **[Skillverse](https://github.com/dinesh37518/Skillverse)** | Multi-portal learning platform with backend service, admin/educator/student web portals, and Dart mobile client. | TypeScript, Python, Dart, PLpgSQL | [Repo](https://github.com/dinesh37518/Skillverse) |
  | **[LEETCODE-PLACEMENT](https://github.com/dinesh37518/LEETCODE-PLACEMENT)** | Organized vault of Java Data Structures &amp; Algorithms and LeetCode solutions across arrays, matrices, and strings. | Java 17+ | [Repo](https://github.com/dinesh37518/LEETCODE-PLACEMENT) |

</details>

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

<a id="technical-stack"></a>

## Technical Stack

Technologies verified across public/private repositories, coursework, and certificates — no arbitrary skill percentages or self-assigned ratings.

| Domain | Technologies |
| :--- | :--- |
| **Programming** | ![C](https://img.shields.io/badge/C-111827?style=flat-square&logo=c&logoColor=CBD5E1&labelColor=0D1117) ![C++](https://img.shields.io/badge/C%2B%2B-111827?style=flat-square&logo=cplusplus&logoColor=38BDF8&labelColor=0D1117) ![Python](https://img.shields.io/badge/Python-111827?style=flat-square&logo=python&logoColor=E09F5A&labelColor=0D1117) ![Java](https://img.shields.io/badge/Java-111827?style=flat-square&logo=openjdk&logoColor=E09F5A&labelColor=0D1117) ![TypeScript](https://img.shields.io/badge/TypeScript-111827?style=flat-square&logo=typescript&logoColor=38BDF8&labelColor=0D1117) ![JavaScript](https://img.shields.io/badge/JavaScript-111827?style=flat-square&logo=javascript&logoColor=E09F5A&labelColor=0D1117) ![SQL](https://img.shields.io/badge/SQL-111827?style=flat-square&logo=postgresql&logoColor=38BDF8&labelColor=0D1117) |
| **Web &amp; Backend** | ![React](https://img.shields.io/badge/React-111827?style=flat-square&logo=react&logoColor=38BDF8&labelColor=0D1117) ![HTML5](https://img.shields.io/badge/HTML5-111827?style=flat-square&logo=html5&logoColor=E09F5A&labelColor=0D1117) ![CSS3](https://img.shields.io/badge/CSS3-111827?style=flat-square&logo=css&logoColor=38BDF8&labelColor=0D1117) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-111827?style=flat-square&logo=tailwindcss&logoColor=38BDF8&labelColor=0D1117) ![Node.js](https://img.shields.io/badge/Node.js-111827?style=flat-square&logo=nodedotjs&logoColor=34D399&labelColor=0D1117) ![Express](https://img.shields.io/badge/Express-111827?style=flat-square&logo=express&logoColor=CBD5E1&labelColor=0D1117) ![FastAPI](https://img.shields.io/badge/FastAPI-111827?style=flat-square&logo=fastapi&logoColor=34D399&labelColor=0D1117) ![Supabase](https://img.shields.io/badge/Supabase-111827?style=flat-square&logo=supabase&logoColor=34D399&labelColor=0D1117) |
| **AI &amp; Computer Vision** | ![PyTorch](https://img.shields.io/badge/PyTorch-111827?style=flat-square&logo=pytorch&logoColor=E09F5A&labelColor=0D1117) ![OpenCV](https://img.shields.io/badge/OpenCV-111827?style=flat-square&logo=opencv&logoColor=38BDF8&labelColor=0D1117) ![NumPy](https://img.shields.io/badge/NumPy-111827?style=flat-square&logo=numpy&logoColor=38BDF8&labelColor=0D1117) ![Google Gemini](https://img.shields.io/badge/Gemini_API-111827?style=flat-square&logo=googlegemini&logoColor=38BDF8&labelColor=0D1117) ![scikit-image](https://img.shields.io/badge/scikit--image-111827?style=flat-square&logo=scikitlearn&logoColor=E09F5A&labelColor=0D1117) ![TensorBoard](https://img.shields.io/badge/TensorBoard-111827?style=flat-square&logo=tensorflow&logoColor=E09F5A&labelColor=0D1117) |
| **Embedded &amp; Hardware** | ![Embedded C](https://img.shields.io/badge/Embedded_C-111827?style=flat-square&logo=c&logoColor=34D399&labelColor=0D1117) ![STM32](https://img.shields.io/badge/STM32_%2F_AVR-111827?style=flat-square&logo=stmicroelectronics&logoColor=38BDF8&labelColor=0D1117) ![KiCad](https://img.shields.io/badge/KiCad_CLI-111827?style=flat-square&logo=kicad&logoColor=38BDF8&labelColor=0D1117) ![VLSI](https://img.shields.io/badge/VLSI_%26_Digital_Design-111827?style=flat-square) ![IoT](https://img.shields.io/badge/IoT_Systems-111827?style=flat-square&logo=cisco&logoColor=38BDF8&labelColor=0D1117) ![Renode](https://img.shields.io/badge/Renode_%2F_SimAVR-111827?style=flat-square) |
| **Tools &amp; Deployment** | ![Git](https://img.shields.io/badge/Git-111827?style=flat-square&logo=git&logoColor=E09F5A&labelColor=0D1117) ![GitHub](https://img.shields.io/badge/GitHub-111827?style=flat-square&logo=github&logoColor=F1F5F9&labelColor=0D1117) ![Docker](https://img.shields.io/badge/Docker-111827?style=flat-square&logo=docker&logoColor=38BDF8&labelColor=0D1117) ![VS Code](https://img.shields.io/badge/VS_Code-111827?style=flat-square) ![Vercel](https://img.shields.io/badge/Vercel-111827?style=flat-square&logo=vercel&logoColor=F1F5F9&labelColor=0D1117) ![Render](https://img.shields.io/badge/Render-111827?style=flat-square&logo=render&logoColor=34D399&labelColor=0D1117) |

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

<a id="experience-and-recognition"></a>

## Experience &amp; Recognition

<table>
  <tr>
    <td width="58%" valign="top">
      <h3>Internships &amp; Training</h3>
      <p>
        <strong>Manfree Technologies, Coimbatore</strong> &mdash; <em>Embedded System Internship</em><br />
        <sub>08 Jun – 22 Jun 2026 &nbsp;&middot;&nbsp; Product development, embedded programming, circuit design, IoT applications &nbsp;&middot;&nbsp; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/EMBEDDED%20SYSTEMS%20INTERNSHIP%20CERTIFICATE.jpeg">Certificate</a></sub>
      </p>
      <p>
        <strong>Neura Global</strong> &mdash; <em>Fullstack Development Internship</em><br />
        <sub>01 Jun – 30 Jun 2026 &nbsp;&middot;&nbsp; Web solutions &amp; full-stack engineering &nbsp;&middot;&nbsp; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/FULLSTACK%20DEVELOPMENT%20INTERNSHIP%20CERTIFICATE.jpeg">Certificate</a></sub>
      </p>
      <p>
        <strong>Additional Verified Programs</strong><br />
        <sub>
          &bull; <strong>Zidio Development</strong> — Web Development Internship &amp; Training (Aug – Nov 2026) &middot; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/Zidio%20Internship%20Completion%20Certificate.pdf">Internship</a> &middot; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/Zidio%20Experience%20Certificate.pdf">Experience</a> &middot; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/Zidio%20Training%20Completion%20Certificate.pdf">Training</a><br />
          &bull; <strong>Pegasystems &times; SmartBridge &times; AICTE</strong> — National Internship Program, 60 hrs (Aug – Sep 2026) &middot; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/certificate.png">Certificate</a><br />
          &bull; <strong>Infosys Springboard</strong> — Virtual Internship 6.0: SkillBridge (Feb – Apr 2026) &middot; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/INFOSYS%20SPRINGBOARD%20VIRTUAL%20INTERNSHIP.pdf">Certificate</a><br />
          &bull; <strong>VirtualWorks (by Noivrn)</strong> — C++ Programming Internship (Nov – Dec 2026) &middot; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/VirtualWorks%20C%2B%2B%20Internship%20Completion%20Certificate.pdf">Certificate</a><br />
          &bull; <strong>TNPDCL (TNEB)</strong> — 110/33-11 kV Substation Inplant Training (Jun 2025) &middot; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/TNEB%20INTERNSHIP%20CERTIFICATE.pdf">Certificate</a>
        </sub>
      </p>
    </td>
    <td width="42%" valign="top">
      <h3>Achievements &amp; Education</h3>
      <p>
        <strong>First Place</strong> &mdash; Inter-College Ideathon<br />
        <sub>Recognized for technical ideation and problem-solving presentation.</sub>
      </p>
      <p>
        <strong>Third Prize</strong> &mdash; Inter-College Hackathon<br />
        <sub>Built and demonstrated a working team prototype under hackathon constraints.</sub>
      </p>
      <p>
        <strong>8-Hour Hackathon Participant</strong><br />
        <sub>Neural Minds Club, Dept. of CSE (AIML), V.S.B Engineering College (Sep 2026) &middot; <a href="https://github.com/dinesh37518/CERTIFICATIONS/blob/main/Inter%20College%20Hackathon.pdf">Certificate</a></sub>
      </p>
      <hr />
      <p>
        <strong>B.E. Electronics &amp; Communication Engineering</strong><br />
        <sub>V.S.B Engineering College, Karur &nbsp;&middot;&nbsp; Tamil Nadu, India</sub>
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

<a id="verified-credentials"></a>

## Verified Credentials

Every credential below links directly to its original document inside **[`dinesh37518/CERTIFICATIONS`](https://github.com/dinesh37518/CERTIFICATIONS)** — no fabricated verification URLs or synthetic IDs.

| Credential | Issuer | Period / Standing | Document |
| :--- | :--- | :--- | :---: |
| **Computer Networks and Internet Protocol** | NPTEL (IIT Kharagpur) | Jan–Apr 2026 &middot; *Elite* (12 wks) | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/Networks%20and%20Protocol%20NPTEL.pdf) |
| **Introduction to Wireless &amp; Cellular Communications** | NPTEL (IIT Madras) | Jul–Oct 2026 (12 wks) | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/Wireless%20Communication%20NPTEL.pdf) |
| **Data Analytics with Python** | NPTEL (IIT Roorkee) | Jan–Apr 2025 (12 wks) | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/Data%20Analytics%20with%20Python.pdf) |
| **VLSI for Beginners** *(Chips to Startup)* | NIELIT Calicut | Oct 2025 &middot; 5-Day Course | [PNG](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/NIELIT%20VLSI%20FOR%20BEGINEERS.png) |
| **Embedded for Beginners** *(Chips to Startup)* | NIELIT Calicut | Oct 2025 &middot; 5-Day Course | [PNG](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/NIELIT%20EMBEDDED%20FOR%20BEGINNERS.png) |
| **Introduction to IoT &amp; Digital Transformation** | NASSCOM FutureSkills Prime | Mar 2026 &middot; *Gold Category* | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/Introduction%20to%20Iot%20Nasscom.pdf) |
| **Introduction to IoT &amp; Digital Transformation** | Cisco Networking Academy | Nov 2025 | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/CISCO%20INTRODUCTION%20TO%20IOT.pdf) |
| **Angular Web Developer Certification** | Infosys Springboard | Jul 2025 | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/INFOSYS%20ANGULAR%20WEB%20CERTIFICATION.pdf) |
| **Becoming an Agentforce Champion** | Salesforce / NASSCOM FSP | Dec 2025 | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/SALESFORCE%20BECOMING%20AGENTFORCE.pdf) |
| **AI for Beginners** | HP LIFE | Aug 2025 | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/HP%20AI%20for%20Beginners.pdf) |
| **Agile Project Management** | HP LIFE | Aug 2025 | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/HP%20Agile%20Project%20Management.pdf) |
| **Career Edge — Young Professional** | TCS iON | Oct 2025 | [PDF](https://github.com/dinesh37518/CERTIFICATIONS/blob/main/TCS%20ION%20CAREER%20BRIDGE.pdf) |

<p align="right">
  <sub><a href="https://github.com/dinesh37518/CERTIFICATIONS">Browse all 25 documents in the CERTIFICATIONS repository &rarr;</a></sub>
</p>

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

<a id="github-activity"></a>

## GitHub Activity

Live repository and contribution metrics generated from GitHub activity via active SVG endpoints. *(If a third-party card service is temporarily unavailable, view live stats directly at [`github.com/dinesh37518`](https://github.com/dinesh37518).)*

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dinesh37518&theme=github_dark" alt="GitHub profile summary for dinesh37518" width="100%" />

<br />

<table>
  <tr>
    <td width="34%" align="center" valign="middle">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=dinesh37518&theme=github_dark" alt="Repositories per programming language" width="100%" />
    </td>
    <td width="34%" align="center" valign="middle">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=dinesh37518&theme=github_dark" alt="Most committed languages" width="100%" />
    </td>
    <td width="32%" align="center" valign="middle">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dinesh37518&theme=github_dark" alt="GitHub repository stats for dinesh37518" width="100%" />
    </td>
  </tr>
</table>

<img src="https://streak-stats.demolab.com/?user=dinesh37518&hide_border=false&background=0D1117&border=233044&stroke=1E293B&ring=E09F5A&fire=E09F5A&currStreakNum=F1F5F9&sideNums=F1F5F9&currStreakLabel=E09F5A&sideLabels=94A3B8&dates=64748B&border_radius=10" alt="GitHub contribution streak for dinesh37518" width="62%" />

<br /><br />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=dinesh37518&bg_color=0D1117&color=94A3B8&line=E09F5A&point=38BDF8&area=true&area_color=E09F5A&hide_border=false&radius=10" alt="Contribution activity graph for dinesh37518" width="100%" />

</div>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dinesh37518/dinesh37518/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dinesh37518/dinesh37518/output/github-snake.svg" />
    <img alt="GitHub contribution grid snake animation generated via GitHub Actions" src="https://raw.githubusercontent.com/dinesh37518/dinesh37518/output/github-snake-dark.svg" width="100%" />
  </picture>
</div>

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

<a id="connect"></a>

## Connect

<div align="center">

<p>
  <a href="mailto:dineshguru0609@gmail.com">
    <img src="https://img.shields.io/badge/Email-dineshguru0609%40gmail.com-111827?style=for-the-badge&logo=gmail&logoColor=E09F5A&labelColor=0D1117" alt="Email" />
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/dineshkumar-m-9a6ba2312">
    <img src="https://img.shields.io/badge/LinkedIn-Dineshkumar%20M-111827?style=for-the-badge&labelColor=0A66C2" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="https://github.com/dinesh37518">
    <img src="https://img.shields.io/badge/GitHub-%40dinesh37518-111827?style=for-the-badge&logo=github&logoColor=F1F5F9&labelColor=0D1117" alt="GitHub" />
  </a>
  &nbsp;
  <a href="https://leetcode.com/u/dinesh37518/">
    <img src="https://img.shields.io/badge/LeetCode-dinesh37518-111827?style=for-the-badge&logo=leetcode&logoColor=E09F5A&labelColor=0D1117" alt="LeetCode" />
  </a>
</p>

<br />

<img src="assets/footer-banner.svg" alt="Dineshkumar M — Karur, Tamil Nadu, India" width="100%" />

</div>
