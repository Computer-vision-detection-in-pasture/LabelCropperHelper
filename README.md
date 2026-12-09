# LabelChangerHelper

Este projeto tem o objetivo de facilitar o corte especifico nas imagens do tamanho de 4.608 x 3.456 pixels com as marcações de elementos ambientais em pastagens degradadas, de maneira mais especifica focando nos elementos isoladamente.

Neste projeto existem métodos responsáveis por:

- Criar uma cópia das classificações de maneira focada nos elementos.
- Divisão dos cortes em pastas especificas para a classificação de cada elemento cortado.
- Recriar a marcação já previamente feita, só que adaptada para o novo tamanho da imagem.


## Exemplo de imagem inicial

<img width="4608" height="3456" alt="0d4113a4-5bd6b856-P7100761" src="https://github.com/user-attachments/assets/b099ecec-134c-4154-8fbd-6edccfa64d9e" />

> Fonte: o autor. Imagem obtida pelo [LAPIG](https://lapig.iesa.ufg.br/)

## Exemplo de imagem após cortar

<img width="1127" height="1057" alt="a8b7ee6c-f7179904-P0260026-0" src="https://github.com/user-attachments/assets/6e2cb6df-cf60-48ea-aa76-d8398e5e70a3" />


## Bibliotecas necessárias 

- Python 3.8.0.
> [!WARNING]
> **OBS:** Para conseguir fazer as manipulações com as imagens é necessário ter a base previamente baixada após realizar as classificações.

## Como executar

Escolher qual método deseja executar e ajustar o método **main()** do arquivo **main.py** através do comando no terminal:
```
python main.py
```
