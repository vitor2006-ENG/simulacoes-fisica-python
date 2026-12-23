# Simulações de física em Python

Quatro problemas de física resolvidos com métodos numéricos, em notebooks que rodam direto no Google Colab. Feitos no curso de Engenharia da Computação.

![Onda se propagando em uma membrana quadrada](docs/onda.gif)

## O que tem aqui

| Notebook | Problema | Método |
|---|---|---|
| [ondas_em_membrana.ipynb](ondas_em_membrana.ipynb) | Vibração de uma membrana | Diferenças finitas, esquema explícito |
| [forca_de_lorentz_3d.ipynb](forca_de_lorentz_3d.ipynb) | Partícula carregada em campos elétrico e magnético, em 3D | Runge-Kutta DOP853 |
| [foguete_rkf45.ipynb](foguete_rkf45.ipynb) | Foguete sob arrasto cúbico | RKF45 de passo adaptativo, escrito à mão |
| [calor_com_conveccao.ipynb](calor_com_conveccao.ipynb) | Aquecimento de uma placa com perda de calor por convecção | Diferenças finitas em 2D |

## Ondas em membrana

Mostra como a onda se espalha e reflete nas bordas. O notebook também testa o limite de estabilidade: com número de Courant até 1 a solução se mantém, e com 1,05 ela diverge. Ao refinar a malha, o erro cai de 10,7% para 2,5% e depois 0,5%.

## Força de Lorentz

![Trajetória em hélice de uma partícula carregada](docs/lorentz.gif)

Cinco combinações de campos, com verificação da energia. Na hélice, o raio simulado bate com o teórico: 1,044 cm.

## Calor com convecção

![Mapa de temperatura de uma placa aquecendo](docs/calor.gif)

A placa aquece e perde calor para o ar. A temperatura máxima fica em 62,3 °C, abaixo do limite de 80 °C, e o balanço de energia confere o resultado.

## Foguete

O método RKF45 foi implementado sem usar integradores prontos. Ele ajusta o tamanho do passo sozinho para manter o erro dentro da tolerância.

## Como rodar

1. Abra o notebook desejado no [Google Colab](https://colab.research.google.com/) (Arquivo → Abrir notebook → GitHub).
2. Use **Ambiente de execução → Executar tudo**.

Para rodar no computador: Python 3 com `numpy`, `scipy`, `matplotlib` e `jupyter`.

## Autor

Vitor Mota
