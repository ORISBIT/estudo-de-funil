# Oficina de anúncios para a Maru Market

A turma prepara uma campanha simulada para o MiniFan verde. A primeira entrega é uma ficha que permite repetir e auditar o teste.

## Preparar o experimento

- Registre variante, preço, moeda, destino e versão da página. Confira a mesma oferta no criativo e no carrinho.
- Use as duas aberturas da [oficina de criativos](criativos.md). Mantenha a demonstração e a chamada para ação iguais.
- Identifique campanha, conjunto, anúncio e variante em campos separados. Registre período, fuso e janela de atribuição.
- Simule a divisão do orçamento antes de comparar versões. Se uma versão receber quase toda a entrega, classifique o comparativo como inconclusivo.
- Confira o caminho visita → carrinho → checkout → pedido com eventos simulados. Mescle registros de compra apenas quando representarem o mesmo pedido.

## Ler o resultado

Os dados abaixo são fictícios. A margem e as despesas seguem as hipóteses do exercício de precificação. O custo entregue de ¥2.623 ainda precisa de cotação para a variante real.

| Gancho | Impressões | Cliques | Carrinhos | Pedidos | Gasto | CPA |
|---|---:|---:|---:|---:|---:|---:|
| Espera pelo ônibus | 2.000 | 60 | 6 | 0 | ¥1.200 | Indefinido |
| Produto na mão | 2.000 | 40 | 5 | 2 | ¥2.800 | ¥1.400 |

O primeiro gancho tem CTR de 3%, contra 2% do segundo. Apenas o segundo tem CPA calculável. Com o preço de ¥5.890 e as hipóteses acima, o CPA alvo é ¥1.500. Os dois pedidos do segundo gancho ainda são pouca evidência para aumentar o orçamento.

## Revisão humana

Compare os pedidos atribuídos ao anúncio com os registros da loja, usando o mesmo período e fuso. Se a moeda, a janela de atribuição ou a versão da página estiver ausente, marque o resultado como inconclusivo. Explique a etapa que merece revisão e qual observação mudaria sua decisão.

[Plano de automações](automacoes.md) · [Oficina completa](oficina.md)
