# Desafio 02 — Loja de roupas online da Grande São Luís

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USUARIO/REPOSITORIO/blob/main/desafio02_loja_roupas.ipynb)

> Análise de pedidos de uma loja de roupas online, de agosto a outubro de 2026. Base **fictícia** fornecida pelo desafio.

**Equipe:** Ariana Lindoso Ribeiro e Filiphe Natannael Setubal Salgado

## Perguntas

1. Qual canal (Instagram, Site ou WhatsApp) vende mais?
2. Em que mês a loja vendeu mais?
3. Quem usa cupom gasta mais por pedido? (teste de hipótese)

## Principais conclusões

- O Instagram vende mais: 181 pedidos e R$ 31.009 (42% do faturamento). O WhatsApp tem o maior ticket médio (R$ 190), mas a diferença entre canais não é significativa (ANOVA, p ≈ 0,26).
- Outubro teve o maior faturamento (R$ 24.871), só 2,8% acima de agosto; por dia, setembro é o melhor. As vendas são estáveis nos três meses.
- Quem usa cupom gasta em média R$ 24,50 a mais por pedido (R$ 192 contra R$ 168; teste t de Welch, valor-p ≈ 0,020). O efeito é pequeno e vem de peças mais caras, não de mais peças. Isso mostra associação, não causa.

## Arquivos

- `desafio02_loja_roupas.ipynb`: notebook com a análise completa
- `dados/loja_roupas_original.csv`: base original, sem alterações
- `dados/loja_roupas_tratado.csv`: base depois da limpeza
- `requirements.txt`: bibliotecas necessárias para rodar o notebook

## Como rodar

### Só para ver

Clique em `desafio02_loja_roupas.ipynb` aqui no GitHub. O notebook aparece com todas as tabelas e gráficos, sem instalar nada.

### No seu computador

Você precisa do [Python](https://www.python.org/downloads/) 3.10 ou mais novo.

1. Baixe o repositório: botão **Code → Download ZIP** (e descompacte), ou:

   ```
   git clone https://github.com/USUARIO/REPOSITORIO.git
   ```

2. Abra o terminal **dentro da pasta do projeto** e instale as bibliotecas:

   ```
   pip install -r requirements.txt
   ```

3. Abra o Jupyter:

   ```
   python -m jupyter lab
   ```

4. No navegador, clique em `desafio02_loja_roupas.ipynb` e use **Run → Run All Cells**.

> O notebook precisa estar na mesma pasta que a pasta `dados/`. Se mover o arquivo `.ipynb` sozinho, ele não encontra os dados.

### No Google Colab (sem instalar nada)

1. Clique no botão **Abrir no Colab** no topo desta página.
2. No Colab, use **Ambiente de execução → Executar tudo**.

O notebook baixa os dados sozinho deste repositório, então não é preciso enviar nenhum arquivo.
