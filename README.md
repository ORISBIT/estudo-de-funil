# Estudo de funil — loja em japonês

Estudo de caso de uma oferta de dropshipping para o mercado japonês. A análise acompanha as chamadas para ação no Instagram, no YouTube e no WhatsApp.

## O que estamos construindo

Queremos criar um curso próprio de comércio eletrônico para brasileiros no Japão e testar automações que ajudem o aluno a operar uma loja. O estudo acompanha a distância entre receber uma vitrine e conseguir atender um pedido.

**37 de 37 aulas analisadas.** Esse número mede a revisão do estudo. As automações estão em planejamento.

1. [Do estudo ao curso próprio](docs/curso.md) reúne as evidências, as melhorias propostas e os exercícios das seis seções.
2. [Plano de automações](docs/automacoes.md) define entradas, regras, testes e condições para aplicar o aprendizado ao final do curso.
3. [Oficina com 37 exercícios e casos de teste](docs/oficina.md) transforma as aulas revisadas em atividades para a nossa versão do curso.

Os textos públicos são autorais. Vídeos, transcrições, capturas, contatos e credenciais ficam fora do Git.

4. [Página de vendas em japonês](docs/pagina-de-vendas.md) traz duas aberturas e um roteiro de revisão.

5. [Oficina de anúncios](docs/anuncios.md) compara duas versões e liga CPA à margem.

## YouTube · Dropshipping no Japão?

O arquivo de 6min43s foi transcrito localmente em português com Whisper. Quadros extraídos com FFmpeg permitiram conferir o relatório mostrado pelo apresentador. Os tempos são aproximados. [Vídeo original](https://www.youtube.com/watch?v=5q5Yjokj3Pw)

| Tempo | Observação | Interpretação |
|---|---|---|
| 0:00–0:41 | O apresentador descreve um mercado pouco explorado e revela o Japão por volta de 0:20. | A identificação tardia do país cria curiosidade. |
| 0:42–1:44 | Relata experiência no Japão, adaptação de produtos e faturamento milionário. | Usa experiência pessoal para construir credibilidade. O faturamento é uma alegação do apresentador. |
| 1:44–2:03 | Oferece uma loja pronta, descreve a estrutura como validada e indica o link da descrição. | A loja promete resolver a dificuldade de adaptar a oferta ao público japonês. |
| 3:12–3:56 | Anuncia conteúdo sobre produtos, cultura e anúncios e pede inscrição no canal. | Oferece um próximo passo de menor compromisso. |
| 3:56–6:23 | Compara números da Biblioteca de Anúncios da Meta para Japão, Brasil e Estados Unidos. | Recorre a uma demonstração para argumentar que há pouca concorrência no Japão. |
| 6:23–6:35 | Repete o convite para o canal e apresenta a loja como gratuita e exclusiva daquele vídeo. | A exclusividade incentiva o acesso pelo link da descrição. |

### O que o relatório mede

Aos 5:40, a tela identifica o escopo do relatório como anúncios sobre temas sociais, eleições ou política. Essa amostra é insuficiente para estimar a concorrência comercial entre lojas de dropshipping. Uma forma de demonstrar uma oferta própria seria exibir a loja entregue e as configurações que ainda dependem do cliente. [Quadro do relatório](https://www.youtube.com/watch?v=5q5Yjokj3Pw&t=340s)

## Instagram e WhatsApp

O Reel dura aproximadamente 48 segundos. A legenda pública convida a comentar “LOJA” para cadastrar-se em um aulão gratuito. Em um quadro próximo ao final, a palavra também aparece na tela. Essas observações vieram da reprodução no Chrome. O teste posterior com analyse_reel acessou o endereço público de forma anônima, transcreveu a fala em português e devolveu quatro quadros. O detector estimou cortes aos 13,90 e 39,93 segundos. Há mudanças de cena adicionais dentro dos segmentos classificados pelo algoritmo.

O humor apresenta situações de brasileiros trabalhando no Japão. Aos 33,42 s aparece o personagem que reclama da fábrica. Entre 42 e 47 s, outro personagem diz que vai comentar a palavra-chave e participar da aula gratuita. Aos 43,91 s a instrução também aparece escrita. O espectador vê um personagem executar verbalmente a mesma ação que a legenda pede. A transcrição automática contém erros em nomes e expressões. [Reel original](https://www.instagram.com/reels/DKbc3L6TEvQ/)

### Conversa de WhatsApp e link de resgate

Em 21/09/2026, a conversa registrada pelo participante teve três mensagens. Horários conforme a captura, com o conteúdo resumido.

| Horário | Quem escreveu | Mensagem e ação proposta |
|---|---|---|
| 07:53 | Participante | Pede para receber a loja. |
| 07:55 | Empresa | Oferece uma loja em japonês e acesso ao Método Primeiras Vendas. Estima menos de dez minutos para o resgate, indica um vídeo explicativo e disponibiliza ajuda pelo WhatsApp. |
| 08:11 | Empresa | Pergunta se o participante conseguiu avançar e oferece ajuda novamente. |

A resposta veio dois minutos após o pedido. O lembrete chegou 16 minutos depois da resposta. A conversa registra a cadência, mas deixa em aberto se houve automação, se o participante clicou ou se concluiu o resgate.

Em 11/12/2026, a [página enviada pelo WhatsApp](https://kikuti.ogaijinmilionario.com/obrigado-whats) abriu com um player incorporado da Panda Video e instruções para criar uma conta Shopify, selecionar o plano Basic, inserir dados de pagamento e voltar para receber o **modelo de loja**. A página anunciava três dias de teste e os três primeiros meses por “$1”. O texto não esclarecia a moeda, a periodicidade desse valor ou o preço posterior. Essas condições foram observadas na página da campanha e não verificadas em um checkout da Shopify.

O botão **Acessar Shopify** levava primeiro a um [formulário em ogm-web.prostore.ai](https://ogm-web.prostore.ai/lp/flow-1), que solicitava nome, e-mail e telefone. A página de origem instruía clicar nesse botão antes de continuar. A observação terminou no formulário, sem enviar dados ou ativar um plano. Naquela visita, o teste parou antes da adesão. As etapas seguintes foram registradas posteriormente pelo participante e estão descritas abaixo.

No funil, a promessa de uma loja pronta passa a ter uma condição operacional explícita: o visitante é orientado a ativar um plano de plataforma. O custo anunciado se refere à plataforma. A página inspecionada não esclarece se existe cobrança separada pelo modelo. Também permanece em aberto qual etapa levou o participante do Instagram ao WhatsApp.

## Página de inscrição e ferramentas

Em 11 de dezembro de 2026, a página da bio convidava o visitante a reservar uma vaga no evento online gratuito **A Última Onda**. A chamada destacava os primeiros R$ 10 mil em faturamento e se dirigia a iniciantes que não falam japonês. O valor expressa a promessa comercial da campanha. O botão de inscrição aparecia quatro vezes, dando ao visitante a oportunidade de se cadastrar antes ou depois de ler sobre o evento e o apresentador. [Página da bio](https://lp.ogaijinmilionario.com/bio)

Ao clicar no primeiro botão, abriu-se um formulário na própria página com **nome, e-mail e telefone**. O seletor de código do país apareceu com **+55**. A verificação terminou antes do envio. O destino após o cadastro e a ligação desse formulário com a conversa de WhatsApp relatada pelo participante seguem em aberto.

| Ferramenta | Evidência observada | O que ela permite concluir |
|---|---|---|
| Meta Pixel | A página inclui uma referência a `facebook.com/tr` com o evento `PageView`. | Há configuração para registrar visualizações. O disparo efetivo e um possível evento de cadastro ainda precisam de verificação. |
| Google Tag Manager | Um iframe aponta para `tracklabs.dropjapao.com/ns.html` com identificador de contêiner `GTM-`. | Há uma referência ao contêiner em um subdomínio personalizado. As tags ativas e o operador da infraestrutura permanecem desconhecidos. |
| WhatsApp | A página promete suporte por WhatsApp. O participante recebeu por esse canal uma mensagem sobre a loja e o método. | O canal participa da jornada. O gatilho da mensagem e a ferramenta de automação ainda precisam de confirmação. |
| Circle | O participante apontou a plataforma como possível área de membros. O link disponível leva à página comercial da própria Circle. | A plataforma oferece comunidades e cursos. Para atribuir seu uso ao Kikuti, falta uma página da comunidade ou outra evidência pública que vincule os dois. [Plataforma Circle](https://circle.so/platform) |

### O argumento de baixa concorrência

A página compara cerca de 130 mil **anúncios** no Japão com 6,6 milhões de **pessoas ou negócios** no Brasil. A diferença de unidade impede usar esses números para comparar a quantidade de concorrentes. O [relatório exibido no vídeo](https://www.youtube.com/watch?v=5q5Yjokj3Pw&t=340s) também tem um recorte específico de temas sociais, eleições e política. Para quem pretende adaptar a oferta, uma demonstração verificável seria mostrar a loja entregue e percorrer as etapas que ainda cabem ao cliente.

### Segunda página de resgate

A [segunda página](https://kikuti.ogaijinmilionario.com/obrigado-whats-2) anuncia acesso gratuito ao Método Primeiras Vendas e a uma loja completa com produtos selecionados. O botão principal encaminha à comunidade. Quem já possui conta encontra um [link de login](https://comunidade.ogaijinmilionario.com/home). O player Panda Video indica duração de 2min51s. A descrição documenta o texto público ao redor do player. A fala do vídeo permanece sem transcrição.

## Do resgate à primeira tarefa na comunidade

Após a adesão à Shopify relatada pelo participante, o contato no WhatsApp confirmou a ativação do plano e enviou a segunda página de resgate. A mensagem orienta o participante a acessar o Método Primeiras Vendas e concluir o resgate da loja na primeira aula. [Segunda página de resgate](https://kikuti.ogaijinmilionario.com/obrigado-whats-2)

A comunidade O Gaijin Milionário usa a Circle no cadastro de membros. O e-mail de verificação identifica a Circle no rodapé. Após o cadastro, a tela de boas-vindas convida o membro a acessar o Método Primeiras Vendas. Na captura, o curso exibe 6 seções, 37 aulas e 5 h 47 min.

**A primeira tarefa do checklist da comunidade é baixar o aplicativo no celular.** O checklist exibe “0 de 1 concluído” e a instrução “Baixe o aplicativo da Comunidade no seu celular!”. No iPhone, o destino apresentado é a ficha do **Circle Communities** na App Store, com o botão **Obter**. A captura registra a chegada à loja de aplicativos. A instalação e o primeiro acesso pelo app ainda aguardam confirmação.
