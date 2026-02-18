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

KneeVision is a **web-based platform** that uses **deep learning** to analyze **knee X-ray images** and provide a consistent assessment of **knee osteoarthritis severity**.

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
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/f5b85c67-1e53-4404-b2f2-61959e2eced9" width="200" height="250" style="object-fit: cover;">
      <br />Daniel Fox<br>(<a href="mailto:df99571n@pace.edu">df99571n@pace.edu</a>)(<a href="mailto:dfox131@gmail.com">dfox131@gmail.com</a>)<br />Team Leader/Developer<br>
    </td> 
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/a477697f-9045-45bc-890c-1986b0de2c23" width="200" height="250" style="object-fit: cover;">
      <br />Manohar Killamsetti<br>(<a href="mailto:mk91217n@pace.edu">mk91217n@pace.edu</a>)(<a href="mailto:manoharkillamsetti@gmail.com">manoharkillamsetti@gmail.com</a>)<br />Scrum Master/Developer<br>
    </td>
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/7516ed82-fb0b-4bbf-973a-8b076968392e" width="200" height="250" style="object-fit: cover;">
      <br />Swatej Mella<br>(<a href="mailto:sm18331n@pace.edu">sm18331n@pace.edu</a>)(<a href="mailto:swatejgoudm@gmail.com">swatejgoudm@gmail.com</a>)<br />Backend Developer<br>
    </td>
  </tr>
  <tr>
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/fe2c652e-e45f-4b5f-a999-9b93076e6805" width="200" height="250" style="object-fit: cover;">
      <br />Siming Li<br>(<a href="mailto:sl05809n@pace.edu">sl05809n@pace.edu</a>)(<a href="mailto:lisiming3278@gmail.com">lisiming3278@gmail.com</a>)<br />Developer/Tester<br>
    </td>
    <td align="center" valign="center" style="padding: 10px;">
      <img src="https://github.com/user-attachments/assets/8983bbda-953d-48d7-b7ab-d19224c1bc8c" width="200" height="250" style="object-fit: cover;">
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
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" alt="JavaScript" />
</p>

### Frontend
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" alt="React" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" alt="Next.js" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" />
</p>

### Backend
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg" alt="Express" />
</p>

### ML / Inference
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" alt="FastAPI" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" />
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pytorch/pytorch-original.svg" alt="PyTorch" />
</p>

### Database & Cloud
<p>
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" />
  <img height="48" alt="image" src="https://github.com/user-attachments/assets/f0c7f289-2762-4975-aca4-bd510d8a8c32" />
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
  <img height="48" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" alt="NumPy" />
  <img height="48" alt="image" src="https://github.com/user-attachments/assets/300d05c2-da4f-4914-a654-d3e71bc59edb" />

</p>


* * *

## Sprint 0 Presentation (Required Sections)
- Team Member Roles & Responsibilities
- Problem Statement + Hypothesis
- Project Description
- Personas (at least 3)
- Technologies
- Algorithms
- Project Schedule
- Team Working Agreement
- Retrospective
- Links

* * *

## CS691 - Spring 2026 Deliverables

### Sprint 0
- **Group Wiki Page Link:** (this page)
- **Sprint 0 Presentation Recording:** TBD
- **Sprint 0 Slides (PDF):** TBD
- **Sprint 0 Slides (PPTX):** TBD
- **Retrospective Recording:** TBD
- **Sprint Planning Recording (if required):** TBD

### Team Working Agreement
- **PDF:** TBD  
- **Word Doc:** TBD

* * *

## Additional Project Artifacts

### Personas (at least 3)
- [Persona 1](./Persona-1)
- [Persona 2](./Persona-2)
- [Persona 3](./Persona-3)

### Links
- **GitHub Repo:** TBD
- **Project Backlog (GitHub Projects/Jira):** TBD
- **Prototype (Figma) (if any):** TBD
