# KneeVision

* * *
<div align="center">
  <img width="600" alt="KneeVision" src="https://github.com/user-attachments/assets/f4583567-08d4-44fc-820e-b7d6f38444ec" />
</div>

<div align="center">

# KneeVision

</div>

<div align="center">
  <b>From X-ray to KL Grade — fast, consistent knee OA screening.</b><br/>
  <i>AI-assisted knee X-ray analysis with explainable results and shareable reports.</i>
</div>

<br/>


* * *

## Project Description

KneeVision is a web-based platform that uses machine learning to analyze knee X-ray images, enabling faster and more accessible diagnostic insights. 
For researchers and medical professionals 
who upload knee X-ray images 
the KneeVision app 
is a web-based application that uses machine learning to analyze knee X-rays and assist in detecting potential conditions 
that provides faster, data-driven insights to support diagnosis and decision-making 
unlike traditional workflows that rely solely on manual review by specialists and can be time-consuming 
our application improves accessibility and efficiency by enabling quick image analysis and centralized result management


### Why this matters
Knee X-ray imaging is widely used, but severity interpretation can be **subjective and inconsistent** due to subtle visual differences and reliance on manual assessment. MRI can provide more detail, but it is **more expensive and less accessible**.  
KneeVision addresses this by offering a scalable, consistent workflow to support knee OA assessment using widely available X-ray images.

### Target users
Designed for **individuals, researchers, and clinicians** who need consistent and scalable analysis of knee X-ray data.

### Scope note
KneeVision is an **AI-assisted decision-support and research tool**, **not a diagnostic system**.

### Expected benefits
Improved **consistency**, **scalability**, and reduced **subjectivity** in manual X-ray interpretation.

* * *

## Team Members

<table style="width:100%; border-collapse: collapse;">
  <tr>
    <td align="center" valign="center" style="padding: 10px;" colspan="3">
      <img src="https://github.com/user-attachments/assets/3ef222c4-c94e-48da-b75c-8befe30a1571" width="200" height="250" style="object-fit: cover;">
      <br />Henry Wong<br>(<a href="mailto:mailto:hwong@pace.edu">hwong@pace.edu</a>)<br />AI/ML Advisor<br>
    </td> 
  </tr>
  
  <tr>
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/f5b85c67-1e53-4404-b2f2-61959e2eced9" width="200" height="250" style="object-fit: cover;">
      <br />Daniel Fox<br>(<a href="mailto:df99571n@pace.edu">df99571n@pace.edu</a>)(<a href="mailto:dfox131@gmail.com">dfox131@gmail.com</a>)<br />Team Leader/Developer<br>
    </td> 
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/a477697f-9045-45bc-890c-1986b0de2c23" width="200" height="250" style="object-fit: cover;">
      <br />Manohar Killamsetti<br>(<a href="mailto:mk91217n@pace.edu">mk91217n@pace.edu</a>)(<a href="mailto:manoharkillamsetti@gmail.com">manoharkillamsetti@gmail.com</a>)<br />Scrum Master/Developer<br>
    </td>
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/db577d01-a3d3-4da6-be60-ddee25e89780" width="200" height="250" style="object-fit: cover;">
      <br />Swatej Mella<br>(<a href="mailto:sm18331n@pace.edu">sm18331n@pace.edu</a>)(<a href="mailto:swatejgoudm@gmail.com">swatejgoudm@gmail.com</a>)<br />Backend Developer<br>
    </td>
  </tr>
  
  <tr>
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/fe2c652e-e45f-4b5f-a999-9b93076e6805" width="200" height="250" style="object-fit: cover;">
      <br />Siming Li<br>(<a href="mailto:sl05809n@pace.edu">sl05809n@pace.edu</a>)(<a href="mailto:lisiming3278@gmail.com">lisiming3278@gmail.com</a>)<br />Developer/Tester<br>
    </td>
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/04d7e3b6-70ab-4dea-b95d-f55b9181d1c2" width="200" height="250" style="object-fit: cover;">
      <br />Sarvesh Shah<br />(<a href="mailto:Ss41829n@pace.edu">Ss41829n@pace.edu</a>)(<a href="mailto:Sarveshshah2000@gmail.com">Sarveshshah2000@gmail.com</a>)<br />Cloud Developer<br>
    </td>
    <td align="center" valign="center" style="padding: 10px;">
<img src="https://github.com/user-attachments/assets/b2d569e3-a491-468e-abfa-44947451655e" width="200" height="250" style="object-fit: cover; object-position: 50% 10%;">
      <br />Deep Patel<br>(<a href="mailto:dp11827n@pace.edu">dp11827n@pace.edu</a>)(<a href="mailto:pateldeepp307@gmail.com">pateldeepp307@gmail.com</a>)<br />ML Developer<br>
    </td> 
  </tr>
</table>

* * *

## Project Design

### High-level architecture (Sprint 0)
KneeVision follows a simple end-to-end pipeline:

- **Frontend (Web UI):** React + Next.js + Tailwind  
  - Supports image upload, results dashboard, and an explainability (Grad-CAM) viewer.
- **Backend API:** Node.js + Express + JWT  
  - Handles authentication, file routing/handling, and orchestration.
- **ML Inference Service:** Python + FastAPI + TensorFlow/PyTorch  
  - Preprocesses images and runs CNN inference to output **KL Grade (0–4)**.
  - Generates **Grad-CAM** heatmap for explainability.
- **Data Layer:** PostgreSQL + AWS S3 / Cloudinary  
  - Stores users/results and persists image assets for later access.

### Core workflow
1. **Upload:** User uploads a knee X-ray image through the web interface.
2. **Process:** Backend routes the image to the ML inference service.
3. **Analyze:** CNN predicts **KL Grade (0–4)** and produces a Grad-CAM heatmap.
4. **Visualize:** UI displays severity output and basic visualization for interpretability.
5. **Persist:** Results/images are stored for future review and history tracking.

### MVP (Sprint 1+ direction)
- Web-based interface
- Image preprocessing pipeline
- Deep learning model
- Severity assessment output
- Basic result visualization
- Mobile-responsive UI

* * *
## Languages and Tools

### Languages
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" alt="JavaScript" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" alt="TypeScript" />
</p>

### Frontend
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" alt="React" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitejs/vitejs-original.svg" alt="Vite" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" />
</p>

### Backend
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg" alt="Express.js" />
  <img height="48" src="https://raw.githubusercontent.com/simple-icons/simple-icons/develop/icons/jsonwebtokens.svg" alt="JWT" />
  <img height="48" src="https://cdn.simpleicons.org/auth0" alt="Auth" />
</p>

### ML / Inference
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" alt="ML Inference" />
</p>

### Database & Cloud
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" alt="MongoDB" />
  <img height="48" alt="AWS" src="https://github.com/user-attachments/assets/f0c7f289-2762-4975-aca4-bd510d8a8c32" />
</p>

### Tools
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" alt="Docker" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" alt="GitHub" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jira/jira-original.svg" alt="Jira" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" alt="VS Code" />
</p>

### Misc. Libraries
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jest/jest-plain.svg" alt="Jest" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitest/vitest-original.svg" alt="Vitest" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/eslint/eslint-original.svg" alt="ESLint" />
  <img height="48" src="https://cdn.simpleicons.org/prettier" alt="Prettier" />
</p>

* * *
# KneeVision Final Application Artifacts

## Live Application
- [Open Live Application (Vercel)](https://frontend-three-khaki-28.vercel.app/)

## Final MVP Demo
- [Watch MVP Demo Video (YouTube)](https://youtu.be/YF1OrFzHcAQ)
- [Download MVP Demo Video (mp4)](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Demo/KneeVision%20-%20Final%20MVP%20Demo.mp4)

---

## Application Manuals

### User Manual
1. [View User Manual as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/User_Manual/KneeVision_UserManual.pdf)
2. [Download User Manual as Word Document](https://github.com/htmw/STARLABS/blob/main/Documents/User_Manual/KneeVision_UserManual.docx)

### Deployment Manual
1. [View Deployment Manual as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Deployment_Manual/KneeVision_DeploymentManual.pdf)
2. [Download Deployment Manual as Word Document](https://github.com/htmw/STARLABS/blob/main/Documents/Deployment_Manual/KneeVision_DeploymentManual.docx)

### API Documentation
1. [View API Documentation as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/API_Reference/KneeVision_APIReference.pdf)
2. [Download API Documentation as Word Document](https://github.com/htmw/STARLABS/blob/main/Documents/API_Reference/KneeVision_APIReference.docx)

### KneeVision Technical Paper
1. [View Technical Paper as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Technical_Paper/KneeVision_Technical_Paper.pdf)
2. [Download Technical Paper as Word Document](https://github.com/htmw/STARLABS/blob/main/Documents/Technical_Paper/KneeVision_Paper.docx)

---

# CS691 - Spring 2026 Deliverables

## Presentations (Sprint Reviews)

### Sprint 0
0. [Watch Sprint 0 Presentation Video](https://youtu.be/-w5cNoMeBQk) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Presentations/KneeVision%20-%20Sprint%200%20Presentation.mp4)  
<br />0a. [View Sprint 0 Presentation Slides as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Powerpoint_Presentations/KneeVision%20-%20Sprint%200%20Presentation.pdf)  
<br />0b. [Download Sprint 0 Presentation Slides as PowerPoint](https://github.com/htmw/STARLABS/blob/main/Documents/Powerpoint_Presentations/KneeVision%20-%20Sprint%200%20Presentation.pptx)

### Sprint 1
1. [Watch Sprint 1 Presentation Video](https://youtu.be/vASK4cC3XVQ) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Presentations/KneeVision%20-%20Sprint%201%20Presentation.mp4)  
<br />1a. [View Sprint 1 Presentation Slides as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Powerpoint_Presentations/KneeVision%20-%20Sprint%201%20Presentation.pdf)  
<br />1b. [Download Sprint 1 Presentation Slides as PowerPoint](https://github.com/htmw/STARLABS/blob/main/Documents/Powerpoint_Presentations/KneeVision%20-%20Sprint%201%20Presentation.pptx)   
<br />1c. [Link to Prototype (Figma)](https://www.figma.com/design/IuBYM4197KLb9ZZlCKxmnp/kneevision-pages?node-id=0-1&t=mQ2tXc2GhNjER0WA-1)  
<br />1d. [Watch Sprint 1 Demo](https://youtu.be/oweFtXNFjjk) | [Download Sprint 1 Demo (mp4)](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Demo/KneeVision%20-%20Sprint%201%20Live%20Demo.mp4)  
<br />1e. [Sprint 1 Front-End Source Code](https://github.com/htmw/STARLABS/blob/main/frontend) | [Sprint 1 Back-End Source Code](https://github.com/htmw/STARLABS/blob/main/backend)

### Sprint 2
2. [Watch Sprint 2 Presentation Video](https://youtu.be/o_EbQwVMI4I) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Presentations/KneeVision%20-%20Sprint%202%20Presentation.mp4)  
<br />2a. [View Sprint 2 Presentation Slides as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Powerpoint_Presentations/KneeVision%20-%20Sprint%202%20Presentation.pdf)  
<br />2b. [Download Sprint 2 Presentation Slides as PowerPoint](https://github.com/htmw/STARLABS/blob/main/Documents/Powerpoint_Presentations/KneeVision%20-%20Sprint%202%20Presentation.pptx)  
<br />2c. [Watch Sprint 2 Demo](https://youtu.be/Y_JC_SXAg14) | [Download Sprint 2 Demo (mp4)](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Demo/KneeVision%20-%20Sprint%202%20Live%20Demo.mp4)  
<br />2d. [Sprint 2 Front-End Source Code](https://github.com/htmw/STARLABS/blob/main/frontend) | [Sprint 2 Back-End Source Code](https://github.com/htmw/STARLABS/blob/main/backend)

### Sprint 3
3. [Watch Sprint 3 Presentation Video](https://youtu.be/TVt4dmTrdXE) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Presentations/KneeVision%20-%20Sprint%203%20Presentation.mp4)  
<br />3a. [View Sprint 3 Presentation Slides as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Powerpoint_Presentations/KneeVision%20-%20Sprint%203%20Presentation.pdf)  
<br />3b. [Download Sprint 3 Presentation Slides as PowerPoint](https://github.com/htmw/STARLABS/blob/main/Documents/Powerpoint_Presentations/KneeVision%20-%20Sprint%203%20Presentation.pptx)  
<br />3c. [Watch Final MVP Demo](https://youtu.be/YF1OrFzHcAQ) | [Download Final MVP Demo (mp4)](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Demo/KneeVision%20-%20Final%20MVP%20Demo.mp4)  
<br />3d. [MVP Front-End Source Code](https://github.com/htmw/STARLABS/blob/main/frontend) | [MVP Back-End Source Code](https://github.com/htmw/STARLABS/blob/main/backend)

---

## Sprint Burndown Charts and Completed Tasks

### Sprint 0
1. [Sprint 0 Completed Tasks](https://github.com/htmw/STARLABS/blob/main/Documents/Completed%20Tasks/Sprint0_completed_task.jpeg)

### Sprint 1
1. [Sprint 1 Burndown Chart](https://github.com/htmw/STARLABS/blob/main/Documents/Burndown_Chart/Sprint1_BurndownChart.png) | [Sprint 1 Completed Tasks](https://github.com/htmw/STARLABS/blob/main/Documents/Completed%20Tasks/Sprint1_completed_task.jpg)

### Sprint 2
1. [Sprint 2 Burndown Chart](https://github.com/htmw/STARLABS/blob/main/Documents/Burndown_Chart/Sprint2_BurndownChart.png) | [Sprint 2 Completed Tasks](https://github.com/htmw/STARLABS/blob/main/Documents/Completed%20Tasks/Sprint2_completed_task.jpg)

### Sprint 3
1. [Sprint 3 Burndown Chart](https://github.com/htmw/STARLABS/blob/main/Documents/Burndown_Chart/Sprint3_BurndownChart.png) | [Sprint 3 Completed Tasks](https://github.com/htmw/STARLABS/blob/main/Documents/Completed%20Tasks/Sprint3_completed_task.png)

---

## Sprint Planning

### Sprint 1
1. [Watch Sprint 1 Planning Video](https://youtu.be/JbAG8tsuG-o) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Planning/KneeVision%20-%20Sprint%201%20Planning.mp4)

### Sprint 2
1. [Watch Sprint 2 Planning Video](https://youtu.be/wHXmGdTbgr4) | [Download mp4/zip File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Planning/KneeVision%20-%20Sprint%202%20Planning.mp4)

### Sprint 3
1. [Watch Sprint 3 Planning Video](https://youtu.be/H28_5m3OOkM) | [Download mp4/zip File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Planning/KneeVision%20-%20Sprint%203%20Planning.mp4)

---

## Retrospectives

### Sprint 0
1. [Watch Sprint 0 Retrospective](https://youtu.be/H2hQSYOzX08) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Retrospectives/KneeVision%20-%20Sprint%200%20Retrospective.mp4)

### Sprint 1
1. [Watch Sprint 1 Retrospective](https://youtu.be/ZQqjGdiGWsQ) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Retrospectives/KneeVision%20-%20Sprint%201%20Retrospective.mp4)

### Sprint 2
1. [Watch Sprint 2 Retrospective](https://youtu.be/LbLsG63vO2s) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Retrospectives/KneeVision%20-%20Sprint%202%20Retrospective.mp4)

### Sprint 3
1. [Watch Sprint 3 Retrospective](https://youtu.be/xZLwBlWvrU0) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Retrospectives/KneeVision%20-%20Sprint%203%20Retrospective.mp4)

---

## Team Working Agreement
- [Team Working Agreement as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Team_Working_Agreement/Teamwork_Agreement.pdf) | [Team Working Agreement as Word Document](https://github.com/htmw/STARLABS/blob/main/Documents/Team_Working_Agreement/Teamwork_Agreement.docx)
---

## Diagrams
- [Architecture Diagram](https://github.com/htmw/STARLABS/blob/main/Documents/Diagrams/ArchitectureDiagram.png)

- [Sequence Diagram](https://github.com/htmw/STARLABS/blob/main/Documents/Diagrams/SequenceDiagram.png)

- [Context Diagram](https://github.com/htmw/STARLABS/blob/main/Documents/Diagrams/ContextDiagram.png)

- [ER Diagram](https://github.com/htmw/STARLABS/blob/main/Documents/Diagrams/ERDiagram.png)

- [State Diagram](https://github.com/htmw/STARLABS/blob/main/Documents/Diagrams/StateDiagram.png)

- [Class Diagram](https://github.com/htmw/STARLABS/blob/main/Documents/Diagrams/ClassDiagram.png)


---

# Additional Project Artifacts

## Product Personas
- [Learner](https://github.com/htmw/STARLABS/blob/main/Documents/Persona/Learner.pdf)

- [Practitioner](https://github.com/htmw/STARLABS/blob/main/Documents/Persona/Practitioner.pdf)

- [Research Coordinator](https://github.com/htmw/STARLABS/blob/main/Documents/Persona/ResearchCoordinator.pdf)

---

## Product User Stories and Acceptance Criteria
- [View User Stories & Acceptance Criteria as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/User_Stories/UserStories.pdf) | [Download as Excel Workbook](https://github.com/htmw/STARLABS/blob/main/Documents/User_Stories/UserStories.xlsx)

## User Stories and Acceptance Criteria (Sprint-wise)

### Sprint 1
- [View Sprint 1 User Stories as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/User_Stories/Sprint1_UserStories.pdf) | [Download as Excel Workbook](https://github.com/htmw/STARLABS/blob/main/Documents/User_Stories/Sprint1_UserStories.xlsx)

### Sprint 2
- [View Sprint 2 User Stories & Acceptance Criteria as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/User_Stories/Sprint2_UserStories.pdf) | [Download as Excel Workbook](https://github.com/htmw/STARLABS/blob/main/Documents/User_Stories/Sprint2_UserStories.xlsx)

### Sprint 3
- [View Sprint 3 User Stories & Acceptance Criteria as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/User_Stories/Sprint3_UserStories.pdf) | [Download as Excel Workbook](https://github.com/htmw/STARLABS/blob/main/Documents/User_Stories/Sprint3_UserStories.xlsx)

---

## Application Test Cases

### Sprint 1
- [View Test Cases as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Test_cases/TestCases_frontend_backend.pdf) | [Download as Excel Workbook](https://github.com/htmw/STARLABS/blob/main/Documents/Test_cases/Test_Cases.xlsx)

### Sprint 2
- [View Test Cases as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Test_cases/TestCases_sprint2.pdf) | [Download as Excel Workbook](https://github.com/htmw/STARLABS/blob/main/Documents/Test_cases/Test%20Cases_sprint2.xlsx)

### Sprint 3
- [View Test Cases as PDF](https://github.com/htmw/STARLABS/blob/main/Documents/Test_cases/TestCases_sprint3.pdf) | [Download as Excel Workbook](https://github.com/htmw/STARLABS/blob/main/Documents/Test_cases/Test%20Cases_sprint3.xlsx)

---

## Source Code

### Final MVP Source Code
- [Frontend Source Code](https://github.com/htmw/STARLABS/blob/main/frontend)
- [Backend Source Code](https://github.com/htmw/STARLABS/blob/main/backend)
- [ML Source Code](https://github.com/htmw/STARLABS/tree/main/ml-source)