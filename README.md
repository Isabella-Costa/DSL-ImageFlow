# ImageFlow
Uma linguagem de domínio específico (DSL) para definição, experimentação e otimização de pipelines de processamento digital de imagens.

**Universidade de Pernambuco (UPE)** — Engenharia de Computação  
**Disciplina:** Compiladores  
**Professor:** Luís Carlos de Sousa Menezes

## Equipe
- Beatraz Maria Bandeira
- Isabella Vitória G. Costa

## Motivação e descrição da linguagem

A escolha de parâmetros em operações de processamento de imagens exige a realização de diversos testes. O ImageFlow simplifica esse processo ao permitir a descrição de pipelines com parâmetros fixos, conjuntos de valores (`testar`) e intervalos (`intervalo`), gerando automaticamente as combinações de experimentos.

A linguagem implementa conversão para escala de cinza, filtragem gaussiana e limiarização. Seu diferencial é a otimização por compartilhamento de prefixos comuns em uma árvore de execução, evitando operações redundantes sem alterar as imagens resultantes. A avaliação visual permanece sob responsabilidade do usuário.

A implementação utiliza Python, Lark, OpenCV, NumPy e Matplotlib, com análise léxica, sintática e semântica, AST, representação intermediária, planejamento e interpretação.

## Como executar

**Ambiente:** Google Colab. Não é necessária instalação local.

### Execução automática

1. Baixe o notebook [DSL_ImageFlow.ipynb](./DSL_ImageFlow.ipynb) deste repositório.
2. Acesse o [Google Colab](https://colab.research.google.com/), selecione **Arquivo > Fazer upload de notebook** e envie o arquivo `.ipynb`.
3. Selecione **Ambiente de execução > Executar tudo**. A primeira célula de código instala o Lark 1.3.1; as demais bibliotecas normalmente estão disponíveis no Colab.
4. O notebook utiliza uma imagem sintética gerada automaticamente (`entrada_teste_imageflow.png`) para executar os testes, demonstrar os interpretadores e comparar os resultados. Não é necessário enviar imagens nem realizar downloads durante a execução.

### Utilização com uma imagem própria (opcional)

1. Na seção **20.4 — Interface de utilização**, marque a opção `usar_imagem_propria` e execute novamente a célula de seleção da imagem.
2. Envie uma imagem PNG ou JPG, preferencialmente com um nome simples, como `entrada.png`.
3. Edite as operações desejadas na variável `codigo_usuario` e execute novamente essa célula e a seguinte:

   ```python
   resultado_usuario = rodar_imageflow(codigo_usuario, modo="otimizado", exportar=True)
   ```

   Utilize `modo="convencional"` para executar sem otimização. A última célula de código compara os dois modos de execução.

### Exportação dos resultados

A exportação gera um arquivo ZIP com as imagens PNG, `experimentos.csv` e `estatisticas.csv`, disponível na pasta `exportacoes_imageflow` do painel de arquivos do Colab. O download é opcional e pode ser realizado diretamente pelo painel de arquivos.

## Exemplos de programas

Os exemplos abaixo utilizam a imagem `entrada_teste_imageflow.png`, gerada pelo próprio notebook. Na interface final, o caminho da imagem é preenchido automaticamente, inclusive quando o usuário envia uma imagem própria. Basta editar o corpo do programa na variável `codigo_usuario` (mantendo as chaves duplicadas da f-string do Python). Outros programas e imagens de teste estão disponíveis na pasta [exemplos](./exemplos/).

### 1. Processamento com parâmetros fixos

```text
imagem "entrada_teste_imageflow.png"
pipeline tratamento {
    cinza
    gaussiano tamanho 5
    limiar 120
}
executar tratamento
mostrar resultado
```

**Resultado esperado:** uma imagem binária e três operações de processamento.

### 2. Experimentação e otimização

```text
imagem "entrada_teste_imageflow.png"
pipeline segmentacao {
    cinza
    gaussiano tamanho testar(3, 5, 7)
    limiar intervalo(100, 200, 50)
}
executar segmentacao
mostrar todos
```

**Resultado esperado:** nove imagens binárias, 27 operações no modo convencional e 13 no otimizado, uma redução de 51,85% na quantidade de operações, com resultados equivalentes pixel a pixel.

## Referências

- AHO, A. V. et al. *Compilers: Principles, Techniques, and Tools*. 2. ed. Pearson, 2006.
- FOWLER, M. *Domain-Specific Languages*. Addison-Wesley, 2010.
- GONZALEZ, R. C.; WOODS, R. E. *Digital Image Processing*. 4. ed. Pearson, 2018.

A documentação detalhada, a gramática e os testes estão disponíveis no próprio notebook.
