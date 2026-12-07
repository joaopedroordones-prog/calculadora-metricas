# Calculadora de Métricas de Anúncios

Página simples que calcula as principais métricas de uma campanha de anúncios (CTR, CPC, CPM, CPL, conversão, CPA, ticket médio e ROAS) a partir de seis números da campanha. Os resultados atualizam enquanto você digita.

Tudo fica em um único arquivo, o `index.html`, com HTML, CSS e JavaScript juntos e sem nenhuma biblioteca externa. A página não precisa de instalação nem de internet e não envia dados para lugar nenhum: os cálculos acontecem no próprio navegador.

## Como usar

1. Abra o arquivo `index.html` no navegador (dois cliques no arquivo já resolvem).
2. Preencha os campos da coluna **Entradas**:

   | Campo | O que é |
   | --- | --- |
   | Investimento | Quanto foi gasto na campanha, em reais |
   | Impressões | Quantas vezes o anúncio foi exibido |
   | Cliques | Quantas vezes o anúncio foi clicado |
   | Leads | Contatos gerados (cadastros, mensagens etc.) |
   | Vendas | Quantos leads viraram venda |
   | Receita | Total faturado com essas vendas, em reais |

3. Acompanhe os valores na coluna **Resultados**.
4. Use o botão **Limpar campos** para apagar tudo e começar de novo.

Não é preciso preencher todos os campos. Cada métrica usa só os campos de que precisa. Quando falta um deles, ou quando o divisor é zero, a métrica aparece como *sem dados*.

### Como digitar os números

Os campos aceitam o formato brasileiro:

- `1.234,56`, `1234,56` e `1234.56` são lidos como mil duzentos e trinta e quatro reais e cinquenta e seis centavos.
- `50.000` é lido como cinquenta mil (pontos em grupos de três dígitos contam como separador de milhar).
- `2.5` é lido como dois e meio (ponto fora desse padrão conta como decimal).
- Se você digitar `R$` ou espaços, eles são ignorados.
- Texto que não é número (por exemplo, `abc`) é tratado como campo vazio.

## Fórmulas

| Métrica | Nome completo | Fórmula | Exibição |
| --- | --- | --- | --- |
| CTR | Taxa de cliques | cliques ÷ impressões × 100 | porcentagem |
| CPC | Custo por clique | investimento ÷ cliques | reais |
| CPM | Custo por mil impressões | investimento ÷ impressões × 1.000 | reais |
| CPL | Custo por lead | investimento ÷ leads | reais |
| Conversão lead → venda | Taxa de conversão | vendas ÷ leads × 100 | porcentagem |
| CPA | Custo por aquisição (por venda) | investimento ÷ vendas | reais |
| Ticket médio | Valor médio de cada venda | receita ÷ vendas | reais |
| ROAS | Retorno sobre o investimento em anúncios | receita ÷ investimento | número |

Valores em reais aparecem sempre com duas casas decimais (`R$ 1.234,56`). Porcentagens e ROAS aparecem com até duas casas, sem zeros sobrando (`2%`, `2,5%`, `4`).

O ROAS indica quantos reais voltaram para cada real investido: um ROAS de `4` significa que cada R$ 1,00 em anúncios trouxe R$ 4,00 de receita.

## Exemplo

Com estas entradas:

| Campo | Valor |
| --- | --- |
| Investimento | R$ 1.000,00 |
| Impressões | 50.000 |
| Cliques | 1.000 |
| Leads | 100 |
| Vendas | 10 |
| Receita | R$ 4.000,00 |

a calculadora mostra:

| Métrica | Conta | Resultado |
| --- | --- | --- |
| CTR | 1.000 ÷ 50.000 × 100 | 2% |
| CPC | 1.000 ÷ 1.000 | R$ 1,00 |
| CPM | 1.000 ÷ 50.000 × 1.000 | R$ 20,00 |
| CPL | 1.000 ÷ 100 | R$ 10,00 |
| Conversão lead → venda | 10 ÷ 100 × 100 | 10% |
| CPA | 1.000 ÷ 10 | R$ 100,00 |
| Ticket médio | 4.000 ÷ 10 | R$ 400,00 |
| ROAS | 4.000 ÷ 1.000 | 4 |

## Estrutura do código

O JavaScript no fim do `index.html` está dividido em cinco partes:

1. `lerNumero`: converte o texto digitado em número, no formato brasileiro.
2. `dividir`: faz a divisão e devolve "sem dados" quando falta valor ou o divisor é zero.
3. `calcular`: aplica as fórmulas acima.
4. `formatar`: transforma os resultados em texto no padrão brasileiro (`R$`, vírgula, `%`).
5. Ligação com a página: recalcula a cada tecla digitada e cuida do botão **Limpar campos**.

As funções das partes 1 a 4 não dependem do navegador, então dá para testá-las também no Node.
