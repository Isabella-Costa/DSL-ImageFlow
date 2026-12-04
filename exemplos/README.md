# Exemplos do ImageFlow

As imagens desta pasta são sintéticas, criadas especificamente para testar o projeto. Não são fotografias de moedas ou documentos reais.

## Como executar

1. Abra o notebook `DSL_ImageFlow.ipynb` no Colab e execute as células de implementação.
2. Envie a imagem correspondente e o arquivo `.iflow` pelo painel de arquivos do Colab, para a pasta de trabalho (`/content` por padrão), mantendo os nomes originais.
3. Execute uma nova célula de código (substitua o nome do programa para testar outros exemplos):

```python
from pathlib import Path
codigo = Path("03_experimentacao.iflow").read_text(encoding="utf-8")
resultado = rodar_imageflow(codigo, modo="otimizado", exportar=True)
```

| Programa | Imagem | Experimentos | Convencional | Otimizado |
|---|---|---:|---:|---:|
| 01_conversao_cinza | moedas.png | 1 | 1 | 1 |
| 02_parametros_fixos | moedas.png | 1 | 3 | 3 |
| 03_experimentacao | moedas.png | 9 | 27 | 13 |
| 04_intervalos | documento.png | 5 | 15 | 7 |
| 05_multiplos_pipelines | objetos.png | 6 | 9 | 7 |

As duas últimas colunas representam a quantidade de operações.
