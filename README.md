# Quando o pedido vem pelo céu: a entrega por drones no iFood e na Amazon

> Relatório sobre a **entrega por drones**, uma tecnologia que já funciona, mas ainda não se popularizou. Compara os modelos do **iFood** e da **Amazon** e discute seus impactos e obstáculos.

**Contexto:** UFSM · Sistemas de Informação · Introdução à Ciência da Informação (UFSM01294) · Prof. Andre Zanki Cordenonsi · 2026/2

**Situação:** versão em revisão pelo grupo. As conclusões e a estimativa de prazo ainda podem mudar.

**[Ler o relatório em PDF](entrega/Trabalho_Final_ICI_Diego_Gabriel_Pedro.pdf)**

## Sobre

O trabalho final da disciplina pede uma tendência em TI que ainda não "atravessou o abismo", ou seja, que ainda não chegou à maioria das pessoas. O relatório trata destes pontos:

- **Entrega tradicional:** como funciona a última milha e quais são seus limites.
- **Regras de voo:** o RBAC nº 100, da ANAC, e a situação da Part 108, nos Estados Unidos.
- **Dois modelos:** no iFood, o drone faz um trecho e um entregador termina a entrega. Na Amazon, o drone solta o pacote na casa do cliente.
- **Impactos:** trabalho dos entregadores, meio ambiente, segurança, barulho e privacidade.

Os dados são de fontes consultadas em 1º de dezembro de 2026 e podem mudar. Alguns foram divulgados pelas próprias empresas.

## Estrutura do projeto

| Caminho | Descrição |
|---|---|
| [`entrega/`](entrega/) | PDF do relatório |
| [`relatorio/relatorio.tex`](relatorio/relatorio.tex) | texto, figuras, quadro e referências |
| [`relatorio/figuras/`](relatorio/figuras/) | brasão da UFSM usado na capa |

O relatório segue as normas da ABNT e o modelo do MDT da UFSM, com a classe `abntex2`. As figuras são próprias e foram feitas em TikZ, dentro do arquivo `.tex`.

## Como gerar o PDF

É preciso ter uma distribuição LaTeX, como MiKTeX ou TeX Live, com o pacote `abntex2`.

```bash
cd relatorio
pdflatex relatorio.tex
pdflatex relatorio.tex
```

A segunda vez atualiza o sumário e os números das figuras e do quadro.

## Autores

- Diego Kelme Santos da Silva ([@itskelme](https://github.com/itskelme))
- Gabriel Araujo Sangoi
- Pedro Augusto Klein

## Licença

O grupo ainda não definiu uma licença. O brasão da UFSM e os textos citados pertencem aos seus respectivos titulares.
