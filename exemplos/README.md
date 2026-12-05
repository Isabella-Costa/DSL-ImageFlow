# Exemplos do ImageFlow

As imagens desta pasta são sintéticas, criadas especificamente para testar a linguagem.

## Como executar

1. Abra o notebook `DSL_ImageFlow.ipynb` no Google Colab.
2. Selecione **Ambiente de execução > Executar tudo**.
3. Escolha um dos programas da tabela abaixo e baixe a imagem correspondente.
4. Envie a imagem pelo painel de arquivos do Colab, mantendo seu nome original.
5. Abra o arquivo `.iflow` escolhido e copie seu conteúdo.
6. Na seção **20.4 — Interface de utilização**, localize a célula `codigo_usuario` e substitua o programa pelo código escolhido, conforme o exemplo abaixo.
7. Execute essa célula e as seguintes para visualizar, exportar e comparar os resultados.

## Exemplo de utilização

Baixe a imagem `moedas.png` e copie o código abaixo para a célula `codigo_usuario`, na seção 20.4 do notebook.

```python
codigo_usuario = """
imagem "moedas.png"

pipeline segmentacao {
    cinza
    gaussiano tamanho testar(3, 5, 7)
    limiar testar(100, 150, 200)
}

executar segmentacao
mostrar todos
"""

print(codigo_usuario)
```

## Programas e imagens disponíveis

| Programa | Imagem | Experimentos |
|---|---|---:|
| [01 - Conversão para cinza](./programas/01_conversao_cinza.iflow) | [moedas.png](./imagens/moedas.png) | 1 |
| [02 - Parâmetros fixos](./programas/02_parametros_fixos.iflow) | [moedas.png](./imagens/moedas.png) | 1 |
| [03 - Experimentação](./programas/03_experimentacao.iflow) | [moedas.png](./imagens/moedas.png) | 9 |
| [04 - Intervalos](./programas/04_intervalos.iflow) | [documento.png](./imagens/documento.png) | 5 |
| [05 - Múltiplos pipelines](./programas/05_multiplos_pipelines.iflow) | [objetos.png](./imagens/objetos.png) | 6 |

## Resultados esperados

| Programa | Operações convencionais | Operações otimizadas |
|---|---:|---:|
| 01 - Conversão para cinza | 1 | 1 |
| 02 - Parâmetros fixos | 3 | 3 |
| 03 - Experimentação | 27 | 13 |
| 04 - Intervalos | 15 | 7 |
| 05 - Múltiplos pipelines | 9 | 7 |

Os modos convencional e otimizado devem produzir imagens equivalentes pixel a pixel.

## Exportação

Os resultados são exportados em arquivos ZIP, disponíveis na pasta `exportacoes_imageflow`, no painel de arquivos do Colab.

Cada arquivo contém as imagens resultantes, os parâmetros dos experimentos e as estatísticas de execução.