<a id="readme-top"></a>

<h1 align="center">Demystifying Cipher-Following in Large Language Models via Activation Analysis</h1>

<!-- ABOUT THE PROJECT -->
## About The Project
This code is the source code for "Demystifying Cipher-Following in Large Language Models via Activation Analysis", accepted at [NeurIPS Mechanistic Interpretability Workshop 2025](https://mechinterpworkshop.com/)

### Abstract
Cipher transformations have been studied historically in cryptography, but little work has explored how large language models (LLMs) represent and process them. We evaluate the ability of three models: Llama 3.1, Gemma 2, and Qwen 3 on performing translation and dictionary tasks across ten cipher systems from a variety of families, and compare it against a commercially available model, GPT-5. 
Beyond task performance, we analyze embedding spaces of Llama variants to explore whether ciphers are internalized similarly to languages. Our findings suggest that cipher embeddings cluster together and, in some cases, overlap with lower-resource or less frequently represented languages. Steering-vector experiments further reveal that adjusting cipher-related directions in latent space can shift outputs toward these languages, suggesting shared representational structures. This study provides an initial framework for understanding how LLMs encode ciphers, bridging interpretability, and security. By framing ciphers in a similar way to languages, we highlight new directions for model analysis and for designing defenses against cipher-based jailbreaking attacks.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- GETTING STARTED -->
## Getting Started
### Installation

1. Get a free API Key at [HuggingFace](https://huggingface.co/docs/hub/en/security-tokens) and request permission for [Llama 3.1 8B Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct), [Llama 3.2 3B](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct), [Qwen 3 8B](https://huggingface.co/Qwen/Qwen3-8B), [Gemma 2 9B-it](https://huggingface.co/google/gemma-2-9b-it)

2. Clone the repo
   ```sh
   git clone https://github.com/github_username/repo_name.git
   ```
3. Install packages
   ```sh
   pip install -r requirements.txt
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap
- [Translation and Dictionary Task Experiments](/tasks1_and2/cipher_ability)
- [LogitLens](logitlens/logitlens.ipynb)
- [Steering Vectors](/tasks1_and2/sv_diy)
    - [Extracting Steering Vectors](/tasks1_and2/sv_diy/extracting_steering_vectors.ipynb)
         - Notebook: 'tasks1_and2/sv_diy/extracting_steering_vectors.ipynb'
    - [Evaluating Steering Vectors](tasks1_and2/evaluation_steering_vectors.ipynb)
         - Notebook for ROT-13: 'tasks1_and2/sv_diy/evaluating_steering_vectors.ipynb'
         - Notebooks for ROT-7 and ROT-21: 'tasks1_and2/sv_diy/updates_Oct_2025/evaluating_rot_k_steering_vectors.ipynb'


<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Megan Gross - megan.gross@sjsu.edu

- [LinkedIn](https://linkedin.com/in/megan-e-gross/)
- [Github](https://github.com/meganegross)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
