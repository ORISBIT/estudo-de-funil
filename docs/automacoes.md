# Automações para testar depois das 37 aulas

[Casos simulados por aula](oficina.md) · Os identificadores 01 a 37 acompanham os exercícios da oficina.

**Estado atual — especificação.** As rotinas abaixo ainda não foram implementadas nem executadas. O primeiro ciclo usará dados de exemplo e produzirá relatórios locais. O objetivo é descobrir se o aluno pode avançar e explicar o motivo quando faltar informação.

## A1 · Conferir a entrega da loja

Ao registrar uma loja, ler a URL pública, o estado de acesso, o custo de renovação e as evidências de atendimento, pagamento e repasse. Produzir uma lista de etapas verificadas, pendentes e bloqueadas. Marcar o convite para a comunidade como opcional.

**Teste.** Uma vitrine que abre e exibe cartão, sem pedido confirmado, deve ficar com vitrine verificada e pagamento e repasse pendentes. O sistema não deve solicitar senhas nem códigos de acesso.

## A2 · Comparar oferta, carrinho e checkout

A cada revisão da oferta, comparar SKU, cor, quantidade, idioma, preço, prazo, destino, frete e política de retorno. Usar capturas de dados estruturados ou uma sessão de teste isolada. Interromper antes de enviar um pedido.

**Teste.** Um item verde de ¥5.890 e um total de ¥10.780 com dois itens devem gerar um aviso de carrinho misto. Sem destino, manter frete desconhecido. Se uma campanha terminar à meia-noite no Japão, comparar o preço e a mensagem antes e depois do horário. Registrar divergências sem editar a loja.

## A3 · Organizar a pesquisa de produtos

Ao importar uma lista de observações, agrupar por loja, modelo e variante. Manter origem, data, moeda, preço, prazo e evidência de interesse. Comparar tempo gasto por candidato com cotação válida em cada ferramenta.

**Teste.** Três anúncios da mesma loja para o mesmo item contam como três anúncios e uma oferta se as condições forem idênticas. Curtidas sem dados de compra deixam vendas desconhecidas. Não iniciar assinatura nem contatar fornecedores.

## A4 · Calcular o limite por pedido

Recalcular quando preço, frete, câmbio ou cotação mudarem. Usar valores em ienes por pedido e a mesma base para todos os percentuais. CPA significa custo de aquisição por pedido.

- Custo entregue = mercadoria + frete do fornecedor + outros custos variáveis ainda não incluídos.
- CPA de equilíbrio simplificado = receita do pedido − custo entregue − despesas estimadas.
- CPA alvo = CPA de equilíbrio simplificado − margem desejada em ienes.

Evitar contar uma despesa duas vezes. Não arredondar no meio da conta. Para um teto em ienes inteiros, arredondar para baixo no fim. Registrar a data da cotação e bloquear a recomendação quando faltar custo. Um resultado negativo indica que a meta é inviável mesmo sem publicidade.

| Caso de teste | Resultado esperado |
|---|---|
| Venda de ¥5.890, despesas de 5%, margem de 25%, custo desconhecido | ¥4.123 disponíveis para custo entregue e CPA juntos. CPA alvo pendente. |
| Mesma venda com custo hipotético de ¥2.623 | CPA alvo de ¥1.500. CPA de equilíbrio simplificado de ¥2.972,50. |
| Mesma venda com custo hipotético de ¥4.200 | CPA alvo de −¥77. Rever preço ou custo. |

Os percentuais são hipóteses didáticas. A cotação do produto real continua pendente. O cálculo não demonstra lucro líquido.

## A5 · Ligar página, criativo e campanha

Antes de comparar campanhas, ler a ficha do SKU, o texto original e a versão japonesa. Normalizar moeda e números, comparar marca, variante e preço e listar afirmações sem fonte, prazos vencidos e comentários editoriais. Preservar o trecho e o campo de referência em cada alerta. Na dúvida, encaminhar para revisão humana. Nenhuma rotina publica a página.

[Exemplo de entrada e revisão](pagina-de-vendas.md) · Testes 20 a 24 na oficina.

Após receber os dados da campanha, conferir moeda, período, janela de atribuição e versão do anúncio. Usar [a simulação do MiniFan](anuncios.md) para testar gasto sem pedidos, amostra pequena e distribuição desigual. Associar cada promessa a uma evidência, uma versão da página e um anúncio. Importar impressões, cliques, carrinhos, pedidos e gasto por versão. Comparar o CPA com A4.

**Teste.** Com gasto positivo e zero pedidos, indicar ausência de vendas e CPA indefinido. Se os cliques aumentarem sem aumento de carrinhos, sinalizar a página para revisão. Não alterar orçamento automaticamente.

## Critério de entrega final

1. Implementar A4 primeiro, com os três exemplos acima. Implementar A1 a A3 e integrar A5 depois de revisar os módulos restantes.
2. Rodar os casos com dados simulados. Registrar versão, entrada, esperado, observado e resultado. Repetir a execução para conferir consistência.
3. Usar dados autorizados da loja em modo de leitura e comparar com a conferência manual do aluno. Tratar campos ausentes como pendências.
4. Registrar falsos alarmes, tempo poupado e decisões que mudaram. Publicar uma demonstração anonimizada com instruções reproduzíveis. Manter compras, mensagens, publicações de campanha e mudanças em produção fora da simulação.

## A6 · Preparar criativos

[Fluxo de prévia local e testes de revisão](criativos.md). A implementação segue prevista para depois do estudo.
