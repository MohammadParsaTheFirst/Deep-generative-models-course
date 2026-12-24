# Deep-Generative-Models
Coursework and projects for Deep Generative Models (DGM) course (Graduate), including theoretical homework solutions/problems, and the project of the course

Here is the page of the course:
https://generative-ai-sut.github.io/
later I was TA of the course: 
https://dgm-sut-amini.github.io/

**Deep Generative Models Coursework**  

Coursework and project for a graduate Deep Generative Models (DGM) course. The repository contains theoretical homeworks (PDFs and LaTeX), practical implementations (Jupyter notebooks), lecture slides, and a final project. This course was instructed by [Dr. Sajjad Amini](https://scholar.google.com/citations?user=24GngZYAAAAJ&hl=en).

Course pages:   
https://dgm-sut-amini.github.io/
<!-- https://generative-ai-sut.github.io/  -->


### Theoretical Homeworks

**[HW1](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/HW1)** — Autoregressive models  
Assignment, theoretical questions, and solutions on autoregressive models.

**[HW2](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/HW2)** — Variational autoencoders  
Assignment and theoretical solutions on VAEs.

**[HW3](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/HW3)** — GANs and normalizing flows  
Assignment and theoretical material on GANs and flow models.

**[HW4](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/HW4)** — Diffusion models  
Assignment and theoretical material on diffusion models.

### Practical Implementations

**[CHW1](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/CHW1)** — Autoregressive models  
- LSTM for stock-price time-series prediction (using yfinance data).  
- PixelCNN for sequential generation of MNIST digits.  
Sample generations and prediction plots are in the results folder. The models capture basic temporal and spatial dependencies but are standard student implementations.

**[CHW2](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/CHW2)** — Variational autoencoder  
Practical notebook implementing a VAE (typically on MNIST or similar image data). Focuses on the encoder-decoder structure, reparameterization trick, and ELBO training.

**[CHW3](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/CHW3)** — GANs and normalizing flows  
- DCGAN (generator with transposed convolutions, discriminator with strided convolutions, BatchNorm, LeakyReLU) trained on MNIST. Includes latent-space interpolation and simple arithmetic experiments.  
- Normalizing flows: coupling-layer flows on a 2-D moons dataset, and a Glow-style multiscale flow (using the normflows library) on MNIST, with sampling and inpainting demonstrations.  
Generated samples and density visualizations are shown in the notebooks; quality is typical of moderate-length training runs.

**[CHW4](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/CHW4)** — Diffusion / energy-based models  
Notebook implementing an energy-based model with Langevin MCMC sampling and contrastive divergence on MNIST, plus related diffusion-style generation experiments. Loss decreases over training and samples can be drawn, with some quantitative checks (e.g., identifiability metrics) reported.

### Project

**[Project](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/Project)**  
Contains the project proposal, report, and presentation slides. The materials describe a student project in deep generative modeling (details are in the PDFs).

### Slides

**[Slides](https://github.com/MohammadParsaTheFirst/Deep-generative-models-course/tree/main/Slides)**  
Lecture slides covering introduction, foundations, autoregressive models, VAEs, flow models, energy-based models, and diffusion models, plus an additional tutorial on diffusion models for imaging.

---
