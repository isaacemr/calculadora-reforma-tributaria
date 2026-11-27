# Calculadora da Reforma Tributária: Compras e Precificação

Simulador para contadores usarem com clientes empresários na transição para **IBS e CBS** (LC 214/2025). Ajuda a decidir **de quem comprar** e **por quanto vender**, mostrando o custo real de cada fornecedor (preço menos o crédito que ele gera) e o novo preço de venda, incluindo o custo da redução da jornada de trabalho.

É um único arquivo HTML, sem instalação e sem bibliotecas. Basta abrir `calculadora-reforma.html` no navegador.

## Abas

1. **Parâmetros**: ano da simulação (2026 a 2033), alíquotas de CBS, IBS (estadual e municipal) e Imposto Seletivo, regime da empresa compradora e redução de alíquota do produto (0%, 30%, 40%, 60% ou 100%).
2. **Compras**: comparador de 2 a 6 fornecedores com crédito aproveitável, custo líquido real, custo ajustado pelo prazo, selo "Melhor compra", alerta do efeito crédito, preço de empate e simulador de negociação.
3. **Precificação**: preço hoje (tributos por dentro) e preço novo (IBS/CBS por fora) lado a lado, com crédito das compras, tributo líquido, margem real e o módulo de custo da redução da jornada (contratar, hora extra ou perda de produção).
4. **Relatório**: resumo executivo, gráfico de custo líquido por fornecedor e cascata do preço, pronto para imprimir ou salvar em PDF.

## Recursos

- Números no formato brasileiro, inclusive durante a digitação.
- Recalcula em tempo real.
- Salva a simulação no navegador (localStorage) e exporta os dados em JSON.
- Tema escuro e claro, responsivo para celular.
- Todas as fórmulas comentadas no código para conferência do contador.

## Alíquotas

- **2026**: alíquotas oficiais do ano de teste (CBS 0,9% e IBS 0,1%), conferidas na base da [calculadora oficial da Receita Federal](https://github.com/ReceitaFederal/calculadora-rtc-regime-regular).
- **2027 em diante**: estimativas de referência (CBS 8,8% e IBS 17,7% no sistema completo), todas editáveis. **Confira as alíquotas vigentes antes de usar com o cliente.**

## Aviso

Ferramenta de simulação para apoio à decisão. Não substitui a análise do contador.
