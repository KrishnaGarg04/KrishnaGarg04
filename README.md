<!-- Header banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0C447C,100:534AB7&height=190&section=header&text=Krishna%20Garg&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Generative%20AI%20%E2%80%A2%20Computer%20Vision%20%E2%80%A2%20Machine%20Learning&descSize=16&descAlignY=58" width="100%" alt="Krishna Garg — Generative AI, Computer Vision, Machine Learning"/>
</p>

<p align="center">
  <a href="https://github.com/KrishnaGarg04">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&pause=1200&color=534AB7&center=true&vCenter=true&width=620&lines=I+build+AI+systems+that+see%2C+edit+and+generate.;Building+likho%3A+correct+Hindi+text+in+AI+images;Diffusion+%C2%B7+LoRA+%C2%B7+StyleGAN3+%C2%B7+CLIP+%C2%B7+YOLOv8;B.Tech+CSE+%40+Shiv+Nadar+University" alt="Typing intro"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gargkrishna04"><img src="https://img.shields.io/badge/LinkedIn-gargkrishna04-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:gargkrishna2003@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-534AB7?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<br/>

<img src="assets/s-about.svg" width="100%" alt="About me"/>

- 🎓 B.Tech CSE student at **Shiv Nadar University**
- 🧠 I work on **generative models and computer vision** (diffusion + LoRA, StyleGAN3, CLIP, YOLOv8), plus some **distributed systems**
- 🛠️ Building **[likho](https://github.com/KrishnaGarg04/likho)**, an open-source tool that writes correct Hindi on AI-generated images ([live demo](https://huggingface.co/spaces/KrishnaGarg04/likho) · `pip install likho`)
- 🏆 **Top 28 of 60,000+ teams**: national finalist, **Economic Times GenAI Hackathon**
- 🥇 Winner, **Smart SNU Hackathon** · finalist at **IIT-BHU** and **PEC Chandigarh** · **SIH** selectee 2024 & 2025
- 🔭 Currently exploring: diffusion fine-tuning, intrinsic image decomposition, Indic text rendering in image models, multimodal (text + audio + image) generation
- 💬 Ask me about: material editing, latent-space tricks, turning a model into a usable app

<br/>

<img src="assets/s-work.svg" width="100%" alt="Featured work"/>

<table>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/KrishnaGarg04/likho"><img src="assets/h-likho.svg" width="100%" alt="likho: correct Hindi text in AI-generated images"/></a>
      <br/>
      <p>Open image models write Hindi as letter-shaped noise. <b>likho</b> fixes the text <b>after generation</b>: it shapes the Hindi with <b>HarfBuzz</b> (so conjuncts and matras come out right), finds the board with <b>Grounding DINO + SAM</b>, repaints the fake lettering, fits the text to the surface's perspective and lighting, blends it in with <b>SDXL inpainting + ControlNet</b>, and checks the result with <b>OCR</b>.</p>
      <img src="assets/likho_comparison.jpg" width="100%" alt="SDXL alone vs SDXL + likho on a shop sign and a railway board"/>
      <p>👉 Works on any image, including photos you already have. <a href="https://huggingface.co/spaces/KrishnaGarg04/likho"><b>Try it in the browser</b></a> or <code>pip install likho</code>. Next up: Telugu, Kannada and Bengali.</p>
      <p>
        <a href="https://pypi.org/project/likho/"><img src="https://img.shields.io/pypi/v/likho?style=flat-square&color=F97316&label=PyPI"/></a>
        <a href="https://huggingface.co/spaces/KrishnaGarg04/likho"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Space-live%20demo-FFD21E?style=flat-square"/></a>
        <img src="https://img.shields.io/badge/Diffusers-SDXL%20%2B%20ControlNet-534AB7?style=flat-square"/>
        <img src="https://img.shields.io/badge/Grounding%20DINO%20%2B%20SAM-0C447C?style=flat-square"/>
        <img src="https://img.shields.io/badge/HarfBuzz-085041?style=flat-square"/>
        <img src="https://img.shields.io/badge/OCR-444441?style=flat-square"/>
      </p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/KrishnaGarg04/Intrinsic_Decomposition"><img src="assets/h-material.svg" width="100%" alt="Geometry-Preserving Material Editing"/></a>
      <br/>
      <p>Change what an object is <b>made of</b> (plastic, gold, copper) without changing its <b>shape</b> or the scene around it. The image is split into intrinsic layers (albedo / shading / specular), edited in a physics-aware way, then refined by a <b>diffusion model with a LoRA trained on those intrinsic layers</b>.</p>
      <img src="assets/rose_comparison.jpg" width="100%" alt="Rose turned to metal: input, hybrid, hybrid + LoRA, RGB-only + LoRA"/>
      <img src="assets/turtle_comparison.jpg" width="100%" alt="Turtle turned to gold: hybrid, hybrid + LoRA, RGB-only + LoRA"/>
      <p>👉 Training on intrinsic layers keeps the gold tone and the petal / shell shape. The <b>RGB-only baseline</b> drifts to copper and loses inner-petal detail.</p>
      <p>
        <img src="https://img.shields.io/badge/Stable%20Diffusion-LoRA-534AB7?style=flat-square"/>
        <img src="https://img.shields.io/badge/Intrinsic%20Decomposition-0C447C?style=flat-square"/>
        <img src="https://img.shields.io/badge/Segmentation-085041?style=flat-square"/>
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
        <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/KrishnaGarg04/CLIP-StyleGAN3-Music-Visualizer"><img src="assets/h-clip.svg" width="100%" alt="Audio-Reactive StyleGAN3"/></a>
      <br/>
      <img src="assets/clip.jpg" width="100%" alt="CLIP-guided StyleGAN3 output"/>
      <p>Type a prompt, play a song, get a <b>face video that moves with the music</b>. CLIP steers the look; beats, RMS energy, MFCC and chroma drive StyleGAN3's latent space frame by frame.</p>
      <p>
        <img src="https://img.shields.io/badge/StyleGAN3-76B900?style=flat-square&logo=nvidia&logoColor=white"/>
        <img src="https://img.shields.io/badge/OpenCLIP-534AB7?style=flat-square"/>
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/bindpratapsingh/The_Route_Cause"><img src="assets/h-route.svg" width="100%" alt="The Route Cause"/></a>
      <br/>
      <img src="assets/route.jpg" width="100%" alt="Route Cause dashboard"/>
      <p>Adaptive signals from live camera feeds: <b>YOLOv8</b> counts vehicles per lane, <b>Q-Learning</b> picks the signal phase, emergency vehicles get priority. <b>26% lower wait time</b>, <b>95%+ detection accuracy</b>. <i>Smart India Hackathon 2025.</i></p>
      <p>
        <img src="https://img.shields.io/badge/YOLOv8-111F68?style=flat-square"/>
        <img src="https://img.shields.io/badge/Reinforcement%20Learning-0C447C?style=flat-square"/>
        <img src="https://img.shields.io/badge/WebSockets-444441?style=flat-square"/>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/KrishnaGarg04/AI-PoT"><img src="assets/h-aipot.svg" width="100%" alt="AI-PoT Scheduler"/></a>
      <br/>
      <p>Classic <b>Power-of-Two-Choices</b> load balancing picks the shorter queue, which breaks down with slow nodes and a few huge tasks. AI-PoT predicts each task's <b>execution time</b> and schedules by expected remaining work instead.</p>
      <p>Built in <b>C + MPI</b> as a master–worker cluster with stragglers and heavy-tailed workloads; the predictor is a tail-aware model distilled to an <b>O(1)</b> linear model.</p>
      <p>📉 vs classic PoT on 23K tasks: <b>~70% lower P99 latency</b> (393 → 119 ms), <b>51% lower P95</b>, <b>46% lower mean</b>.</p>
      <p>
        <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white"/>
        <img src="https://img.shields.io/badge/OpenMPI-0C447C?style=flat-square"/>
        <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
        <img src="https://img.shields.io/badge/Distributed%20Systems-444441?style=flat-square"/>
      </p>
    </td>
    <td width="50%" valign="middle" align="center">
      <img src="assets/aipot_latency.png" width="100%" alt="P95 and P99 latency: PoT vs Round Robin vs AI-PoT"/>
    </td>
  </tr>
</table>

<br/>

<img src="assets/s-opensource.svg" width="100%" alt="Open source"/>

**🤗 Hugging Face Diffusers** · [merged PR #15663](https://github.com/huggingface/diffusers/pull/15663) · *Dec 2026* &nbsp; <a href="https://github.com/huggingface/diffusers/pull/15663"><img src="https://img.shields.io/github/pulls/detail/state/huggingface/diffusers/15663?style=flat-square&label=diffusers%20%2315663" align="center"/></a>
- Made `CogVideoXPatchEmbed` traceable by **`torch.export`** (part of [#11430](https://github.com/huggingface/diffusers/issues/11430))
- Added **CogVideoX compile tests** to the library's test suite
- Next: a similar compile fix for **HiDream**

**📦 likho** · author and maintainer · [PyPI](https://pypi.org/project/likho/) · [live demo](https://huggingface.co/spaces/KrishnaGarg04/likho)
- Correct Hindi text in AI-generated images (see Featured work above): v0.1.1 released, with tests and CI

<br/>

<img src="assets/s-toolbox.svg" width="100%" alt="Toolbox"/>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,opencv,fastapi&perline=6" alt="ML stack"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=c,react,ts,mysql,git,linux&perline=6" alt="Web and tools"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/Diffusers-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white"/>
</p>

<br/>

<img src="assets/s-experience.svg" width="100%" alt="Experience"/>

**Data Science Intern · Fealty Technologies** · *Dec 2023 – Jan 2024*
- Automated data pipelines with Pandas / NumPy
- Moved **100K+ records** into a SQLAlchemy-backed database
- Built a **FastAPI** backend for real-time record updates

<br/>

<img src="assets/s-highlights.svg" width="100%" alt="Highlights"/>

| | |
|---|---|
| 🏆 | National finalist, **Economic Times GenAI Hackathon**, top 28 of **60,000+ teams** |
| 🥇 | **Winner**, Smart SNU Hackathon, Shiv Nadar University |
| 🤗 | Merged contribution to **Hugging Face Diffusers** ([PR #15663](https://github.com/huggingface/diffusers/pull/15663)) |
| 📦 | Published **[likho](https://github.com/KrishnaGarg04/likho)** on PyPI, with a [live demo](https://huggingface.co/spaces/KrishnaGarg04/likho) on Hugging Face Spaces |
| 🥈 | Finalist, Health-Tech & AI Hackathon, **IIT-BHU** (Spirit '25) |
| 🇮🇳 | Selected for **Smart India Hackathon** 2024 & 2025 (via GDSC SNU) |
| 🥈 | Finalist, **Hack2Hatch**, PEC Chandigarh |
| 📊 | Data Science Bootcamp, **IIT Guwahati** Summer Analytics |
| 📜 | *Supervised ML: Regression & Classification*, Andrew Ng (Coursera) |

---

<p align="center">
  <i>Open to AI / ML internships and roles. Happy to talk about generative models anytime.</i>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0C447C,100:534AB7&height=100&section=footer" width="100%"/>
