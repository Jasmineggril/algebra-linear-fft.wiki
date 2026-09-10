# 📚 Wiki: Álgebra Linear da FFT e Aplicações

Bem-vindos à documentação técnica do seminário da disciplina de Álgebra Linear.

* **Tema:** Álgebra Linear da Transformada Rápida de Fourier (FFT) e Aplicações Práticas (Áudio, Imagem e Vídeo)
* **Integrantes:** Estevão, Francisco e Jasmine
* **Repositório:** [algebra-linear-fft](https://github.com/jasmineggril/algebra-linear-fft)

---

## 🧭 Sumário da Documentação

### 1. [Fundamentos Matemáticos & Mudança de Base](docs/relatorio.md#2-fundamentação-matemática-a-dft-como-mudança-de-base)
* Representação de sinais discretos como vetores em $\mathbb{C}^N$.
* Raízes da unidade ($\omega_N = e^{-i 2\pi / N}$) e matriz simétrica de Vandermonde $F_N$.
* Ortogonalidade, matriz unitária e por que a inversão $F_N^{-1} = \frac{1}{N} F_N^*$ é imediata.
* Gargalo computacional ingênuo: custo $\mathcal{O}(N^2)$.

### 2. [A Fatoração de Cooley-Tukey](docs/relatorio.md#3-o-algoritmo-de-cooley-tukey-e-fatoração-matricial)
* Particionamento par/ímpar via matriz de permutação $P_N$.
* Fatoração em matrizes esparsas por blocos com matriz diagonal de *twiddle factors* ($\Omega_{N/2}$).
* O fluxo em borboleta (*Butterfly Graph*) e a redução de complexidade para $\mathcal{O}(N \log N)$.
* Código fonte: `notebooks/01_dft_vs_fft.py`.

### 3. Aplicações Práticas
* **Processamento de Áudio (1D):** Filtragem no domínio espectral, isolamento de harmônicos e atenuação de ruído (`notebooks/02_audio_filtering.py`).
* **Processamento de Imagens (2D-FFT):** Projeção matricial $\hat{A} = F_M A F_N^T$, filtros espaciais passa-baixa e compressão de matrizes de pixels (`notebooks/03_image_2dfft.py`).
* **Vídeo e Codecs:** Correlação no domínio da frequência e parentesco com a Transformada Discreta de Cosseno (DCT) em MPEG/JPEG.

---

## 📊 Roteiro do Seminário (60 minutos)

| Tempo | Tópico Principal | Responsável |
| :--- | :--- | :--- |
| **00 - 18 min** | Espaços vetoriais, bases ortogonais e matriz de Fourier $F_N$ | Estevão |
| **18 - 36 min** | Fatoração esparsa de Cooley-Tukey e benchmarks de complexidade | Francisco |
| **36 - 54 min** | Demonstrações práticas em áudio, imagem 2D e compressão | Jasmine |
| **54 - 60 min** | Conclusão, impactos computacionais e arguição (Q&A) | Todos |

---

## 🛠️ Instruções de Execução

```bash
git clone [https://github.com/jasmineggril/algebra-linear-fft.git](https://github.com/jasmineggril/algebra-linear-fft.git)
cd algebra-linear-fft
pip install numpy matplotlib
python notebooks/01_dft_vs_fft.py