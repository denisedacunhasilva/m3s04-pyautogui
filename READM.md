# M3S04 - Automação de fluxo com PyAutoGUI

Projeto desenvolvido para os exercícios do módulo **[M3S04]**, com foco em automação de tarefas utilizando **Python** e **PyAutoGUI**.

## Descrição

O objetivo deste projeto é automatizar um fluxo simples que envolve:

- acesso ao Portal de Vagas da Gupy;
- cópia do conteúdo da primeira página;
- envio do conteúdo ao ChatGPT para análise;
- geração de um e-mail com o output obtido;
- preenchimento automático do rascunho no Gmail.

## Exercícios contemplados

- **Ex. 1** - Desenho do fluxo do processo no whiteboard  
- **Ex. 2** - Localizando coordenadas da tela com Python  
- **Ex. 3** - Automatizando mouse e teclado com PyAutoGUI  
- **Ex. 4** - Copiar informações de uma página utilizando PyAutoGUI  
- **Ex. 5** - Gerando e preenchendo o e-mail final  
- **Ex. 6** - Consolidação do fluxo em um único script  

## Arquivos do projeto

- `exercicios.ipynb` - notebook com a lógica dos exercícios
- `README.md` - documentação do projeto
- `requirements.txt` - dependências utilizadas
- `docs/ex01_fluxo_processo.drawio` - arquivo editável do fluxo
- `docs/ex01_fluxo_processo.png` - exportação visual do fluxo
- `docs/ex01_fluxo_processo.pdf` - versão em PDF do fluxo

## Observação importante sobre execução

Este projeto utiliza a biblioteca `pyautogui`, responsável por controlar mouse, teclado e interface gráfica local.

Por esse motivo, a automação deve ser executada **localmente**, em ambiente como **VS Code** ou **Jupyter Notebook local**.

O arquivo pode ser disponibilizado no **Google Colab** para visualização e compartilhamento do código, porém a execução completa do fluxo RPA não deve ser realizada no Colab, pois o ambiente remoto não controla a tela do computador local.

## Requisitos

Para execução local, é necessário:

- Python 3
- ambiente virtual (`venv`)
- instalação das dependências com o comando:

```bash
pip install -r requirements.txt