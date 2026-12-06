<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:1e1b4b,55:4338ca,100:8b5cf6&text=Minh%20Quan%20Le&fontColor=ffffff&fontSize=54&fontAlignY=36&desc=Generative%20Modelling%20%C2%B7%20Post-Training&descAlignY=58&descSize=18&animation=fadeIn" alt="Minh Quan Le, generative modelling and post-training" width="100%"/>
</p>

<p align="center">
  <a href="https://quancoder260503.github.io">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3000&pause=1000&color=8B5CF6&center=true&vCenter=true&width=640&lines=Hi%2C+I%27m+Ming+%F0%9F%91%8B;I+study+generative+models;Diffusion+%C2%B7+Flow+Matching;Post-training%3A+fast+sampling+%2B+Reinforcement-Learning+alignment" alt="Hi, I'm Ming"/>
  </a>
</p>

<p align="center">
  <a href="https://quancoder260503.github.io"><img src="https://img.shields.io/badge/Website-quancoder260503.github.io-8b5cf6?style=for-the-badge&logo=githubpages&logoColor=white" alt="Website"/></a>
  <a href="mailto:minhquan2003working@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-4338ca?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/minh-quan-le-ab45a8352/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

<p align="center"><i>This page is a 5-step sampler. It starts from pure noise at <code>t = 1</code> and denoises down to a clean sample of me at <code>t = 0</code>.</i></p>

---

### `t = 1.00` &nbsp;·&nbsp; whoami

I'm a machine learning research engineer with a Computer Science background from the **Australian National University** and the **University of Melbourne**. I like bringing rigorous mathematics to generative models, and I care most about work that ends up useful to people. My objective function, roughly:

$$
\theta^{\star}_{\text{Ming}} \;=\; \arg\max_{\theta}\; \mathbb{E}_{\text{problem}}\Big[\, \underbrace{\text{rigour}}_{\text{the maths}} \;+\; \underbrace{\text{usefulness}}_{\text{the people}} \,\Big]
$$

### `t = 0.75` &nbsp;·&nbsp; what I research

Two questions keep me busy: how generative models learn to turn noise into data, and what we can do to them after pre-training to make them faster and better aligned.

<table>
<tr>
<td width="50%" valign="top">

#### 🌀 Generative modelling

- **Diffusion and flow matching**: the maths of turning noise into data, $\frac{dx_t}{dt} = v_\theta(x_t, t)$
- **Architectures**: Diffusion Transformers and foundation model design
- **Structured generation**: images, human motion and other sequences

</td>
<td width="50%" valign="top">

#### 🛠️ Post-training

- **Fast sampling**: few-step solvers and distillation, so a sample takes a handful of steps instead of hundreds
- **Alignment with RL**: reward fine-tuning, GRPO and preference optimisation
- **Efficient adaptation**: LoRA and other parameter-efficient methods

</td>
</tr>
</table>

### `t = 0.50` &nbsp;·&nbsp; projects

<table>
<tr>
<td width="50%" valign="top">

#### 🏃 [Few-Step Diffusion for Human Motion Prediction](https://github.com/Quancoder260503/Human-Pose-Forecasting)
<sub>Honours thesis · supervised by Prof. Stephen Gould</sub>

Sampling algorithms and a Diffusion Transformer for few-step, diffusion-based prediction of how people will move, aimed at real-time forecasting for robots that work alongside people.

<a href="https://quancoder260503.github.io/projects/thesis/"><img src="https://img.shields.io/badge/Project%20page-8b5cf6?style=flat-square&logo=readthedocs&logoColor=white" alt="Project page"/></a>

</td>
<td width="50%" valign="top">

#### 🎨 [Fine-Tuning Diffusion with Online RL](https://github.com/Quancoder260503/Fine-Tuning-Diffusion-Model-via-Online-Reinforcement-Learning-)
<sub>Stable Diffusion · GRPO · LoRA</sub>

Fine-tunes Stable Diffusion with Group Relative Policy Optimization and small LoRA adapters, steered only by a reward model, so it follows prompts more closely without labelled images.

<a href="https://quancoder260503.github.io/projects/diffusion-grpo/"><img src="https://img.shields.io/badge/Project%20page%20%26%20report-8b5cf6?style=flat-square&logo=readthedocs&logoColor=white" alt="Project page and report"/></a>
<a href="https://huggingface.co/spaces/MinhQuan26052003/DiffusionGRPO"><img src="https://img.shields.io/badge/Try%20the%20demo-ffcc4d?style=flat-square&logo=huggingface&logoColor=black" alt="Live demo"/></a>

</td>
</tr>
</table>

📓 I also keep **[study notes](https://quancoder260503.github.io/notes/)** as I learn: deep learning, statistical machine learning, reinforcement learning, and diffusion and flow matching.

### `t = 0.25` &nbsp;·&nbsp; toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,cpp,java,go,haskell,git,linux,docker,fastapi,postgres,latex&theme=dark" alt="Skills"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hugging%20Face-Diffusers%20%C2%B7%20Transformers%20%C2%B7%20PEFT%20%C2%B7%20Accelerate-ffcc4d?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/CUDA-76b900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>
  <img src="https://img.shields.io/badge/Gradio-f97316?style=flat-square&logo=gradio&logoColor=white" alt="Gradio"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Prolog-6b7280?style=flat-square" alt="Prolog"/>
</p>

### `t = 0.00` &nbsp;·&nbsp; clean sample: let's talk

Always happy to chat about generative models, post-training, or anything in between.
✉️ **[minhquan2003working@gmail.com](mailto:minhquan2003working@gmail.com)** &nbsp;·&nbsp; 🔗 **[LinkedIn](https://www.linkedin.com/in/minh-quan-le-ab45a8352/)** &nbsp;·&nbsp; 🌐 **[Website](https://quancoder260503.github.io)**

<p align="center"><sub>Sampled in 5 steps. My thesis says I could have done it in fewer.</sub></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:8b5cf6,45:4338ca,100:1e1b4b&section=footer" width="100%" alt=""/>
</p>
