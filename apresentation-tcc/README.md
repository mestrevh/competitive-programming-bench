# Apresentação de TCC — Avaliação Experimental de LLMs na OBI (Nível Sênior)

Slides de defesa do Trabalho de Conclusão de Curso **Avaliação Experimental de Modelos de Linguagem de Grande Porte na Resolução de Problemas de Programação da Olimpíada Brasileira de Informática**, construídos fielmente sobre o modelo `ufal-presentation-tesis` (`collegebeamer` com identidade visual da UFAL e paleta OA-RAG).

## Estrutura

```text
apresentation-tcc/
├── pre.tex              # Arquivo principal da apresentação
├── palette.tex          # Paleta de cores, vereditos e macros do TCC
├── collegebeamer.sty    # Tema Beamer 16:9 com identidade visual UFAL
├── referencias.bib      # Referências bibliográficas (biblatex + biber)
├── .latexmkrc           # Força compilação via XeLaTeX ($pdf_mode = 5)
├── src/SZU/             # Logotipos da UFAL e fundo da capa (mapa de Maceió)
└── figures/             # Gráficos vetoriais (TikZ/PGFPlots) e imagens
```

## Compilação

Requer `xelatex`, `biber` e `latexmk`:

```bash
cd apresentation-tcc
latexmk pre.tex
```

Para reconstrução limpa:

```bash
latexmk -C
latexmk pre.tex
```
