## Exemplos do ImageFlow

## Como executar

1. Abra o notebook "DSL_ImageFlow.ipynb" no Google Colab e selecione Ambiente de execução > Executar tudo.
2. Escolha um dos exemplos da tabela abaixo e baixe a imagem correspondente.
3. Envie a imagem pelo painel de arquivos do Colab, mantendo seu nome original.
4. Abra o programa ".iflow" escolhido e copie seu conteúdo.
5. Na seção 20.4 — Interface de utilização, localize a célula "codigo_usuario" (Programa do usuário) e substitua seu conteúdo conforme o exemplo abaixo.
6. Execute essa célula e as duas seguintes para visualizar, exportar e comparar os resultados.

Exemplo de utilização

Baixe a imagem "moedas.png" e cole o seguinte código na célula "codigo_usuario":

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

## Programas e imagens

Programa| Imagem| Resultados
"01 — Conversão para cinza" (./programas/01_conversao_cinza.iflow)| "moedas.png" (./imagens/moedas.png)| 1
"02 — Parâmetros fixos" (./programas/02_parametros_fixos.iflow)| "moedas.png" (./imagens/moedas.png)| 1
"03 — Experimentação" (./programas/03_experimentacao.iflow)| "moedas.png" (./imagens/moedas.png)| 9
"04 — Intervalos" (./programas/04_intervalos.iflow)| "documento.png" (./imagens/documento.png)| 5
"05 — Múltiplos pipelines" (./programas/05_multiplos_pipelines.iflow)| "objetos.png" (./imagens/objetos.png)| 6

As imagens são sintéticas. Os resultados exportados ficam disponíveis para download na pasta "exportacoes_imageflow" do Colab.