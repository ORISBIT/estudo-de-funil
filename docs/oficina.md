# Oficina de comércio eletrônico no Japão

O fio condutor é um ventilador portátil. O aluno começa com uma vitrine gerada, escolhe uma variante e termina justificando se vale a pena anunciá-la. Cada atividade produz um material que pode ser revisado por outra pessoa.

[Mapa do curso](curso.md) · [Especificações de automação](automacoes.md)

Os casos abaixo são simulados. Os resultados esperados servem como critérios para os futuros testes.

## 1 · Entregar e medir o acesso

### 01 · Distinguir acesso de operação

**Demonstração e exercício.** Mostre uma loja que abre com pagamentos pendentes. Peça ao aluno para indicar o próximo bloqueio.

**Entrega do aluno.** Ficha de entrega com acesso, catálogo, pagamento e repasse separados.

**Teste 01 · A1.** `catalogo=sim, pagamento=desconhecido` → Exibir catálogo disponível e pagamento pendente.

### 02 · Medir adesão ao encontro

**Demonstração e exercício.** Desenhe os passos convite, inscrição e presença. Mostre como continuar sem entrar no grupo.

**Entrega do aluno.** Tabela com três contagens e taxa de presença entre inscritos.

**Teste 02 · A1.** `convites=20, inscritos=8, presentes=4` → Informar 50% de presença entre inscritos e 20% entre convidados.

### 03 · Validar o nome antes de abrir contas

**Demonstração e exercício.** Leia dois nomes em voz alta. Peça a três pessoas que os digitem sem ver a grafia.

**Entrega do aluno.** Lista de erros de digitação e escolha justificada.

**Teste 03 · A1.** `nome_escolhido=sim, dominio=desconhecido` → Manter disponibilidade do domínio pendente.

### 04 · Comparar o custo de manter o endereço

**Demonstração e exercício.** Coloque lado a lado endereço padrão, domínio avulso e pacote de hospedagem. Normalize os prazos.

**Entrega do aluno.** Planilha com moeda, período, itens opcionais e renovação.

**Teste 04 · A1.** `inicial=57.48 USD, meses=12, renovacao=ausente` → Exibir custo inicial e impedir projeção fechada de 24 meses.

### 05 · Localizar falhas do domínio

**Demonstração e exercício.** Mostre o endereço padrão funcionando e o personalizado indisponível. Peça uma hipótese por serviço.

**Entrega do aluno.** Mapa de responsabilidades e registro de acesso como visitante.

**Teste 05 · A1.** `padrao=abre, personalizado=falha` → Sinalizar domínio personalizado e preservar configuração.

## 2 · Conferir a experiência de compra

### 06 · Testar a entrada pelo produto

**Demonstração e exercício.** Abra o link direto em celular. Peça ao aluno que encontre preço, entrega e devolução sem recorrer à home.

**Entrega do aluno.** Ficha com localização de cada informação e lacunas.

**Teste 06 · A2.** `frete_home=gratis, frete_produto=ausente` → Alertar sobre a falta da condição no destino.

### 07 · Verificar a marca em tamanho real

**Demonstração e exercício.** Monte uma versão textual e uma inicial. Compare cabeçalho móvel, fundo escuro e aba do navegador.

**Entrega do aluno.** Prancha de três contextos com aprovação de leitura por outra pessoa.

**Teste 07 · A2.** `fundo=#FFFFFF, texto=#FFFFFF` → Sinalizar contraste nulo e solicitar revisão visual.

### 08 · Resolver uma devolução simulada

**Demonstração e exercício.** Apresente um pedido do dia 20 com prazos conflitantes. Peça que identifiquem a divergência antes da resposta.

**Entrega do aluno.** Matriz com prazo, custo de retorno e responsável pela revisão.

**Teste 08 · A2.** `pagina_dias=30, painel_dias=14` → Apontar conflito e suspender resposta automática.

### 09 · Testar o fim de uma promoção

**Demonstração e exercício.** Simule dois checkouts com o mesmo endereço no Japão, um minuto antes e um depois do fim anunciado.

**Entrega do aluno.** Registro de horário local, tarifa prevista e total observado.

**Teste 09 · A2.** `campanha=expirada, tarifa_prevista=500 JPY, tarifa_observada=0 JPY` → Sinalizar diferença de ¥500 para revisão.

### 10 · Verificar a operação antes de oferecer outro mercado

**Demonstração e exercício.** Compare os dados reais da operação com a documentação do provedor. Use um caso fictício de divergência.

**Entrega do aluno.** Checklist de país, aprovação, entrega e repasse com fonte e data.

**Teste 10 · A1.** `pais_operacao=JP, cadastro=BR, justificativa=ausente` → Solicitar revisão sem alterar país ou ativar provedor.

### 11 · Fechar o ciclo do atendimento

**Demonstração e exercício.** Simule uma pergunta sobre o produto e a resposta pelo canal publicado. Compare remetente e endereço da política.

**Entrega do aluno.** Registro anonimizado de envio, recebimento e retorno.

**Teste 11 · A1.** `envio=ok, recebimento=desconhecido` → Marcar suporte parcialmente verificado sem enviar mensagens.

## 3 · Escolher e precificar o produto

### 12 · Demonstrar um benefício observável

**Demonstração e exercício.** Compare o ventilador com uma alternativa mais barata no mesmo ambiente. Mostre uma característica verificável.

**Entrega do aluno.** Vídeo próprio de 15 segundos e lista de afirmações com evidência.

**Teste 12 · A3.** `beneficio=baixo_ruido, medicao=ausente` → Manter alegação pendente de prova.

### 13 · Separar anúncio de concorrente

**Demonstração e exercício.** Pesquise 携帯扇風機 e 送料無料. Agrupe por vendedor, variante, preço e entrega.

**Entrega do aluno.** Tabela com data, fonte e contagens de anúncios e ofertas.

**Teste 13 · A3.** `anuncios=3, vendedor=mesmo, condicoes=iguais` → Contar três anúncios e uma oferta.

### 14 · Comparar ofertas equivalentes

**Demonstração e exercício.** Revele de início o resultado esperado. Peça ao aluno que identifique um preço de acessório misturado ao do aparelho.

**Entrega do aluno.** Comparativo de três ofertas com acessórios, frete e prazo.

**Teste 14 · A3.** `item_a=ventilador, item_b=cabo` → Excluir o cabo do ranking de ventiladores.

### 15 · Transformar comentários em perguntas de pesquisa

**Demonstração e exercício.** Classifique exemplos fictícios em dúvida de compra, relato de uso e entretenimento. Redija uma pergunta frequente em japonês.

**Entrega do aluno.** Tabela anônima e resposta que distingue fatos de hipóteses.

**Teste 15 · A3.** `curtidas=500000, pedidos=desconhecido` → Manter vendas desconhecidas sem estimar conversão.

### 16 · Diagnosticar a perda de conversão

**Demonstração e exercício.** Compare duas versões com tráfego equivalente. Calcule cliques e carrinhos por mil impressões antes de decidir.

**Entrega do aluno.** Relatório com hipótese, variável controlada e próximo teste.

**Teste 16 · A3 e A5.** `impressoes_por_versao=1000, cliques=20/40, carrinhos=4/4` → Mostrar CTR de 2% e 4% com quatro carrinhos por mil em ambas.

### 17 · Avaliar o custo de uma ferramenta

**Demonstração e exercício.** Cronometre pesquisas com o mesmo objetivo e divida o tempo pelo número de candidatos com cotação válida.

**Entrega do aluno.** Comparativo de minutos por candidato e custo da assinatura separado.

**Teste 17 · A3.** `gratis=60min/3, paga=30min/2` → Mostrar 20 e 15 minutos por candidato sem concluir retorno financeiro.

### 18 · Rastrear uma variante até o fornecedor

**Demonstração e exercício.** Compare cor, SKU, destino e validade da cotação do fornecedor com o carrinho. Pare antes de qualquer pedido.

**Entrega do aluno.** Ficha de rastreabilidade da variante verde com prazo e custo datados.

**Teste 18 · A2 e A4.** `cor_loja=verde, cor_fornecedor=azul` → Bloquear a estimativa dessa variante até corrigir o vínculo.

### 19 · Decidir quanto gastar para obter um pedido

**Demonstração e exercício.** Comece pelos ¥5.890 observados. Desconte 5% de despesas e 25% de margem. Varie o custo entregue e explique o resultado.

**Entrega do aluno.** Ficha de preço com CPA alvo, limite de equilíbrio e decisão justificada.

**Teste 19 · A4.** `venda=5890 JPY, custo=2623 JPY, despesas=5%, margem=25%` → Calcular CPA alvo de ¥1.500 e equilíbrio simplificado de ¥2.972,50.

## 4 · Página de vendas

[Exemplo bilíngue e critérios de correção](pagina-de-vendas.md)

### 20 · Escrever para uma decisão

**Demonstração e exercício.** Mostre uma foto do ventilador e peça ao aluno que descreva uma cena de uso. Troque “o melhor do Japão” por uma frase que o comprador consiga conferir e um botão que descreva a próxima ação.

**Entrega do aluno.** Título, evidência e botão. Outra pessoa deve conseguir prever o que acontecerá ao tocar nele.

**Teste 20 · A5.** `alegacao=mais_vendido_no_Japao, fonte=ausente` → Sinalizar a comparação sem prova e pedir uma versão factual.

### 21 · Auditar o prazo anunciado

**Demonstração e exercício.** Compare a página e o carrinho às 23h59 e às 00h01 no Japão. Use uma promoção fictícia e registre a data completa e o fuso.

**Entrega do aluno.** Antes e depois da virada, com texto, tarifa, estoque e origem de eventuais avaliações.

**Teste 21 · A2 e A5.** `fim=2026-12-14T00:00+09:00, agora=2026-12-14T00:01+09:00, banner=ativo` → Apontar promoção vencida e solicitar revisão do banner.

### 22 · Validar uma hipótese de uso

**Demonstração e exercício.** Compare espera no ponto de ônibus e trabalho à mesa. Escreva uma pergunta neutra para cada contexto e identifique qual observação mudaria sua escolha.

**Entrega do aluno.** Ficha separando hipótese, evidência anônima e decisão. Sem dados, marcar a hipótese como aberta.

**Teste 22 · A3 e A5.** `origem=persona_sintetica, destino=avaliacoes` → Recusar o uso como depoimento e manter o texto como hipótese interna.

### 23 · Adaptar a abertura à pergunta

**Demonstração e exercício.** Escreva uma abertura para quem sente calor e outra para quem já procura o MiniFan verde. Mantenha SKU, preço e condições constantes. Compare adições ao carrinho por visita.

**Entrega do aluno.** Duas versões identificadas e uma tabela com o que mudou. Sem visitas, deixar a taxa indefinida.

**Teste 23 · A5.** `versao_A=5890 JPY, versao_B=5490 JPY, variavel=titulo` → Invalidar a comparação isolada de títulos porque o preço também mudou.

### 24 · Revisar a tradução antes da publicação

**Demonstração e exercício.** Entregue à IA uma ficha validada. Compare português e japonês campo a campo. Verifique se títulos, texto e imagens usam a mesma marca e se há comentários editoriais misturados à oferta.

**Entrega do aluno.** Página bilíngue revisada com origem das afirmações e uma lista de pendências. Concluir em prévia móvel.

**Teste 24 · A2 e A5.** `marca_esperada=MiniFan, marca_texto=Outra, avaliacoes=300, fonte=ausente, pergunta_editorial=sim` → Apontar três falhas independentes e manter o rascunho em revisão.

## 5 · Criativos

[Roteiros em japonês e critérios da automação A6](criativos.md)

### 25 · Importância do criativo

**Exercício autoral.** Compare uma abertura mostrando o produto com uma mostrando a situação de uso. Entregue uma prévia ou ficha com as decisões registradas.

**T25 · Dois preços distintos invalidam a comparação isolada das aberturas.**

### 26 · Três fases

**Exercício autoral.** Marque onde o vídeo prende atenção, demonstra o produto e orienta o próximo passo. Entregue uma prévia ou ficha com as decisões registradas.

**T26 · Roteiro sem CTA deve voltar para revisão.**

### 27 · Ferramentas de edição

**Exercício autoral.** Monte uma prévia vertical com narração própria e revise as legendas em japonês no celular. Entregue uma prévia ou ficha com as decisões registradas.

**T27 · Se a legenda anuncia a cor errada, sinalizar diferença antes de exportar.**

### 28 · Coleta de materiais

**Exercício autoral.** Use referências para planejar enquadramentos. Grave demonstrações próprias e registre a origem de cada mídia. Entregue uma prévia ou ficha com as decisões registradas.

**T28 · Clipe sem autorização registrada fica fora da prévia.**

## 6 · Anúncios

[Roteiro e dados da campanha simulada](anuncios.md)

### 29 · Introdução ao Facebook Ads

**Exercício autoral.** Escolha pedidos como resultado final e descreva quais sinais intermediários ajudam a diagnosticar perdas.

**Teste 29 · A5.** Impressões sem pedidos não contam como vendas.

### 30 · O que vamos precisar

**Exercício autoral.** Faça um inventário dos ativos e registre o responsável pela conta e pelo teste dos eventos.

**Teste 30 · A5.** Pixel cadastrado sem evento de teste fica pendente.

### 31 · Criando e configurando BM

**Exercício autoral.** Desenhe as etapas de acesso à conta, aprovação, vínculo com a loja e verificação de eventos.

**Teste 31 · A5.** Conta sem autorização de anúncio fica bloqueada para lançamento.

### 32 · Configurando colunas

**Exercício autoral.** Crie um relatório fixo com gasto, conversões e denominadores, mais moeda e período.

**Teste 32 · A5.** Linha sem moeda deve pedir correção antes da comparação.

### 33 · Nomenclaturas

**Exercício autoral.** Calcule CTR, CPC, CPM e CPA com a mesma amostra e justifique cada denominador.

**Teste 33 · A5.** Gasto positivo sem pedido deixa o CPA indefinido.

### 34 · Primeira campanha de teste CBO e ABO

**Exercício autoral.** Simule a distribuição por campanha e por conjunto com a mesma verba total e verifique se as versões receberam exposição comparável.

**Teste 34 · A5.** Se uma versão recebe quase toda a entrega, marcar a comparação como inconclusiva.

### 35 · Campanha de criativo dinâmico

**Exercício autoral.** Monte uma matriz de três mídias e três títulos com destino único e compare o que se consegue atribuir a cada versão.

**Teste 35 · A5.** Criativo sem página de destino válida fica pendente.

### 36 · Funil de vendas

**Exercício autoral.** Compare cliques, visitas, carrinhos e pedidos e proponha um teste para o estágio com a maior queda.

**Teste 36 · A5.** Cliques sem visitas registradas pedem verificação de carregamento e medição.

### 37 · Análise de métricas

**Exercício autoral.** Escreva uma decisão justificada pelo CPA, pela margem e pela quantidade de pedidos observados.

**Teste 37 · A5.** Dois pedidos abaixo da meta permitem continuar investigando, sem recomendação automática de escala.
