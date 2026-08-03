# Práticas de Visão Computacional

Algoritmos de processamento de imagens e machine learning aplicados a problemas reais de visão computacional, desenvolvidos durante a **Residência em TIC43 (Instituto iRede / Softex / MCTI)**.

## Sobre este repositório

Este repositório reúne os notebooks e scripts produzidos ao longo da residência, com foco em **processamento de imagens, extração de descritores e segmentação** — aplicados majoritariamente a datasets próprios de imagens de plantas (folhagem, orquídeas, Adenium) e outros conjuntos de referência.

O objetivo não é só reproduzir técnicas de sala de aula: cada atividade parte de um problema definido, passa por análise de dados reais e termina com interpretação escrita dos resultados — seguindo um framework de seis etapas (identificação do problema → análise do ambiente → definição da saída → planejamento de aquisição → seleção de técnica → validação) que uso para estruturar qualquer projeto de visão computacional, seja acadêmico ou de campo.

## Estrutura

```
├── notebooks/     # Notebooks Jupyter de cada atividade prática
├── scripts/        # Scripts auxiliares e funções reutilizáveis
├── requirements.txt
└── README.md
```

## Atividades

| # | Tema | Técnicas principais |
|---|------|---------------------|
| U2C1T1 | Filtragem espacial e detecção de bordas | Filtros espaciais, detecção de bordas em imagens de plantas (Adenium, Orquídea) |
| U2C1T3 | Ruído e filtragem | PSNR, SSIM, variância do Laplaciano, padronização de carregamento em escala de cinza |
| U3C1 | Segmentação de imagens | Otsu, operações morfológicas, componentes conectados |
| U3C2 | Descritores de imagem | Descritores globais, locais e de textura (GLCM) — classificação binária folhagem vs. orquídea |
| — | Fundamentos de imagem digital | Conceitos fundamentais de processamento digital de imagens |
| — | Domínio de frequência | Análise no domínio de frequência (Transformada de Fourier) |

> Ajuste os nomes/links dos arquivos acima para corresponder aos notebooks reais na pasta `notebooks/`.

## Tecnologias

- **Linguagem:** Python
- **Bibliotecas:** OpenCV, NumPy, scikit-image, Matplotlib (ajustar conforme `requirements.txt`)
- **Ambiente:** Jupyter Notebook

## Contexto

Este trabalho técnico complementa minha atuação em **liderança de projetos de P&D e IoT industrial/agropecuário** — a residência em Visão Computacional amplia minha capacidade de levar soluções de IA para o mesmo tipo de ambiente real (campo, chão de fábrica) onde venho validando hardware e sistemas há mais de 10 anos.

- **LinkedIn:** [linkedin.com/in/marciobar](https://www.linkedin.com/in/marciobar/)
- **Perfil GitHub:** [github.com/maborbaa](https://github.com/maborbaa)
