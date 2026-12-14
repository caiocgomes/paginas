

===== brief.md =====

# Conselho: áreas que precisam de um harness específico

## Contexto

Estamos desenhando um curso sobre construir um harness de agente. O caso âncora atual é um escritório de advocacia: o aluno constrói um agente que lê contratos, compara com um playbook, marca cláusulas fora do padrão, cita página e parágrafo, não vaza dado confidencial e prova com números que bate um agente genérico do mesmo modelo.

A tese do curso é que o harness de programação funciona bem porque o ambiente oferece prova barata: compilador, teste, código de saída, git. Em outros domínios, essa prova não vem pronta. O harness específico é o que incorpora o contexto, as ferramentas, as permissões, o estado, o verificador, o log, o orçamento e a avaliação daquele domínio.

O curso quer exemplos. Não quer um tour de indústrias e não quer confundir harness específico com aplicativo vertical, chatbot com retrieval ou workflow fixo. A pergunta é: onde o harness específico adiciona uma camada que um harness genérico não adiciona, e onde essa camada é justificada pelo valor ou pelo risco?

## O que é um harness específico, para esta conversa

Software ao redor do modelo que:

- monta o contexto com fontes, normas, playbooks e estado do domínio;
- oferece ferramentas próprias do domínio;
- impõe permissões, aprovação humana, confidencialidade e trilha de auditoria;
- guarda estado entre passos e entre sessões;
- verifica o resultado com um verificador do domínio, não só com "o modelo disse";
- registra trace, custo e recebimento;
- limita passos, tempo, tokens e dinheiro;
- avalia o sistema em um conjunto de tarefas com gabarito.

Um aplicativo vertical pode ter tudo isso, mas a pergunta é se o harness é a parte que resolve o problema ou se é só a interface. Um workflow fixo pode ser suficiente quando o caminho é previsível. Um chatbot com retrieval pode ser suficiente quando a resposta é uma consulta, não uma ação com consequência.

## Pedido

Quero uma lista extensa, não uma lista de dez. Pense em 30 a 40 áreas, agrupadas por famílias, e seja explícito sobre onde um harness específico é realmente necessário e onde não é.

Para cada área, dê:

1. **Área ou subárea.** Seja específico: não "saúde", mas "reconciliação de medicamentos na alta hospitalar" ou "revisão de prontuário para auditoria". 
2. **Por que o harness genérico falha.** Qual parte concreta: contexto proprietário, ferramenta que não existe, permissão, estado longo, verificação cara, risco de vazamento, avaliação sem gabarito.
3. **O que o harness específico adiciona.** Ferramentas, fontes, verificadores, políticas, estado, avaliação. Não liste "melhor prompt".
4. **Como se prova que acertou.** Qual é o verificador barato, se existe; ou quem é o humano que assina; ou qual é o teste de consistência.
5. **Quem paga e por quê.** Comprador, risco econômico, multa, custo de erro, ganho de tempo. Não invente tamanho de mercado.
6. **Veredito.** Uma destas: "harness específico obrigatório", "harness específico defensável", "workflow ou retrieval resolve", "genérico basta".
7. **Potencial para o curso.** "Caso âncora", "bloco", "exemplo de contraste", "não usar".
8. **Risco.** O que faria essa área ser uma armadilha para o curso: dado sensível, regulação, gabarito caro, avaliação impossível, ciclo de venda longo.

Agrupe em famílias. Algumas famílias candidatas, sem obrigação de seguir:

- profissões reguladas e documentos: direito, saúde, contabilidade, auditoria, tributos, compliance, seguros, trials clínicos, farmacovigilância;
- ciência e engenharia: pesquisa, física com CAS, bioinformática, química, materiais, clima, CAD/PLM, EDA, robótica, manufatura;
- finanças: risco, crédito, fraude, KYC/AML, tesouraria, disputas de pagamento, atuária;
- operações: procurement, logística, alfândega, inventário, programação, field service, agricultura, energia, telecom;
- software e infraestrutura: coding, SRE, incident response, segurança, data engineering, migração, QA, modernização de legado;
- criação e conhecimento: jornalismo e checagem, edição, tradução, educação, currículo, cinema/VFX, música, jogos, arquitetura;
- setor público e defesa: política, compras, benefícios, justiça, emergência, inteligência, defesa;
- plataforma e cliente: suporte, CRM, vendas, RH, recrutamento, legal ops, e-discovery, revisão de documentos.

Não precisa cobrir todas as famílias com o mesmo peso. O que importa é a qualidade do mecanismo.

## O que também quero

- **Cinco melhores casos para um curso** de 10 h, considerando: o aluno consegue construir; o verificador é visível; o júri entende; o caso não é clichê; o risco é controlável.
- **Cinco piores casos** para o curso, com o motivo.
- **Três harnesses específicos que já existem** e que são bons exemplos de uma camada construída em cima de um harness base. Podem ser de pesquisa, de direito, de código, de finanças, de ciência. Diga o que eles adicionam.
- **Onde a conversa pode estar errada.** Se o conceito de "harness específico" estiver sendo usado de forma larga demais, ataque. Se uma área precisar de workflow, não de harness, diga. Se uma área precisar de runtime ou de infraestrutura, diga.

## Restrições

- Nada de números de mercado inventados. Se citar um número, diga a fonte e marque como não verificado se não puder confirmar.
- Nada de dados pessoais ou confidenciais. Não precisamos de nomes de clientes, pessoas ou empresas.
- Não trate "harness" como sinônimo de "agente". O harness é a camada de contexto, ferramentas, permissões, estado, verificação, log, orçamento e avaliação.
- Não faça uma lista de indústrias com uma frase cada. O valor está no mecanismo: o que quebra, o que o específico adiciona, como se prova.
- Se uma área for atraente mas o verificador for caro ou o dado for sensível, coloque isso no veredito e no risco. O curso precisa de casos que funcionem com dados públicos ou sintéticos.
- Extensão: 2.000 a 3.000 palavras. Use tabelas ou listas quando ajudarem. O conselho vai comparar e criticar as listas; a originalidade importa menos que a clareza do mecanismo.


===== rodada2.md =====

Segunda rodada. Abaixo estão as propostas dos outros conselheiros. Você já viu a sua.

__OUTRAS__

## O que quero agora

Não repita a sua lista. Faça uma crítica cruzada e feche posição.

1. **Três furos de cada proposta alheia.** Para cada furo, diga o mecanismo de falha: o que exatamente está sendo confundido ou superestimado. Não use "é vago" ou "faltou exemplo"; aponte a confusão.
2. **O que você adota.** Liste as ideias dos outros que mudaram a sua visão, com uma frase cada.
3. **Posição sobre as divergências.** Responda diretamente:
   - O caso âncora de contrato é forte ou clichê demais? Se for fraco, qual deveria ser o âncora?
   - Quais áreas são realmente "harness específico" e quais são workflow, retrieval, solver, motor de regras ou runtime?
   - "Harness de execução" e "harness de avaliação" devem ser tratados como uma coisa ou como artefatos separados no curso?
   - Qual é o papel do verificador humano? Quando "humano assina" é prova suficiente e quando é só aprovação?
   - Qual é o melhor caso para mostrar prova binária e barata? Contabilidade, fatura, migração, CAS, outro?
   - O curso deve manter o âncora jurídico e usar contabilidade/fatura como bloco, ou trocar o âncora?
4. **Ataque as objeções do agregador.** O agregador está preocupado com cinco coisas: (a) o curso pode virar curso de compliance, com permissão e auditoria ocupando o lugar do verificador; (b) a lista de 40 áreas é agenda de pesquisa, não currículo de 10 h; (c) "harness específico" pode ser só um aplicativo vertical com RAG; (d) os melhores casos podem ser trabalhosos demais para o aluno; (e) o âncora de contrato tem o verificador mais fraco dos cinco. Diga onde o agregador está exagerando e onde está certo.
5. **Plano final fechado.** Entregue:
   - uma regra de decisão de 4 perguntas, em uma frase cada;
   - os 5 melhores casos para o curso, em ordem, com papel de cada um: âncora, bloco, contraste ou exercício curto;
   - os 3 piores casos, com o motivo em uma frase;
   - 3 exemplos existentes de harness específico em cima de uma base, dizendo o que exatamente a camada adiciona e qual é a prova;
   - uma lista de 10 áreas que parecem específicas mas devem ficar de fora do curso, com o motivo.
6. **Limite:** 1.500 a 2.000 palavras. Seja concreto. Se citar fato externo, marque o que não foi verificado.


===== r1_status.json =====

[
  {
    "cadeira": "openai-codex-gpt-6-2-sol",
    "label": "openai-codex:gpt-6.2-sol",
    "ok": true,
    "segundos": 107.7,
    "palavras": 2881
  },
  {
    "cadeira": "deepseek-deepseek-v4-pro",
    "label": "deepseek:deepseek-v4-pro",
    "ok": true,
    "segundos": 172.7,
    "palavras": 3912
  },
  {
    "cadeira": "anthropic-claude-opus-5-5",
    "label": "anthropic:claude-opus-5-5",
    "ok": true,
    "segundos": 130.2,
    "palavras": 3351
  },
  {
    "cadeira": "zai-glm-5-3-flashx",
    "label": "zai:glm-5.3-flashx",
    "ok": true,
    "segundos": 67.8,
    "palavras": 3178
  }
]

===== r1_openai-codex-gpt-6-2-sol.md =====

Organize a resposta por **tipo de prova**, não por prestígio da indústria. A tese mais forte é: **um harness específico se justifica quando o agente precisa escolher o próximo passo, mas a evidência, as permissões e o critério de aceitação não podem ficar a cargo do modelo**. Se a rota é conhecida, prefira workflow. Se a tarefa é localizar e explicar informação, retrieval pode bastar. Se o trabalho é aberto, reversível e não exige evidência institucional, o genérico pode bastar.

Defina a régua logo no início: **obrigatório** significa “se houver um agente com este escopo, ele precisa desses controles”, não “esta atividade precisa de IA”. **Defensável** significa que existe uma hipótese de ganho sobre um workflow mais barato, a testar. Em cada exemplo, explicite o limite entre conferir uma propriedade mecânica e validar uma decisão de negócio.

### Mapa de 36 áreas

Use seis tabelas com colunas **Área | Falha → camada específica | Prova | Comprador e motivo | Veredito; curso; risco**. Este conteúdo dá mecanismos distintos sem ultrapassar a extensão.

#### Direito, auditoria e administração pública

| Área | Falha → camada específica | Prova | Comprador e motivo | Veredito; curso; risco |
|---|---|---|---|---|
| Revisão de contratos contra playbook | Texto extraído perde posição, anexos e exceções autorizadas → registro de páginas, precedência documental, playbook versionado e permissões por caso. | Verificar citação e localização na versão certa; advogado rotula desvio e gravidade. | Jurídico; reduz tempo de revisão e omissões. | **Harness específico obrigatório**; **caso âncora**; layout sintético fácil demais. |
| E-discovery: privilégio e revisão | Acesso a um documento não implica permissão para exportá-lo; duplicatas e famílias se separam → custódia, agrupamento, bloqueio de exportação e fila de revisão. | Hashes e integridade das famílias; advogado arbitra amostra de privilégio. | Contencioso; evita divulgação indevida e retrabalho. | **Harness específico obrigatório**; **bloco**; gabarito jurídico caro. |
| Auditoria de controles de compras | O relatório pode citar evidência de outro período ou entidade → população congelada, amostra reproduzível e vínculo controle–evidência–exceção. | Reexecutar testes sobre a mesma população; auditor assina as exceções. | Auditoria interna; reduz coleta e falhas de cobertura. | **Harness específico defensável**; **caso âncora**; fixture pode degenerar em checklist. |
| IVA/ICMS em operações padronizadas | O modelo improvisa regras e vigências → tabelas oficiais versionadas e motor determinístico. | Recalcular casos de referência e confrontar com documentos fiscais. | Fiscal; reduz correções e exposição a multas. | **Workflow ou retrieval resolve**; **exemplo de contraste**; escopo multijurisdição engana. |
| Triagem de benefícios com documentos faltantes | Conversa não representa validade, recurso ou prazo → ficha persistente, regras vigentes e fila humana; sem indeferimento automático. | Casos sintéticos nas fronteiras da regra; servidor confirma decisão. | Órgão gestor; reduz devoluções e atrasos indevidos. | **Harness específico defensável**; **bloco**; vieses e regras locais difíceis de simular. |
| Consulta a manual de contratação pública | Conhecimento genérico ignora edição e vigência → busca por versão e links para trechos, sem formalizar atos. | Citação corresponde à regra vigente na data consultada. | Unidade de compras; economiza consultas repetidas. | **Workflow ou retrieval resolve**; **exemplo de contraste**; parecer jurídico é outro escopo. |

#### Saúde administrativa e seguros

| Área | Falha → camada específica | Prova | Comprador e motivo | Veredito; curso; risco |
|---|---|---|---|---|
| Reconciliação de medicamentos na alta | Listas de admissão, internação e alta têm proveniências diferentes → normalização, estado por medicamento e aprovação clínica; sem editar prescrição. | Conferir pares e discrepâncias; farmacêutico confirma intenção e resolução. | Hospital; reduz discrepâncias e revisão manual. | **Harness específico obrigatório**; **não usar**; dados sensíveis e gabarito clínico caro. |
| Auditoria de prontuário para faturamento | Menção textual não prova elegibilidade; códigos dependem de edição e pagador → política versionada, evidência por item e fila de codificação. | Regras mecânicas mais revisão por codificador. | Ciclo de receita; reduz glosas e correções. | **Harness específico defensável**; **bloco**; alto risco de sugerir cobrança sem respaldo. |
| Pendências de autorização prévia | Documentos e estado mudam por pagador e por caso → checklist versionado, fila de pendências e recibos de envio. | Pacote reproduzível e recibo; aprovação do pagador não mede sozinha a qualidade. | Prestador; reduz contatos e atrasos. | **Harness específico defensável**; **bloco**; integração proprietária e dados de saúde. |
| Sinistro patrimonial: cobertura preliminar | A apólice-base pode ser alterada por endosso; laudos conflitam → linha do tempo, resolução de versões e aprovação antes de comunicar. | Refazer vínculos entre evento, vigência e cláusula; regulador de sinistro valida interpretação. | Seguradora; reduz reanálise e litígio. | **Harness específico defensável**; **bloco**; decisões históricas não são gabarito neutro. |
| FAQ sobre preparo administrativo para exames | Modelo pode usar orientação desatualizada → base aprovada por unidade e escalonamento fora do catálogo. | Resposta coincide com a instrução vigente. | Rede de atendimento; reduz contatos repetitivos. | **Workflow ou retrieval resolve**; **exemplo de contraste**; não incluir recomendação individual. |

#### Finanças e pagamentos

| Área | Falha → camada específica | Prova | Comprador e motivo | Veredito; curso; risco |
|---|---|---|---|---|
| Disputas de cartão: dossiê de contestação | Motivo, prazo e evidências vêm de sistemas distintos → busca por transação, máquina de estados e exportação com redução de dados. | Regras do motivo, completude, prazo e nenhum dado vedado no pacote; resultado da disputa é secundário. | Operações de pagamento; reduz perdas e montagem manual. | **Harness específico defensável**; **caso âncora**; regras mudam; congelar versão didática. |
| Reconciliação de caixa com exceções | Relações muitos-para-muitos e estornos exigem estado → consultas tipadas, correspondências candidatas e bloqueio de baixa sem aprovação. | Conservação de valores, nenhuma dupla baixa e gabarito de lançamentos pareados. | Tesouraria; reduz trabalho e saldos incorretos. | **Harness específico defensável**; **caso âncora**; comparação obrigatória com pareamento determinístico. |
| Investigação AML de alertas | Conexão não prova suspeita; dados têm acesso restrito → grafo com fontes, cronologia, separação de acesso e revisão. | Reproduzir trilha e justificar escalonamento; analista assina, sem “verdade” inferida do arquivo histórico. | Compliance; reduz investigação repetitiva e exposição regulatória. | **Harness específico obrigatório**; **não usar**; dados sensíveis e rótulos enviesados. |
| Exceções em underwriting de crédito empresarial | Política, garantias e covenants variam por operação → calculadoras, evidência versionada e alçadas; sem decisão autônoma. | Recalcular razões e limites; comitê arbitra exceções. | Risco de crédito; controla exposição e retrabalho. | **Harness específico obrigatório**; **não usar**; aprovação passada não valida justiça nem risco. |
| Cenários de liquidez sobre dados congelados | Aritmética textual não respeita datas e moeda → motor de fluxo de caixa, calendários e cenários versionados. | Recalcular fluxos, testar invariantes e reproduzir o cenário. | Tesouraria; evita erro de planejamento. | **Workflow ou retrieval resolve**; **exemplo de contraste**; simulador não precisa ser agente. |
| Extração de covenants para monitoramento | Definições e aditivos alteram fórmulas e datas → resolver precedência, representar fórmulas e manter calendário de obrigações. | Casos aprovados de cálculo e conferência jurídica da definição. | Gestão de crédito; evita alertas perdidos ou falsos. | **Harness específico defensável**; **bloco**; preparar contratos sintéticos coerentes dá trabalho. |

#### Operações e infraestrutura física

| Área | Falha → camada específica | Prova | Comprador e motivo | Veredito; curso; risco |
|---|---|---|---|---|
| Compras: exceções no confronto pedido–recebimento–fatura | Entrega parcial, unidade e tolerância complicam o confronto → consultas ao ERP, estado por linha e bloqueio de pagamento. | Quantidades e totais fecham; detectar duplicatas e reproduzir encaminhamentos. | Contas a pagar; evita pagamentos errados e atrasos. | **Harness específico defensável**; **caso âncora**; confronto padrão é workflow, não caso de agente. |
| Logística: replanejamento de entregas interrompidas | Um plano plausível viola janelas ou capacidade → estado de rotas, solver e aprovação para compromissos externos. | Checar viabilidade e simular custo/atraso sob as mesmas condições. | Operador logístico; reduz reentregas e penalidades. | **Harness específico defensável**; **bloco**; simulador idealizado favorece falsamente o agente. |
| Alfândega: classificação de itens ambíguos | Descrição incompleta e decisões locais → recuperação de notas legais, histórico versionado e perguntas sobre atributos faltantes. | Especialista confirma código e fundamentação; validar código não valida classificação. | Importador ou despachante; reduz retenção e correções. | **Harness específico defensável**; **bloco**; casos públicos podem não conter atributos decisivos. |
| Inventário: reposição com parâmetros estáveis | Texto não garante estoques mínimos ou múltiplos de lote → regras ou otimizador com dados transacionais. | Backtest com rupturas, excesso e restrições. | Planejamento; reduz capital parado e falta de produto. | **Workflow ou retrieval resolve**; **exemplo de contraste**; não atribuir ao agente mérito do otimizador. |
| Field service: triagem de manutenção predial | Manual errado para o equipamento e histórico fragmentado → ferramenta por ativo e versão, fila de ordens e alçada; sem comando físico. | Técnico confirma diagnóstico; conferir peça compatível e ordem correta. | Facilities; reduz deslocamentos e indisponibilidade. | **Harness específico defensável**; **bloco**; diagnóstico real raramente vem bem rotulado. |
| Consumo elétrico: conferência de faturas multissítio | Tarifas, demanda e datas exigem registros e aritmética → ingestão versionada, cálculo tarifário e fila de divergências. | Recalcular valores e distinguir erro de medição de erro de cobrança. | Gestão de energia; recupera cobranças e reduz conferência. | **Workflow ou retrieval resolve**; **exemplo de contraste**; tarifas pouco representativas podem trivializar a tarefa. |

#### Engenharia, software e dados

| Área | Falha → camada específica | Prova | Comprador e motivo | Veredito; curso; risco |
|---|---|---|---|---|
| Migração SQL com equivalência semântica | Compilar não preserva nulos, duplicatas ou fuso → dois motores isolados, fixtures pareadas e comparação de resultados. | Testes diferenciais e casos-limite ocultos; ordem só quando contratual. | Engenharia de dados; evita regressões silenciosas. | **Harness específico defensável**; **caso âncora**; fixtures ingênuas deixam traduções erradas passar. |
| SRE: triagem de incidentes em leitura | Logs e deploys não compartilham janela ou identidade → consultas autorizadas, mapa de serviço, orçamento de consultas e retrospectiva anexada. | Reproduzir evidência e cronologia; responsável valida hipótese, não causalidade inventada. | Operações; reduz tempo de triagem. | **Harness específico obrigatório**; **bloco**; telemetria sensível e incidentes reais sem gabarito limpo. |
| Evolução de esquema com consumidores ativos | Teste local não vê contratos de consumidores → grafo de dependências, catálogo de contratos e verificador de compatibilidade. | Executar contratos antigos e testar leitura/escrita nas versões suportadas. | Plataforma de dados; evita quebra a jusante. | **Harness específico defensável**; **bloco**; se as regras cobrem tudo, CI basta. |
| QA de regras contábeis em software | Unidade de teste não cobre efeitos entre lançamentos → gerador de transações, oráculos de domínio e isolamento de efeitos. | Partidas dobradas, idempotência, reversões e fechamento em fixtures ocultas. | Engenharia de produto; evita regressões financeiras. | **Harness específico defensável**; **bloco**; invariantes não provam a política contábil. |
| CAD/PLM: impacto de troca de componente | Revisões e listas de materiais divergem → grafo por configuração, unidades e controle de alteração. | Explodir a lista de materiais novamente; engenheiro valida impacto funcional. | Engenharia de produto; evita compra incompatível e retrabalho. | **Harness específico defensável**; **bloco**; PLM proprietário e dados difíceis de imitar. |
| EDA: correção de restrições em circuito didático | Simulação aprovada não garante temporização ou equivalência → simulador, análise temporal e checagem formal em sandbox. | Casos ocultos, equivalência no escopo e margens nas condições especificadas. | Projeto digital; reduz iterações e falhas tardias. | **Harness específico defensável**; **bloco**; configuração e teoria consomem aula. |
| Derivação algébrica com CAS | Manipulação textual omite hipóteses → CAS, domínio explícito e testes para pontos singulares. | Equivalência simbólica sob hipóteses; amostragem apenas como teste auxiliar. | Ensino ou pesquisa; reduz erro de cálculo. | **Workflow ou retrieval resolve**; **exemplo de contraste**; verificador bom não torna necessário um harness completo. |

#### Conhecimento, criação e atendimento

| Área | Falha → camada específica | Prova | Comprador e motivo | Veredito; curso; risco |
|---|---|---|---|---|
| Checagem jornalística de afirmações numéricas | Número correto pode usar período, população ou denominador incorreto → cópias das fontes, tabelas e recálculo rastreável. | Reproduzir cálculo na edição certa; editor valida enquadramento. | Redação; reduz correções e custo editorial. | **Harness específico defensável**; **bloco**; restringir a afirmações verificáveis. |
| Tradução de interface com placeholders | Texto fluente quebra marcadores, plural ou limites → parser, glossário versionado, lint e prévia. | Igualdade estrutural dos marcadores e renderização; revisão linguística por amostra. | Localização; evita defeitos no produto. | **Workflow ou retrieval resolve**; **exemplo de contraste**; bom lint não implica rotina agentiva. |
| Suporte com reembolso e reativação | Consulta vira escrita; repetição pode gerar reembolso duplo → alçadas, estado do chamado, idempotência e recibos. | Reconciliação com ledger e testes de replay e acesso negado. | Operações de atendimento; evita perdas e escaladas. | **Harness específico obrigatório**; **bloco**; FAQ isolada é retrieval; política fixa pode ser workflow. |
| Ideação de personagens para ficção | Não há falha estrutural em brainstorming reversível → nenhum componente de domínio necessário. | Autor seleciona ideias; preferência não é gabarito objetivo. | Equipe criativa; ganha opções rapidamente. | **Genérico basta**; **exemplo de contraste**; métrica automática de originalidade cria falsa precisão. |
| Rascunho de perguntas de estudo sobre texto público | Erros são revisáveis; contexto pode ser fornecido diretamente → nenhuma camada especial no escopo de rascunho. | Professor confere conteúdo e adequação. | Docente ou equipe editorial; poupa preparação. | **Genérico basta**; **exemplo de contraste**; avaliação oficial é outro problema. |
| Revisão de continuidade de roteiro filmável | Ordem de cenas não é cronologia narrativa → estado por personagem e objeto, fontes por cena e regras temporais. | Contradições semeadas mais validação pelo continuísta. | Produção audiovisual; evita retrabalho e refilmagem. | **Harness específico defensável**; **bloco**; exceções criativas não são erros. |

### Escolhas pedagógicas

**Cinco melhores, em ordem sugerida:** contratos com playbook, pela combinação de evidência e confidencialidade; migração SQL, pelo oráculo executável; exceções em compras, por separar claramente regra, investigação e autorização; dossiês de disputas, por prazo, evidência e exportação controlada; reconciliação de caixa, pelos invariantes visíveis e pelo confronto honesto com algoritmos não agentivos. Não tente implementar cinco: um caso completo, um bloco transferível e contrastes curtos. Entregue conectores simulados, fixtures e contrato do verificador prontos; deixe aos alunos as decisões sobre estado, políticas e composição de ferramentas.

**Cinco piores:** reconciliação de medicamentos, porque detectar discrepância não valida decisão clínica; AML, porque alertas históricos não são verdade independente; crédito empresarial, porque a aprovação passada não prova qualidade nem equidade; benefícios públicos em implantação real, porque vigência, apelações e grupos afetados dificilmente cabem nas fixtures; EDA como âncora generalista, porque apesar do bom oráculo, instalação e pré-requisitos podem consumir a aula. Os dois últimos ainda podem funcionar no recorte de bloco indicado.

### Três exemplos existentes: rotular pelo que realmente demonstram

- **Inspect AI + integração SWE-bench do Inspect Evals**: exemplo de **harness de avaliação** específico sobre uma base reutilizável. Acrescenta instâncias ligadas a repositórios, ambientes de execução e avaliação de patches por testes. Não atribuir a ele políticas de produção nem confundir passar nos testes com equivalência plena.
- **STORM, do Stanford OVAL, sobre DSPy**: exemplo de **camada de pesquisa e redação**. Acrescenta perspectivas de pesquisa, busca, organização de fontes, esboço e composição com citações. DSPy é a base de composição; citações rastreáveis não provam que a fonte sustenta cada afirmação. É útil justamente por estar perto da fronteira com workflow.
- **FinRobot sobre AutoGen, na implementação descrita pelo projeto**: exemplo de **ferramentas e rotinas para análise financeira** por cima de orquestração geral. Acrescenta acesso a dados e documentos financeiros, procedimentos analíticos e apoio a relatórios. Não apresentar como sistema auditado para decisões ou operações financeiras. Citar documentação primária para os três, distinguindo arquitetura publicada de capacidades efetivamente verificadas.

### Ataque à tese e desenho da prova

O erro conceitual mais provável é chamar de harness qualquer software confiável ao redor do modelo. Um parser de PDF é infraestrutura; isolamento, segredos e limites são runtime; uma calculadora de tributos é motor de regras; um conjunto de testes é avaliação. A contribuição do harness específico está em **ligar** componentes de domínio às decisões do agente: o que ele pode consultar ou fazer, em que estado, com qual evidência e sob qual critério de parada. Se a mesma ligação funciona com um caminho fixo, a solução pode ser um workflow, mesmo com LLM em uma etapa. Não dê autonomia a um processo só para demonstrar o conceito.

Para provar o ganho do curso, use **mesmo modelo, mesmo conjunto oculto, mesmo teto de custo** e três condições: genérico com acesso legítimo às mesmas fontes, workflow forte e harness específico. Separe o ganho de dar acesso a dados do ganho de orquestrar; uma ablação pode retirar o verificador mantendo as ferramentas. Em contratos, reporte precisão e cobertura dos desvios, omissões graves, localização correta, tempo/custo e violações em testes de permissão. Use abstenções como categoria explícita, não como acertos; teste exportações e logs com dados-canário sintéticos. “Nenhum vazamento observado no teste” não significa “não vaza”. O resultado que interessa ao conselho é **onde o harness ganha, onde empata e quanto custa manter a camada que produz a prova**.

===== r1_deepseek-deepseek-v4-pro.md =====

A tese do curso só fica útil se o recorte for duro: **harness específico é o que altera o loop de ação do agente e cria uma prova que o harness genérico não consegue produzir**. Se a especificidade for só prompt melhor, índice RAG ou layout de aplicativo, não é harness; é vertical. Se o caminho for previsível e repetível, workflow ou retrieval resolve. Se o problema exigir controle determinístico de segurança, o harness é apenas a interface de um runtime/infraestrutura que não se ensina em 10 horas.

Abaixo, as áreas estão agrupadas por mecanismo, não por indústria. O que interessa é o que quebra no genérico, o que o específico adiciona, como se prova, quem paga, e se serve ao curso.

---

## 1. Profissões reguladas e documentos

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Potencial no curso | Risco |
|---|---|---|---|---|---|---|---|
| **Revisão de contratos comerciais contra playbook e redline** | Não conhece o playbook do escritório, não cita cláusula por página/parágrafo, não controla confidencialidade | Playbook versionado, parser de PDF/DOCX, ferramenta de redline, citação estruturada, bastião de confidencialidade, trilha de alterações | Gabarito anotado de cláusulas e redlines aceitas; revisão humana por amostra | Escritório/departamento jurídico; erro vira litígio e tempo de sócio | **Harness específico obrigatório** | **Caso âncora** | Contratos reais são confidenciais; use sintéticos ou públicos |
| **Due diligence de contratos em M&A** | Perde o estado entre centenas de contratos; não cruza vencimento, cessão, mudança de controle e franquia | Fila de documentos, mapa de obrigações, cronograma de vencimentos, apontamento de cláusulas fora do padrão, aprovação por item | Comparação com mapa de obrigações de deal anterior; revisão de advogado sênior | Fundo/banco de investimento; erro muda alocação de preço ou passivo | **Harness específico obrigatório** | Bloco ou contraste com o âncora | Documentos confidenciais; anonimizar/sintetizar |
| **Reconciliação de medicamentos na alta hospitalar** | Não acessa prescrição, prontuário e lista de alta; não checa interação, dose, via, intervalo; não mantém estado da internação | Leitura FHIR/prescrição, base de interações, conferência dose/via/frequência, trilha de auditoria, aprovação do farmacêutico | Concordância com farmacêutico em revisão duplo-cega; discrepâncias resolvidas | Hospital/plano; erro gera readmissão, dano e penalidade | **Harness específico obrigatório** | Bloco de saúde, se houver dados sintéticos | PHI e regulação; use dataset anonimizado/sintético |
| **Auditoria de prontuário para faturamento hospitalar** | Não liga código CID/CPT/DRG à evidência no prontuário; não segue regra de payer; não audita | Motor de regras de codificação, localizador de evidência, relatório de achados para auditor, trilha de suporte | Comparação com auditor humano; taxa de over/undercoding em amostra | Hospital/operadora; erro vira glosa, multa e compliance | **Harness específico obrigatório** | Bloco possível; cuidado com dado | Dado sensível de paciente; use dados sintéticos |
| **Conformidade de submissão regulatória farmacêutica (eCTD/CTD)** | Não valida estrutura de dossiê, referências cruzadas, formato eTMF, regras da agência | Checklist regulatório, parser de módulos, validação de eCTD, controle de versão, geração de query | Validação técnica da agência; aceite de submissão; amostra histórica | Farmacêutica/CRO; erro atrasa aprovação e custa pipeline | **Harness específico obrigatório** | Exemplo de contraste com QA documental | Dossiês confidenciais; use dados educacionais |
| **Farmacovigilância: triagem de eventos adversos e codificação MedDRA** | Não usa dicionário MedDRA, não avalia causalidade, não detecta duplicata, não respeita prazos regulatórios | API/MedDRA, regras E2B, detecção de duplicatas, fila por prazo, escalação por seriedade | Concordância com codificador humano; recall de eventos sérios em base histórica | Farmacêutica/CRO; erro é subnotificação regulatória | **Harness específico obrigatório** | Bloco de regras e prazos, com dados sintéticos | Dados de paciente e prazos regulatórios |
| **Auditoria de contratos de arrendamento IFRS 16/ASC 842** | Não extrai prazo, opção, indexador; não recalcula passivo e taxa; não gera workpaper auditável | Parser de cláusulas de lease, calculadora de valor presente, lançamento contábil, limite de materialidade, workpaper | Recálculo independente por especialista; trilha de auditoria; amostra de contratos | Auditor/CFO; erro gera reapresentação financeira | **Harness específico defensável** | Bloco de auditoria contábil | Contratos reais; use públicos/sintéticos |

---

## 2. Ciência e engenharia

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Potencial no curso | Risco |
|---|---|---|---|---|---|---|---|
| **Anotação de variantes genéticas ACMG/AMP** | Cita critérios errados; não consulta frequência populacional, preditores, segregação, bases clínicas | Busca em gnomAD/ClinVar, integração de preditores, aplicação de critérios ACMG, evidência referenciada, log de decisão | Concordância com laboratório certificado; reclassificação após novas evidências | Laboratório de genética; erro clínico | **Harness específico obrigatório** | Bloco com dados públicos de variantes | Interpretação clínica; use casos classificados |
| **Planejamento de síntese química com checagem de segurança** | Não considera incompatibilidade, custo, catálogo, EHS; propõe rota impraticável ou perigosa | Busca em catálogo, retrossíntese, checagem de incompatibilidade, limites de segurança, rota alternativa | Validação experimental é cara; prova barata é consistência com reações conhecidas e segurança | Farmacêutica/química; erro é acidente ou perda de lote | **Harness específico defensável** | Bloco; ChemCrow é inspiração | Segurança real; use laboratório virtual/sintético |
| **Revisão de simulação FEA/CFD contra norma e malha** | Não lê log de solver, não valida unidade, carregamento, resíduo, convergência | Parser de solver, verificador de malha/resíduo, checklist de norma/código, cálculo analítico de referência | Comparação com solução analítica; relatório de convergência | Projeto/seguro; erro é falha estrutural | **Harness específico defensável** | Contraste com “melhor prompt” | Engenharia real; use benchmarks públicos |
| **Verificação de desenhos CAD/BIM contra código de obras e BOM** | Não percorre objetos do modelo; não compara BOM; não verifica interferências | API CAD/BIM, regras de código, comparação BOM, checagem de interferências, anotação no desenho | Design rule check; auditoria de disciplinas; aprovação municipal | Construtor/arquiteto; erro é retrabalho ou infração | **Harness específico defensável** | Bloco de ferramentas de domínio | Licença CAD; simplifique com IFC |
| **Análise de timing e potência em EDA** | Não lê reports de STA, constraints, slack; não depura violação | Parser de timing/power, comparador de reports, debug de violação, sugestão de constraints | Static timing analysis é barato; regressão de testes; tape-out histórico | Semicondutores; erro é respin caríssimo | **Harness específico obrigatório** | Exemplo de verificador barato em domínio técnico | IP proprietário; use designs educacionais |
| **Checagem de boletins meteorológicos e alertas** | Não distingue observado de modelo; não aplica limiar geográfico; não redige alerta com confiança | Leitura de estações, saída de modelos, limiares territoriais, grau de confiança, redação de alerta | Verificação contra observação posterior; acerto por local/período | Agência/logística; erro é custo operacional | **Harness específico defensável** | Exemplo de avaliação com histórico público | Viés de alerta; use eventos passados |

---

## 3. Finanças

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Potencial no curso | Risco |
|---|---|---|---|---|---|---|---|
| **KYC/AML: revisão de alertas e evidências** | Não cruza sanções, PEP, notícias negativas e vínculos; não gera trilha regulatória | Consulta a listas, grafo de entidades, motor de regras de risco, coleta de evidência, trilha de auditoria | Decisão de analista sênior; auditoria regulatória; taxa de falso positivo | Banco/fintech; erro é multa e reputação | **Harness específico obrigatório** | Contraste rápido, com dados sintéticos | Dados pessoais e regulatório |
| **Revisão de crédito para pequenas empresas** | Não classifica receita/despesa; não cruza extrato com nota fiscal; não calcula capacidade | Parser de extrato, regras contábeis, checagem cruzada, cálculo de capacidade, geração de perguntas ao analista | Comparação com decisão de underwriter; performance futura é lenta | Fintech/banco; erro é inadimplência | **Harness específico defensável** | Bloco com extratos sintéticos | Dados financeiros reais; viés de crédito |
| **Disputas de pagamento/chargeback** | Não segue reason code, prazos, evidências aceitas; não mantém fila documental | Reúne comprovantes, enquadra reason code, redige defesa, contador de prazos, histórico de disputas | Resultado da arbitragem da bandeira; taxa de recuperação | Lojista/adquirente; erro é perda de receita | **Harness específico defensável** | Exemplo de estado e prazos | Dados de transação |
| **Reconciliação de tesouraria entre extrato e razão** | Não normaliza descrição, não faz matching, não trata timing; genérico não executa | Normalizador de descrições, matching, fila de exceções, saldo auditável | Recálculo de saldo; amostra de exceções resolvidas | Tesouraria/controller; erro é demonstração errada | **Workflow ou retrieval resolve no simples; defensável no multi-entidade/multi-moeda** | Contraste | Dados internos |
| **Revisão de nota técnica atuarial** | Não recalcula premissas, reservas, teste de adequação; não segue checklist regulatório | Parser de premissas, engine de cálculo, auditoria de métricas, checklist regulatório | Recálculo independente; assinatura do atuário | Seguradora; erro é reserva inadequada | **Harness específico obrigatório** | Bloco de auditoria quantitativa | Dados proprietários; use casos didáticos |

---

## 4. Operações

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Potencial no curso | Risco |
|---|---|---|---|---|---|---|---|
| **Procurement/licitação: análise de propostas contra edital** | Não pontua requisitos, habilitação, preço, anexos; não justifica classificação | Motor de regras, matriz de conformidade, análise de anexos, justificativa de classificação, trilha | Resultado oficial/licitação; auditoria de órgão de controle | Comprador/governo; erro é anulação | **Harness específico obrigatório** | Bloco com dados públicos de licitação | Dados públicos; mudança de edital |
| **Classificação tarifária e licenças de importação** | Não navega NCM/HS, atributos de produto, licenças, regras de origem; alucina código | Árvore NCM/HS, consulta a decisões públicas, checklist de licenças, validação de documentos, cálculo de tributos | Decisões aduaneiras; aceite do despacho; auditoria | Importador/despachante; erro é multa e mercadoria parada | **Harness específico obrigatório** | Excelente bloco com dados públicos | Alteração regulatória |
| **Reconciliação de inventário e investigação de divergências** | Não cruza movimento, ordem, devolução, quebra; não mantém estado de contagem | WMS/tickets, normalização de códigos, hipóteses de divergência, fila de ajustes, contagem cíclica | Recontagem física; taxa de divergência resolvida | Varejo/indústria; erro é ruptura/perda | **Harness específico defensável** | Bloco de estado e ferramentas | Dados operacionais; use dataset sintético |
| **Diagnóstico de equipamentos em field service** | Não tem vocabulário de falha, manuais, telemetria e histórico; não delimita ações permitidas | Árvore de diagnóstico, histórico de reparo, telemetria, sugestão de peça, limite de ações | Taxa de reparo em primeira visita; tempo de resolução; escalação | Fabricante/operadora; erro é downtime | **Harness específico defensável** | Contraste com suporte FAQ | Segurança de máquina; use telemetria simulada |
| **Operação de redes de energia e análise de contingência** | Não pode executar manobra sem validação; não simula fluxo; genérico não tem permissão | Modelo de rede, SCADA, ordem de manobra, validação de contingência, trava humana | Simulação de fluxo; auditoria pós-operação | Operador; erro é blecaute ou morte | **Harness específico obrigatório, mas runtime-crítico** | **Não usar** | Infraestrutura crítica |

---

## 5. Software e infraestrutura

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Potencial no curso | Risco |
|---|---|---|---|---|---|---|---|
| **Coding/CI fix em codebase com testes** | Genérico já funciona porque compilador/teste/git dão prova barata | Container, execução de teste, diff, git, budget de passos | CI verde; revisão do diff | Engenharia; erro baixo | **Genérico basta** | Baseline/demonstração | Clichê |
| **SOC: triagem de alertas de segurança** | Não lê SIEM/EDR, não correlaciona ATT&CK, não tem playbook de contenção com aprovação | Busca em SIEM, enriquecimento de IP/hash, correlação ATT&CK, playbook de contenção, trilha | Decisão do analista; tempo de triagem; detecções subsequentes | Empresa/MSSP; erro é violação não tratada | **Harness específico obrigatório** | **Top candidate** com logs sintéticos | Dados de segurança; use datasets públicos/sintéticos |
| **Migração de dados e validação de schema** | Não mapeia schema, não conta linha, não valida chave, não executa no destino | Profiler, mapping, regras de integridade, diff de dados, quarentena | Contagens, checksums, amostra, relatório de reconciliação | TI; erro é corrupção/atraso | **Harness específico defensável** | Contraste com ETL clássico | Dados internos |
| **QA de sistemas legados com especificação parcial** | Não interage com UI/API legado; não gera oráculo a partir do comportamento atual | Automação de UI, captura de comportamento, geração de casos de borda, baseline, verificação visual | Resultado de teste; diferenças aprovadas | Software; erro é regressão | **Harness específico defensável** | Bloco de ferramentas de teste | Sistemas confidenciais |
| **Modernização de legado: extração de regras e teste de equivalência** | Código legado não tem teste; genérico não entende dialeto nem executa comparativo | Parser COBOL, grafo de chamadas, teste diferencial contra reescrita, mapa de regras | Differential testing; casos de negócio; revisão da equipe de domínio | Banco/seguradora; erro é interrupção de core | **Harness específico defensável** | **Top candidate** | IP; use repositórios educacionais |

---

## 6. Criação e conhecimento

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Potencial no curso | Risco |
|---|---|---|---|---|---|---|---|
| **Checagem de fatos jornalísticos contra fontes primárias** | Não rastreia data, atribuição, arquivo; não separa fato de opinião com evidência | Busca em bases públicas, arquivo, extração de entidade/data, marcador de verificação, fila de editor | Correção posterior; checagem dupla; revisão editorial | Redação; erro é reputação/legal | **Harness específico defensável** | Bloco com fontes públicas | Polarização; use casos arquivados |
| **Edição técnica: referências, numeração e consistência** | Não mantém estado longo; erra referência cruzada, citação, estilo | Parser de citação, checagem de DOI/bibliografia, linter de estilo, cross-refs, trilha | Compilação/linter sem erro; revisor de texto | Editora; erro é errata/reputação | **Workflow ou retrieval resolve** | Contraste | Baixo |
| **Tradução técnica com glossário e memória** | Não garante terminologia, unidade, formato; genérico varia termo | Injeção de glossário, memória de tradução, verificador de terminologia, formato, revisão amostral | QA automático; revisor; concordância em amostra | Agência; erro é atraso/reprovação | **Workflow ou retrieval resolve; defensável em contratos regulatórios** | Contraste | Baixo |
| **Educação: avaliação formativa e pré-requisitos** | Não mantém modelo do aluno, rubrica, gerador de exercício com gabarito | Estado do aluno, gerador de item com gabarito, rubrica por critério, feedback, painel do professor | Psicometria dos itens; pré/pós-teste controlado | Edtech; erro é não aprender | **Harness específico defensável** | Bloco interessante | Medição exige desenho experimental |
| **Validação de entregas audiovisuais** | Não inspeciona arquivo, bitrate, color space, duração, naming | Parser de mídia, regras de deliverable, relatório de conformidade | Scripts de QC; aceite/reprovação | Estúdio; erro é rejeição | **Workflow ou retrieval resolve** | Contraste | Baixo |

---

## 7. Setor público e defesa

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Potencial no curso | Risco |
|---|---|---|---|---|---|---|---|
| **Benefícios sociais: elegibilidade e revisão** | Não cruza cadastro, renda, composição, prazos; expõe dado protegido | Consulta consentida, motor de regras, trilha, separação de dados, revisão humana | Auditoria de órgão de controle; taxa de erro de concessão | Governo; erro é pagamento indevido ou dano social | **Harness específico obrigatório** | **Não usar** como exercício; bom para discussão de risco | Dados pessoais e viés |
| **Emergência/dispatch: triagem de chamadas e protocolos** | Não prioriza, não segue protocolo, não integra CAD, não mantém estado da ocorrência | Protocolo médico/bombeiro, integração de recursos, recomendação com aprovação, gravação, estado | Auditoria médica; tempo-resposta; desfecho | Serviço público; erro é vida | **Harness específico obrigatório** | **Não usar** | Segurança e responsabilidade legal |
| **Inteligência/defesa: análise de relatórios com compartimentos** | Não respeita compartimento, fonte, confiança, releitura; genérico vaza por design | Data plane, rotulagem de fonte, restrição de releitura, trilha imutável, citação de evidência | Revisão de analista; exercícios controlados | Agência; erro é consequência grave | **Harness específico obrigatório** | **Não usar** | Classificado |

---

## 8. Plataforma e cliente

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Potencial no curso | Risco |
|---|---|---|---|---|---|---|---|
| **Suporte técnico a produtos complexos** | FAQ resolve só o simples; não acessa telemetria, garantia, estado do cliente, ações autorizadas | Busca em manual, telemetria, runbooks autorizados, validação de diagnóstico, fila de escalação | Ticket resolvido sem reabertura; CSAT | Software/hardware; erro é churn | **Harness específico defensável; retrieval resolve no FAQ** | Contraste com chatbot | Dados de cliente |
| **Configuração de propostas técnicas e pricing** | Não respeita compatibilidade, limite de desconto, lista de preços, aprovações | Configurador, motor de regras comerciais, trilha de aprovação, validação de margem | Aceite dentro de política; conversão | Vendas; erro é contrato ruim | **Workflow ou retrieval resolve no padrão; defensável em configuração complexa** | Contraste | Dados comerciais |
| **Recrutamento: triagem com rubricas e compliance** | Não justifica critério, pode violar anti-discriminação, não mantém evidência por competência | Rubrica por competência, redação de evidência, filtro de dado protegido, trilha, revisão humana | Auditoria de viés; concordância com avaliador; validade preditiva é cara | RH; erro é ação legal ou má contratação | **Harness específico obrigatório se automatizar seleção** | **Não usar** com pessoas reais | Discriminação, LGPD, viés |

---

# Cinco melhores casos para um curso de 10 h

1. **Revisão de contratos contra playbook**  
   É o caso âncora ideal. Dá para compor um playbook sintético e contratos públicos/redigidos; o verificador é um gabarito anotado cláusula a cláusula. O júri entende “marcou cláusula errada, citou página, não vazou”. A prova contra um agente genérico é visível e justa.

2. **Triagem de alertas SOC com logs sintéticos**  
   O aluno constrói um harness que enriquece IP/hash, correlaciona com ATT&CK, sugere contenção sem executar e registra evidência. Há datasets públicos sintéticos e playbooks de triagem. O risco é controlado porque nada é bloqueado em produção. O verificador é um conjunto rotulado de alertas.

3. **Classificação aduaneira/NCM com decisões públicas**  
   Menos clichê que jurídico. O aluno usa árvore NCM/HS, atributos de produto e decisões públicas como precedente. A prova é barata: classificação oficial conhecida. Ensina ferramenta de domínio, precedente, mudança regulatória e trilha.

4. **Modernização de legado com teste diferencial**  
   O aluno pega um programa legado pequeno, extrai regras de negócio e gera testes de equivalência contra uma reescrita. O verificador é exato: mesmas entradas devem produzir mesmas saídas. É o caso que melhor aproveita a intuição de compilador/teste sem ser só coding.

5. **Checagem de boletim meteorológico**  
   O aluno constrói um verificador que compara alerta gerado com observação posterior. Dados públicos são abundantes. O caso não é clichê, tem verificação objetiva e permite discutir calibragem de confiança, limiar geográfico e consequência operacional sem risco físico.

---

# Cinco piores casos para o curso

1. **Emergência/dispatch de ambulâncias ou bombeiros**  
   O dado real é sensível, o custo de erro é vida, o ciclo de validação é caro, e o verificador exige auditoria médica. Um exercício pareceria frívolo.

2. **Operação de rede elétrica ou infraestrutura crítica**  
   Não é só harness; é runtime, SCADA, manobra real e protocolo de segurança. O aluno poderia construir a casca, mas sem o runtime o caso ensinaria errado.

3. **Recrutamento de pessoas reais**  
   LGPD, viés, risco legal e validade preditiva demorada. Mesmo com dados sintéticos, o caso cola em um domínio sensível e pode banalizar decisões protegidas.

4. **Inteligência/defesa com fontes classificadas**  
   Impossível de tornar público e de avaliar sem acesso. Qualquer versão “limpa” vira um jogo de filme, não um harness real.

5. **Diagnóstico ou tratamento médico direto**  
   A regulação, a responsabilidade profissional e a ausência de gabarito barato tornam o caso inadequado. É melhor usar subproblemas bem delimitados, como codificação de eventos adversos, mesmo assim com dados sintéticos.

---

# Três harnesses específicos que já existem

1. **Voyager, no domínio de jogos**  
   É um harness específico para Minecraft construído sobre um agente base. Ele adiciona a API de ação do jogo, uma biblioteca de habilidades persistente, estado de mundo e verificação por feedback do ambiente. O genérico não tem como “provar” que a skill funcionou; o Voyager prova executando a ação e observando o estado.

2. **ChemCrow, no domínio da química**  
   Adiciona ferramentas moleculares, busca de reações, planejamento de síntese e checagem de segurança. A camada específica não é só consulta: ela restringe rotas perigosas, consulta catálogos e produz uma trilha de decisão. A prova barata é consistência com reações conhecidas; a prova cara é validação experimental.

3. **SWE-agent/SWE-bench, no domínio de engenharia de software**  
   É o exemplo mais próximo da tese do curso. O harness adiciona container, sistema de arquivos, execução de comandos, testes e verificação de issue resolvida. O agente genérico não é avaliado por texto; é avaliado pelo diff e pelo CI. É a base que os outros domínios tentam imitar.

---

# Onde a conversa pode estar errada

1. **O termo “harness específico” está largo demais se virar sinônimo de aplicativo vertical com RAG.**  
   A pergunta de corte é: *o que o agente pode fazer de diferente, e como eu sei que fez certo?* Se a única diferença for índice proprietário, prompt longo ou header de produto, é vertical. Se for só consulta e resposta, é retrieval. Harness específico muda o loop: contexto injetado do domínio, ferramentas que alteram estado, permissões, verificador e avaliação.

2. **Workflow resolve mais áreas do que a lista sugere.**  
   Validação de entregas, edição técnica, tradução padrão, reconciliação simples, configuração básica de vendas e boa parte do suporte FAQ são caminhos previsíveis. Nesses casos, o harness agêntico adiciona custo e variância. O curso deve ensinar a reconhecer quando **não** construir agente.

3. **Algumas áreas precisam de runtime/infraestrutura, não de harness.**  
   Energia, robótica, emergência e parte de field service têm controle determinístico, barreira de segurança e integração de tempo real que não se resolvem com uma camada de agente. Confundir harness com runtime ensina a coisa errada: a decisão de segurança não pode depender de um LLM pedindo ferramenta.

4. **O verdadeiro gargalo é o verificador, não as ferramentas.**  
   A tese do curso está certa, mas o ensino pode ficar enviesado para “adicionar APIs de domínio”. O que separa um caso bom de um demônio é o custo da prova. Se o verificador exige humano caro em todo passo, o harness não vira produto nem exercício. O curso deveria começar pelo verificador: *o que eu tenho de barato, rotulável ou recalculável?*

5. **“Prova com números” pode ser mal interpretado.**  
   Em direito e saúde, a prova muitas vezes é **concordância com autoridade**, não métrica. Isso é legítimo. O curso deve distinguir: prova objetiva, prova por revisão humana, prova por auditoria e prova defasada. O âncora funciona porque tem gabarito; outros casos podem funcionar com amostra rotulada ou recálculo independente.

6. **O coding genérico não é um caso específico; é a evidência da tese.**  
   Software tem prova barata nativa: compilador, teste, git. O curso não precisa “construir um harness de código”; precisa mostrar que o harness de código é o padrão-ouro a imitar. O exercício principal é criar um ambiente análogo em domínio sem prova nativa.

===== r1_anthropic-claude-opus-5-5.md =====

# Áreas onde um harness específico se justifica: mapa para o curso

## Critério usado

Uma área só ganha "harness específico obrigatório" quando as três condições abaixo valem ao mesmo tempo:

- **(a) Ação ou decisão com consequência.** Não basta uma consulta.
- **(b) Verificador do domínio que dá para codificar, ao menos em parte.** Sem verificador, o harness vira só uma interface.
- **(c) Governança que o harness genérico não sabe impor.** Por exemplo: permissão, confidencialidade, prazo, trilha de auditoria.

Se falta (b), o veredito cai para "defensável", com humano assinando. Se falta (a), retrieval resolve. Se o caminho é previsível, um workflow resolve. Se o núcleo é um solver ou um motor de regras, o harness é só um invólucro fino.

Legenda de veredito: **OBR** = obrigatório; **DEF** = defensável; **WF/RAG** = workflow ou retrieval resolve; **GEN** = genérico basta.

---

## Família 1: Profissões reguladas e documentos

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Curso | Risco |
|---|---|---|---|---|---|---|---|
| **Revisão de contrato contra playbook** | Playbook proprietário; citação de página/parágrafo não é garantida; risco de vazamento entre matérias | Parser com âncoras (página, §); playbook como regras com fallback; verificador de citação (o trecho citado existe literalmente); isolamento por matéria; log por cláusula | Barato: citação bate com o texto. Médio: consistência entre cláusulas. Caro: advogado assina a amostra | Escritório/jurídico interno; ganho de horas e risco de cláusula aceita sem ver | OBR | Caso âncora | Gabarito de "fora do padrão" é julgamento; usar contratos públicos (SEC EDGAR, CUAD) |
| **Conciliação bancária e fechamento contábil** | Estado longo (mês inteiro); exige aritmética exata; regras de match proprietárias | Ferramentas de ledger; matcher determinístico com o LLM só nos casos ambíguos; invariantes (débito = crédito, saldo final bate); lançamentos de ajuste exigem aprovação | Muito barato: as invariantes fecham ou não fecham | Controladoria, BPO contábil; erro vira ajuste de auditoria | OBR | Top 5 | Baixo com dados sintéticos; tentação de usar LLM onde a regra resolve |
| **Classificação fiscal (NCM/HS) e apuração** | A tabela NCM tem regras gerais de interpretação, notas de seção e precedentes que o modelo não aplica em ordem | Árvore NCM como ferramenta; aplicação ordenada das RGIs; busca em soluções de consulta publicadas; justificativa estruturada | Gabarito público: soluções de consulta da Receita e rulings aduaneiros públicos (ex.: CBP CROSS nos EUA) | Importadores, despachantes; multa e reclassificação | OBR | Top 5 | Casos ambíguos sem resposta única; usar só casos com decisão publicada |
| **Regulação de sinistro contra apólice** | Cobertura depende de condições gerais, endossos e exclusões; ação com dinheiro | Extração apólice→regras; checklist de exclusões; teto de pagamento sem aprovação; trilha para a regulação | Humano (regulador) assina; consistência com casos anteriores | Seguradoras; vazamento de indenização, litígio | DEF | Exemplo de contraste (é "contrato + dinheiro") | Dado pessoal; gabarito interno |
| **Codificação clínica / auditoria de prontuário** | Terminologias licenciadas; regras de edição de cobrança | Codificador com tabela; regras de edição como verificador; evidência por código (trecho do prontuário) | Regras de edição públicas (ex.: NCCI nos EUA) pegam combinações inválidas; auditor assina | Hospitais e operadoras; glosa e fraude | DEF | Bloco (com notas sintéticas) | Bases como MIMIC exigem credenciamento; CID e TUSS mudam |
| **Reconciliação de medicamentos na alta** | Exige lista ativa, interações e função renal; erro causa dano direto | Bases de interação; regras de dose; o farmacêutico sempre assina | Interações checáveis em base pública; correção clínica só com humano | Hospital; evento adverso, readmissão | OBR no mundo real | Não usar | Dano ao paciente; dado sensível; gabarito clínico caro |
| **Farmacovigilância: triagem de relatos (ICSR)** | Critérios de caso válido, prazos regulatórios, codificação MedDRA | Checagem dos quatro elementos mínimos; relógio de prazo; codificador; deduplicação | Elementos mínimos e prazo são verificáveis; causalidade exige médico | Indústria farmacêutica; sanção regulatória | OBR | Bloco opcional | MedDRA é licenciado; FAERS é público mas ruidoso |
| **Pré-triagem de elegibilidade para ensaio clínico** | Critérios em texto livre, com lógica temporal ("nos últimos 6 meses") | Critérios → lógica computável; avaliação por critério, com evidência; "indeterminado" explícito | Pacientes sintéticos (gerador tipo Synthea) com gabarito construído | Patrocinadores e centros; recrutamento lento | DEF | Bloco | Dado real proibido; risco de parecer recomendação médica |
| **Mapeamento de controles de compliance (evidência de auditoria)** | Precisa coletar evidência em sistemas, não só ler normas | Conectores de evidência; matriz controle→evidência; registro de data e fonte | O auditor aceita ou rejeita a evidência | Empresas sob auditoria; custo de consultoria | DEF (a coleta); RAG (a leitura da norma) | Contraste | Avaliação subjetiva |

## Família 2: Ciência e engenharia

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Curso | Risco |
|---|---|---|---|---|---|---|---|
| **Derivação em física com CAS** | O modelo erra álgebra e sinal com confiança | CAS (SymPy) como ferramenta obrigatória; checagem dimensional; limites conhecidos; checagem numérica em pontos aleatórios | Muito barato: simplificar(a − b) = 0, unidades fecham, limite clássico bate | Pesquisa, ensino; tempo de pesquisador | DEF | Top 5 | Júri pode achar acadêmico; escolher problemas com resultado conhecido |
| **Pipeline de bioinformática (chamada de variantes)** | Execução longa, ambientes, versões de referência | Orquestrador (Nextflow/Snakemake); versionamento de referência; checagem de QC | Benchmarks com verdade conhecida (ex.: amostras de referência do GIAB) | Laboratórios, diagnóstico | DEF, mas o problema é **runtime** | Contraste "precisa infraestrutura" | Computação pesada |
| **Retrossíntese / planejamento de síntese** | SMILES inválidos, reações impossíveis | RDKit para validade e balanceamento; bases de reação; checagem de disponibilidade de reagentes | Barato: validade sintática e estequiométrica. Caro: bancada | P&D químico | DEF | Bloco curto | Verdade final só em laboratório; dual use |
| **Verificação de RTL (EDA)** | Ferramentas e semântica de hardware não estão no harness genérico | Simulador (Verilator), lint, asserções formais; testbench gerado e executado | Barato: simulação passa, asserção formal prova | Times de chip; respin custa caro | OBR | Bloco (é "código com outro compilador") | Júri leigo não entende; pouca novidade frente a coding |
| **Ordem de mudança de engenharia (CAD/PLM)** | Ferramentas proprietárias; impacto em BOM | Análise de onde a peça é usada; aprovação por papel | Revisão humana | Manufatura | DEF | Não usar | Software fechado, dado inacessível |
| **Simulação de materiais (DFT)** | Custo computacional; convergência | Gestão de jobs, checagem de convergência | Convergência numérica | P&D | DEF, mas é runtime/HPC | Não usar | Infraestrutura cara |
| **Análise exploratória de dados climáticos** | Pouco: notebook + bibliotecas | Quase nada além de dados | Revisão do cientista | Pesquisa | GEN | Contraste | — |
| **Robótica (planejamento de tarefa)** | Mundo físico, latência, segurança | Simulador, envelope de segurança, parada de emergência | Simulação; teste físico | Indústria | O problema é **runtime e segurança**, não harness | Não usar | Hardware |

## Família 3: Finanças

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Curso | Risco |
|---|---|---|---|---|---|---|---|
| **Disputa de pagamento (chargeback)** | Regras por código de motivo, prazos, pacote de evidência | Mapa código→evidência exigida; relógio de prazo; montagem do dossiê; envio só com aprovação | Checklist de evidência completa; resultado ganho/perdido como rótulo (atrasado) | Lojistas e adquirentes; perda direta | DEF | Bloco | Regras das bandeiras só parcialmente públicas |
| **Triagem de alertas KYC/AML** | Dados internos, listas de sanção, narrativa auditável | Busca em listas públicas de sanções; grafo de transações; narrativa com evidência; humano fecha o caso | Analista assina; dados sintéticos (simuladores tipo AMLSim) | Bancos; multa regulatória | OBR | Bloco com dados sintéticos | Sem gabarito real; viés; dado sensível |
| **Memorando de crédito a partir de demonstrações públicas** | Índices calculados errado; números inventados | Extrator de demonstrações; recálculo determinístico dos índices; cada número com fonte | Barato: o recálculo bate com o documento arquivado (CVM/EDGAR) | Bancos, gestoras | DEF | Bloco | Rating "certo" é opinião |
| **Execução de pagamentos (tesouraria)** | Ação irreversível | Alçadas, dupla aprovação, lista de beneficiários permitidos | Conferência com o ERP | Empresas | OBR na governança; o raciocínio é trivial | Contraste "harness = permissão" | Fraude |
| **Reserva atuarial** | Pouco: modelos já são planilha/código | Pouco | Atuário | Seguradoras | WF | Não usar | — |

## Família 4: Operações

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Curso | Risco |
|---|---|---|---|---|---|---|---|
| **Análise de edital e propostas (licitação)** | Exigências de habilitação espalhadas; prazos; impugnação | Extração de requisitos; matriz proposta×requisito com citação; calendário | Requisito citado existe; checagem cruzada da documentação | Fornecedores e órgãos | DEF | Candidato a Top 5 (dados públicos em portais de compras) | Volume de PDF ruim |
| **Documentação de importação** | Coerência entre fatura, packing list e conhecimento de embarque | Checagem cruzada de pesos, valores e NCM; regras de origem | Barato: consistência entre documentos | Despachantes | OBR | Junta com classificação fiscal | Documentos reais têm dado comercial |
| **Escalas e programação de produção** | O LLM não otimiza sob restrição | Solver (OR-Tools); o LLM só traduz a demanda em restrições | Barato: verificador de restrições | Indústria, hospitais | O núcleo é **solver**; o harness é fino | Contraste | Vender como "agente" é erro |
| **Troubleshooting de campo** | Manual técnico | Retrieval sobre manuais | O técnico resolve ou não | Field service | RAG | Contraste | — |
| **Mudança de configuração de rede** | Erro derruba a rede | Verificador de configuração (Batfish), simulação pré-deploy, janela de mudança | Barato: a análise formal de alcançabilidade passa | Telecom, TI | OBR | Bloco opcional | Parece SRE |
| **Despacho de energia / operação de rede elétrica** | Tempo real, segurança física | — | — | Operadores | Não é caso de LLM no laço | Não usar | Crítico |

## Família 5: Software e infraestrutura

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Curso | Risco |
|---|---|---|---|---|---|---|---|
| **Coding geral** | Não falha: é o harness base | — | Teste, compilador | — | GEN | Contraste fundador | — |
| **Resposta a incidente (SRE)** | Permissões em produção; runbooks; estado do incidente | Ferramentas só de leitura por padrão; ação exige aprovação; linha do tempo; runbook como política | Métrica volta ao SLO em ambiente com caos injetado | Empresas de software; downtime | OBR | Bloco | Precisa ambiente simulado; vira demo de infraestrutura |
| **Migração de SQL / dados** | Diferença de dialeto e semântica | Executor nos dois bancos; diff de resultados; amostragem | Barato: mesma consulta, mesmo resultado | TI corporativa | DEF | Bloco | Muito próximo de coding |
| **Modernização de legado (COBOL)** | Contexto enorme; regra de negócio implícita | Testes de equivalência por caracterização; mapa de dependências | Saída igual para entradas gravadas | Bancos, governo | DEF | Contraste | Ambiente difícil de montar |
| **Triagem de vulnerabilidade / pentest** | Escopo e autorização | Escopo assinado como política; sandbox; prova de conceito | Barato: o exploit reproduz no alvo de CTF | Segurança | OBR | Bloco com CTF | Dual use |

## Família 6: Criação e conhecimento

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Quem paga | Veredito | Curso | Risco |
|---|---|---|---|---|---|---|---|
| **Screening de revisão sistemática** | Critérios PICO aplicados de forma inconsistente; recall importa mais que precisão | Critérios como checklist; decisão por critério com trecho; parada só com recall estimado; log PRISMA | Gabarito público: revisões publicadas listam os incluídos; datasets de TAR (ex.: CLEF eHealth) | Pesquisa, ATS, indústria; meses de trabalho | DEF, quase OBR | Top 5 | Baixo: dados públicos |
| **Checagem de fatos** | Fonte inventada; o modelo "concorda" sem evidência | Busca com data de corte; verificador de que a citação existe e sustenta; escala de veredito | Médio: checagens publicadas por agências servem de gabarito | Redações | DEF | Bloco | Fatos recentes contaminam; política |
| **Tradução técnica com glossário** | Terminologia inconsistente | Memória de tradução; checagem de termos e de números | Barato: termos e números preservados | Indústria, jurídico | WF + QA | Contraste | — |
| **Correção com rubrica** | Viés, consistência | Rubrica, calibração | Concordância entre corretores | Educação | WF | Não usar | Avaliação de pessoas |

## Família 7: Setor público

| Área | Veredito e mecanismo |
|---|---|
| **Elegibilidade de benefícios** | WF. O núcleo é motor de regras (política como código, tipo OpenFisca). O LLM só faz o intake. Bom contraste. Risco: decisão sobre pessoas. |
| **Triagem processual / busca de precedentes** | RAG, defensável só na triagem com humano. Risco: decisão judicial, viés. |
| **Inteligência e defesa** | Não usar: dado classificado, avaliação impossível fora. |

## Família 8: Plataforma e cliente

| Área | Por que o genérico falha | O que o específico adiciona | Como se prova | Veredito | Curso | Risco |
|---|---|---|---|---|---|---|
| **Suporte com ações (reembolso, troca)** | Política e permissão; o usuário tenta manipular | Política codificada; ferramentas com limites; confirmação | Barato: estado final do banco comparado ao esperado (padrão τ-bench) | DEF | Bloco | Clichê se for "chatbot" |
| **E-discovery / revisão de privilégio** | Volume, confidencialidade, recall defensável em juízo | Codificação por tag; amostragem estatística; log de privilégio | Recall/precisão em amostra; corpus público (Enron, TREC Legal) | OBR | Bloco (irmão do âncora) | Corpus antigo |
| **Triagem de currículos** | — | — | — | Não deveria ser automatizado | Não usar | Viés, regulação de alto risco |

---

## Cinco melhores casos para o curso de 10 h

1. **Revisão de contrato (âncora).** Manter. A recomendação é tornar explícita a decomposição do verificador em três níveis:
   - barato: a citação existe literalmente;
   - médio: consistência entre cláusulas e regra do playbook disparada;
   - caro: amostra assinada por advogado.

   Usar CUAD/EDGAR com playbook sintético.
2. **Conciliação contábil com dados sintéticos.** É o melhor contraste com a tese. A prova é tão barata quanto um teste, e o aluno vê o harness decidindo o que vai para regra e o que vai para o LLM. O júri entende "saldo bate ou não bate".
3. **Classificação fiscal/aduaneira com precedentes publicados.** Não é clichê. O gabarito é público e oficial. Exige ferramenta própria (a árvore NCM e a ordem das RGIs) e justificativa auditável. Mostra bem "ferramenta que não existe no genérico".
4. **Screening de revisão sistemática.** O gabarito é público e o recall é mensurável. Ensina orçamento (quando parar de ler) e log (PRISMA). Prova com números contra o genérico de forma limpa.
5. **Derivação física com CAS.** É o caso mais puro da tese: um domínio fora de software onde o harness *importa* um verificador barato. É curto, serve como bloco de 1 h.

Alternativa para o slot 5, se o júri for de negócio: **suporte com ações no padrão τ-bench**. Ensina permissão e estado com verificação por estado final.

## Cinco piores casos

1. **Reconciliação de medicamentos.** Atraente, mas o gabarito é clínico e caro, o dano é real e o dado real é proibido. Com dados sintéticos, vira teatro.
2. **Triagem de currículos.** A avaliação mede viés, não acerto. É regulada como alto risco em várias jurisdições.
3. **AML com dados reais.** Não há gabarito, porque o banco nunca sabe o que deixou passar, e o dado é sensível. Só serve com dados sintéticos, e aí perde credibilidade.
4. **Robótica, energia e DFT.** O problema é de runtime, hardware ou HPC. O aluno gasta 10 h montando infraestrutura.
5. **Inteligência e defesa.** A avaliação é impossível fora, e o tema contamina o curso.

## Três harnesses específicos que já existem

Os detalhes vêm dos artigos publicados. Convém conferir as versões atuais antes de citar.

- **SWE-agent (Princeton, 2024).** Adiciona uma "agent-computer interface" sobre o modelo: visualizador de arquivo com janela, busca própria e lint obrigatório na edição, que rejeita a edição se a sintaxe quebrar. É a prova de que até no coding a camada de ferramentas e verificação muda o resultado com o mesmo modelo. É também o argumento do curso.
- **ChemCrow (2023).** O LLM recebe um conjunto de ferramentas de química (RDKit, conversões de nome↔SMILES, checagens de segurança e de substância controlada, busca de literatura). Adiciona ferramenta de domínio e política de segurança, não prompt.
- **PaperQA2 (FutureHouse).** Agente de literatura com busca, leitura de texto completo, rastreamento de citação e avaliação contra perguntas com gabarito. Adiciona contexto, verificação de que a citação sustenta a afirmação e um conjunto de avaliação próprio.

Bônus de contraste: os provadores em **Lean** (AlphaProof e afins) mostram o extremo, em que o verificador do domínio é perfeito e o harness vira um laço de busca.

## Onde a conversa pode estar errada

1. **"Harness específico" está largo demais.** A lista de oito componentes junta duas coisas diferentes:
   - o **harness de execução**: contexto, ferramentas, permissões, estado, orçamento, log;
   - o **harness de avaliação**: conjunto com gabarito.

   São artefatos distintos, com donos distintos. Um harness genérico com um bom eval set específico não é um harness específico. Separar isso no curso evita confusão no júri.
2. **Com MCP, skills e plugins, a fronteira se move.** Muito do que se chama "específico" é um harness genérico mais ferramentas de domínio plugadas. O que *não* se pluga facilmente é o que deve ser ensinado como específico:
   - o verificador como **portão**: o resultado não sai sem passar;
   - a política de permissão e confidencialidade imposta fora do modelo;
   - o estado do domínio (matéria, mês contábil, prazo);
   - o eval set.

   Se o curso não fizer essa distinção, um crítico dirá "isso é Claude Code com três ferramentas", e terá razão.
3. **Vários casos são solver ou motor de regras, não harness.** Escalas, elegibilidade de benefícios, atuária e boa parte da conciliação estão nessa situação. O harness certo ali é fino: traduz, chama o motor determinístico e explica. O curso deve mostrar isso como virtude, não esconder.
4. **Outros casos são runtime/infraestrutura**: bioinformática, SRE, DFT, robótica. O valor está em sandbox, orquestração e ambiente reproduzível, não em contexto e verificador.
5. **A tese "coding funciona por prova barata" é parcial.** Também conta o volume enorme de código no treino e o RL com testes. Isso importa porque, em domínios com verificador barato mas pouco treino (EDA, CAS), o harness compensa menos do que a tese sugere. Convém dizer isso no curso, para não superprometer.
6. **O âncora tem o verificador mais fraco dos cinco.** Em contratos, só a citação e a regra disparada são verificáveis barato. "Esta cláusula está fora do padrão" continua sendo julgamento. O curso deve tornar isso explícito, porque é a lição central: decompor o verificador em níveis e medir cada um.
7. **O baseline "genérico do mesmo modelo" precisa ser justo.** O genérico deve receber os mesmos documentos, o mesmo playbook e acesso a arquivos. Caso contrário, a vitória mede acesso a dados, não harness. Recomendo medir com ablação: tirar um componente por vez (verificador de citação, playbook estruturado, isolamento) e mostrar quanto cada um contribui. Esse é o número que convence o júri.

===== r1_zai-glm-5-3-flashx.md =====

A lista abaixo é o conteúdo que eu entregaria ao pedido, organizado para que o agregador possa usá-la quase como está. Uso uma legenda compacta para não inflar o texto: **V** = veredito (O obrigatório, D defensável, W workflow/retrieval resolve, G genérico basta); **C** = uso no curso (A âncora, B bloco, C contraste, N não usar). Cada linha foi comprimida para caber em ~45 palavras; onde eu quebrei a compressão, é porque o mecanismo justifica.

## Legenda e regra de decisão de bolso

Quatro perguntas decidem quase tudo: (1) existe verificador barato (reexecução, invariante aritmética, span literal, teste de sandbox)? (2) o caminho é previsível o bastante para solver/regra? (3) o erro é caro e a responsabilidade é de alguém nomeado? (4) o aluno tem acesso a dado ou ferramenta sem risco? Se (2) sim → W. Se (1) sim e (4) sim → candidato a bloco. Se (1) não e (3) sim → D ou O, com oráculo humano desenhado. Se (4) não → N.

## Família 1 — Profissões reguladas e documentos

| Área | Falha do genérico | O específico adiciona | Verificador / prova | Quem paga · risco | V/C |
|---|---|---|---|---|---|
| Revisão de contrato contra playbook | Playbook da casa e posição negociada fora do prompt; citação inventada | Corpus de playbook versionado, busca por cláusula, redline, citação por página/parágrafo, teste de vazamento | Span literal conferido no PDF; checklist de desvio; texto-canário que não pode aparecer na saída | Jurídico in-house · contrato confidencial → só sintético | O/A |
| Reconciliação de medicamentos na alta | Precisa de medicação ativa, alergia, dose renal, interação — nada disso está no modelo | Ferramentas FHIR/prescrição, checador de interação e dose, estado da internação, plano de alta, aprovação do farmacêutico | Regras de dose/interação reexecutáveis; farmacêutico assina; casos sintéticos rotulados | Hospital · PHI, regulação, gabarito clínico caro | O/B |
| Auditoria de codificação e documentação clínica (CDI) | Regra de codificação e convenção do hospital não estão no modelo | Motor de regras CID/TUSS, prontuário sintético, trilha, fila de divergência para revisor | Regra determinística reexecutável; concordância entre revisores (kappa) | Faturamento hospitalar · PHI, regra local proprietária | D/C |
| Defesa fiscal administrativa | Precisa de jurisprudência administrativa local e de cálculo de tributo, juros e multa | Retrieval de decisões, calculadora de tributo/multa, relógio de prazos, estado do processo | Recálculo bate com planilha; toda citação tem de resolver para um id existente; advogado assina | Contribuinte/escritório · responsabilidade, norma volátil | D/C |
| Fechamento contábil e conciliação | Precisa amarrar razão ↔ banco ↔ auxiliar ao longo de um ciclo | Ferramentas de ledger, partidas dobradas, trilha de ajustes, estado do ciclo | **O razão fecha** — invariante barata, análoga ao compilador; amostra reexecutada | Auditor/CFO · dados financeiros → sintéticos | D/B |
| Dossiê regulatório (submissão sanitária) | Esquema, validador e estado de meses de pendências entre sessões | Validadores de esquema/Schematron, estado persistente de pendências, versionamento de documento | Validador oficial passa; checklist de módulos; auditor humano | Indústria regulada · ciclo de venda longo, documento confidencial | O/C |
| Farmacovigilância: triagem de evento adverso | Coding MedDRA, critérios de seriedade e prazo regulatório não são raciocínio livre | Ferramenta de coding, checklist de seriedade, relógio de prazo, trilha | Dupla triagem humana com concordância; regra de prazo verificável | Farmacêutica · dado de paciente, prazo legal | D/C |
| Sinistro de seguro: cobertura contra apólice | Apólice longa, exclusões, limites, franquia, carência | Leitura estruturada da apólice, calculadora de indenização, estado do sinistro, dossiê de evidência | Recálculo da indenização + checklist de exclusão; regulador assina | Seguradora · dado sensível, regra local | D/B |

## Família 2 — Ciência e engenharia

| Área | Falha do genérico | O específico adiciona | Verificador / prova | Quem paga · risco | V/C |
|---|---|---|---|---|---|
| Cálculo físico/químico com CAS e unidades | Número plausível não é número correto; unidade e constante erram silenciosamente | CAS/solver, análise dimensional, tabela de constantes versionada, registro da derivação | Reexecução no CAS e checagem dimensional — quase um compilador | P&D · stack pesada para o aluno | D/B |
| Bioinformática: variante e QC | Referência, versão de anotação e pipeline mudam o resultado | Ferramentas de pipeline, referência fixada por hash, estado de amostra | Benchmark público com verdade conhecida + reexecução determinística | Genômica · dado genético, ferramentas pesadas | D/B |
| Rota sintética e segurança química | Regras de reação, compatibilidade e literatura fora do alcance | Balanço de átomos, alertas de grupo perigoso, retrieval de literatura, bloqueio de rota proibida | Balanço de massa e regras; químico assina | P&D · **dual-use**, segurança de bancada | D/N |
| Alteração de peça em CAD/PLM com tolerância | Modelo paramétrico, BOM e stackup de tolerância vivem no PLM | Ferramentas CAD/PLM, checagem de stackup, estado do ECO, aprovação | Simulação/medição e stackup calculado; engenheiro assina | Manufatura · licença proprietária, hardware | D/N |
| EDA: lint de RTL e verificação funcional | Simulador, testbench e constraints não existem no genérico | Simulação, lint/formal, estado de regressão, relatório | Simulação passa ou falha — verificador barato | Semicondutores · licença caríssima, NDA | D/C |
| Reprogramação de robô / célula | Envelope de segurança e ciclo são físicos | Simulador, limites de segurança, estado da célula, aprovação | Gêmeo digital + engenheiro; HIL é caro | Indústria · risco físico | D/N |

## Família 3 — Finanças

| Área | Falha do genérico | O específico adiciona | Verificador / prova | Quem paga · risco | V/C |
|---|---|---|---|---|---|
| Chargeback / disputa de pagamento | Reason code, evidência obrigatória e prazo são regra de bandeira | Checklist por reason code, montagem do dossiê, relógio de prazo, estado do caso | Razão de rejeição simulado; taxa de reversão como métrica; analista revisa | Adquirente/merchant · dado de transação, regra proprietária | D/B |
| KYC/AML: triagem de alerta | Política interna, grafo de entidades e decisão auditável | Grafo, listas restritivas, regra de escalonamento, trilha imutável, aprovação | Regra determinística + analista assina + auditoria; gabarito raro | Banco · regulado, falso positivo, dado sensível | O/N |
| Crédito PJ: covenants a partir de demonstrativos | Precisa recalcular índices e interpretar o contrato | Parser de demonstrativo, calculadora de índices, contrato de covenant, estado do trimestre | Recálculo determinístico dos índices; analista assina | Banco · sintetizar os balanços | D/B |
| Tesouraria: conciliação e previsão de caixa | É matching e regra; não há raciocínio aberto | Extratos + ERP + regra de match — mas a orquestração é workflow | Taxa de match automático; exceções humanas | CFO · sem risco especial | W/C |

## Família 4 — Operações e indústria

| Área | Falha do genérico | O específico adiciona | Verificador / prova | Quem paga · risco | V/C |
|---|---|---|---|---|---|
| Classificação fiscal de importação (NCM/HS) e origem | Nomenclatura versionada, notas explicativas e decisões vinculantes | Base tarifária versionada, histórico de decisões, cálculo de tributos, estado do processo, aprovação do despachante | Decisão vinculante como gabarito fraco; checklist de notas; despachante assina | Importador · multa, norma volátil | O/C |
| Proposta técnica contra especificação | Spec, matriz de requisitos e totais | Matriz de conformidade, recálculo de preço, estado do RFQ | Recálculo + checklist; comprador assina | Procurement · risco baixo | D/B |
| Fatura de energia: medição e contrato | Curva de medição, tarifa e cláusula contratual separadas | Recálculo tarifário, estado da fatura, regra contratual | Fatura recalculada bate centavo a centavo | Consumidor livre · dado de consumo | D/B |
| Diagnóstico de falha com telemetria de rede | Topologia, alarmes e runbook fora do contexto | Grafo de topologia, consulta a telemetria, runbook, estado do incidente | Hipótese tem de ser confirmada por métrica/log; replay de incidente sintético | Operadora · acesso a produção → sintetizar | D/B |
| Despacho de field service / programação de produção | É otimização com restrições — solver resolve | Solver + regra de restrição | Custo de rota e janela cumprida | Ops · usar como contraste | W/C |

## Família 5 — Software e infraestrutura

| Área | Falha do genérico | O específico adiciona | Verificador / prova | Quem paga · risco | V/C |
|---|---|---|---|---|---|
| Coding em repositório | Não falha — é o teto do genérico | Nada de específico | Teste/CI | — · vício de origem | G/C |
| Incident response em incidente simulado | Precisa de telemetria e hipótese falsificável, não prosa | Consulta a métricas/logs, runbook, estado do incidente, cronologia | Hipótese confrontada com dado; postmortem auditável | SRE · ambiente sintético obrigatório | D/B |
| Migração de esquema/dados com invariantes | Estado longo, contagem, checksum, rollback, aprovação por etapa | Dry-run, contagem/checksum, estado de etapa, aprovação entre etapas | Contagem + checksum + amostra comparada; testes de dados | Empresa · risco baixo | D/A |
| QA: teste a partir de spec com mutação | Teste plausível não é teste eficaz | Execução de mutantes, cobertura de requisito, estado do reparo | Mutation score — verificador barato de qualidade de teste | Engenharia · risco baixo, novidade boa | D/B |
| Triagem de vulnerabilidade e patch em sandbox | Precisa reproduzir a exploração | Sandbox, scanner, política de escopo, trilha | Exploit reproduz e depois falha | Segurança · dual-use, contenção | D/C |

## Família 6 — Criação e conhecimento

| Área | Falha do genérico | O específico adiciona | Verificador / prova | Quem paga · risco | V/C |
|---|---|---|---|---|---|
| Checagem de fato com fonte primária | A fonte tem de existir e sustentar o trecho | Resolução de fonte, alinhamento de span, registro de checagem | Span literal + documento resolve; editor assina | Redação · "verdade" difícil de avaliar | D/B |
| Correção de prova dissertativa com rubrica | Rubrica, consistência entre corretores, dado do aluno | Rubrica versionada, dupla avaliação cega, estatística de concordância, trilha | Kappa entre avaliadores + auditoria amostral | Escola/edtech · anonimizar aluno | D/B |
| Localização com glossário e memória de tradução | Glossário, TM e QA de formatação são externos | Glossário/TM, QA de tag e comprimento, estado por segmento | QA automática (tag, glossário, comprimento) + revisor | Agência · direitos de conteúdo | D/C |
| Clearance de direitos musicais/audiovisuais | Cadeia de titularidade, território, prazo e tipo de uso | Base de direitos, checklist por território/uso, estado da licença | Checklist + confirmação documental; jurídico assina | Produtora · contratual, jurídico | D/N |

## Família 7 — Setor público e defesa (predominantemente contraste)

| Área | Falha do genérico | O específico adiciona | Verificador / prova | Quem paga · risco | V/C |
|---|---|---|---|---|---|
| Elegibilidade e revisão de benefício | Regra + prova documental + renda + recurso | Motor de regra, estado do caso, trilha, via de contestação | Regra determinística funciona, mas o gatilho de erro é vida real | Governo · PII, justiça, sem ambiente de teste | O/N |
| Compras públicas: edital e impugnação | Estatuto local, prazo e jurisprudência do tribunal de contas | Base normativa versionada, checklist de habilitação, relógio de prazo | Checklist + auditor/advogado assina | Órgão/fornecedor · fragmentação por jurisdição | D/C |
| Triagem de petição / admissibilidade | Regra processual + precedente + prazo | Regra processual, base de precedentes, estado do processo | Regra + servidor assina; gabarito raro | Tribunal · dado sensível, acesso restrito | D/N |
| Emergência, defesa e inteligência | Protocolo de triagem e fusão de fontes classificadas | Protocolo, fontes classificadas, cadeia de custódia | **Não há** verificador barato nem benchmark aberto | Estado · segurança, vida humana | O/N |

## Família 8 — Plataforma e cliente

| Área | Falha do genérico | O específico adiciona | Verificador / prova | Quem paga · risco | V/C |
|---|---|---|---|---|---|
| E-discovery: privilégio e recall | Precisa medir recall/precisão e proteger privilegiado | Conjunto semente, revisão assistida, privilege log, estado do lote, contenção | Recall/precisão contra conjunto semente rotulado + auditoria | Departamento legal · confidencial → corpus sintético | O/B |
| Suporte Nível 2 com ferramentas de conta | Estado do cliente, ação de remediação e permissão | Consulta a conta, ações com aprovação, reprodutor de sessão, log | Replay de ticket em sandbox; ação reversível | SaaS · clichê, acesso a produção | D/B |
| Recrutamento: triagem de candidato | Não há o que verificar; rótulo e justiça ausentes | E o dano **cresce** quando se adiciona estado e ferramentas | Nenhuma — só consequência jurídica | RH · discriminação, LGPD/GDPR | G/N |
| Legal ops: intake e roteamento | Caminho previsível | Classificação + regra de roteamento + SLA | Acurácia de roteamento; workflow resolve | Jurídico · risco baixo | W/C |

## Cinco melhores casos para um curso de 10 h

1. **Contrato contra playbook (âncora).** O júri entende em 30 segundos; o verificador é span literal + checklist + teste de vazamento com canário; o aluno consegue construir em poucas horas com contratos sintéticos. É clichê de domínio, não de mecanismo — a novidade didática é a tríade "citação verificável, política de confidencialidade, ablação".
2. **Fechamento contábil com razão sintético.** Ensina o análogo mais puro do compilador: "o razão fecha". Prova binária, barata, visível, e o aluno pode gerar o dado. Domínio pouco explorado em cursos.
3. **Fatura de energia ou covenant recalculado.** O mesmo mecanismo reduzido a um documento estruturado: recálculo determinístico centavo a centavo. Mostra que o harness específico serve para **recomputar**, não para "responder melhor".
4. **Migração de esquema com invariantes + aprovação por etapa.** É o único caso da lista em que estado longo, permissão e aprovação humana são o núcleo, e não enfeite: dry-run, checksum, gate por etapa. Verificador barato e risco baixo. (QA por mutação é o bloco alternativo, se quiser um quarto mecanismo — o verificador mede a qualidade do teste, não a do código.)
5. **Correção dissertativa com rubrica e dupla avaliação cega.** Ensina o caso em que o verificador é humano e o que o harness precisa produzir é **concordância estatística**, não acerto. Força o aluno a desenhar amostragem e a ver um número (kappa). Original e barato, com anonimização.

## Cinco piores casos

1. **Emergência médica, despacho tático, defesa.** Sem sandbox, sem gabarito, dano irreversível, dados classificados. Serve só como parágrafo de contraste.
2. **Inteligência/defesa e prontuário real.** Não demonstrável em aula; o aluno não pode ver nem avaliar. Use a versão sintética ou não use.
3. **Recrutamento e triagem de candidato.** Sem gabarito, sem verificador, com risco jurídico e de discriminação; o harness só amplifica o dano. É o melhor "anti-caso" didático, nunca um bloco.
4. **KYC/AML como exercício prático.** Regulado, falso positivo, conjunto rotulado inacessível. Como conceito de trilha e escalonamento é ótimo; como caso de mão na massa, armadilha.
5. **Atuária e qualquer cálculo determinístico apresentado como harness.** O aluno sai achando que aprendeu harness quando aprendeu a chamar uma biblioteca. É a mentira pedagógica mais provável da lista.

## Três harnesses específicos que já existem (nomes a verificar pelo agregador)

- **Assistentes de prova formal sobre Lean** (família LeanDojo / miniF2F / sistemas tipo AlphaProof e AlphaGeometry, do DeepMind). Sobre um modelo base, adicionam kernel de prova como verificador binário, banco de lemas, feedback de erro do compilador e estado da prova. É o caso-limite: mostra que "harness específico" é mais forte quando o domínio já tem compilador. Verificar versões e atribuições antes de citar.
- **Agentes de química com ferramentas** (família ChemCrow e Coscientist). Adicionam planejamento de síntese, cálculo e controle de instrumento, checagem de segurança e registro de execução; a verificação vem de simulação, regra e experimento. Excelente exemplo de camada construída em cima do modelo — e o melhor alerta de dual-use.
- **Agentes de literatura científica com citação verificada e benchmark próprio** (família PaperQA2/LitQA). Adicionam grounding por citação, verificação de existência da referência e um conjunto de avaliação do próprio domínio. Complemento útil: agentes com biblioteca de habilidades e verificação por execução em loop (família Voyager/Minecraft), que é o melhor exemplo de **estado entre sessões** que eu conheço na literatura aberta.

## Onde a conversa pode estar errada

1. **"Harness específico" está largo demais.** Em boa parte das 40 linhas, o que falta não é camada de contexto e permissão: é **oráculo**. Recomendo separar explicitamente "verificador de domínio" de "harness de domínio" no material do curso — se o aluno não souber dizer qual dos dois ele está construindo, o curso perdeu o ponto.
2. **A camada de auditoria/log/permissão é infraestrutura de produto, não tese.** Construir DLP, SIEM, idP e retenção de log é trabalho de plataforma. O que é ensinável e específico é *política como código* (regras de acesso por campo, escalonamento, canário de vazamento). Cuidado para o curso não virar curso de compliance.
3. **Metade da lista é workflow ou retrieval disfarçado.** Tesouraria, despacho, intake, inventário, busca jurisprudencial, checagem de fato: um motor de regras ou retrieval com verificação de span resolve. Dizer isso abertamente fortalece a tese; esconder enfraquece.
4. **Ferramenta proprietária não é harness.** Em CAD, EDA, FHIR, MedDRA, o valor está na licença e no dado; o aluno não terá acesso e o curso não pode ensinar a construí-la. Nesses casos o veredito honesto é "defensável no mundo real, não ensinável aqui".
5. **Acesso a produção é outro curso.** Telemetria de rede, incident response e suporte Nível 2 só funcionam com runtime confiável, sandbox e reversibilidade. Sem isso é irresponsabilidade didática.
6. **A prova com números tem confundidores.** "Bateu o genérico" só vale com o mesmo modelo, o mesmo orçamento de tokens/tempo por braço, ablação camada por camada e custo por tarefa reportado; caso contrário o ganho é só verbosidade. E "não vazou" se prova com teste canário, não com inspeção ocular.
7. **O caso âncora é de domínio clichê.** Revisão de contrato é a demo que todo mundo já viu. Mantenha-o pela familiaridade do júri, mas deixe explícito que a novidade é o verificador e a ablação — ou considere trocar a âncora por contabilidade/fatura, que é menos batida e tem prova binária.
8. **"Humano assina" não é verificação escalável.** É aprovação. Se o curso usar isso, precisa ensinar desenho de amostragem e concordância, senão o aluno não vê número nenhum e não aprende o mecanismo.
9. **40 áreas é agenda de pesquisa, não currículo de 10 h.** Use 4 a 6 no corpo (âncora + dois blocos + um contraste workflow + um contraste "não usar"), e publique o resto como apêndice de decisão com a regra de bolso de quatro perguntas. O valor do apêndice é o critério, não a cobertura.

===== r2_status.json =====

[
  {
    "cadeira": "openai-codex-gpt-6-2-sol",
    "label": "openai-codex:gpt-6.2-sol",
    "ok": true,
    "segundos": 68.5,
    "palavras": 1966
  },
  {
    "cadeira": "deepseek-deepseek-v4-pro",
    "label": "deepseek:deepseek-v4-pro",
    "ok": true,
    "segundos": 61.7,
    "palavras": 2156
  },
  {
    "cadeira": "anthropic-claude-opus-5-5",
    "label": "anthropic:claude-opus-5-5",
    "ok": true,
    "segundos": 86.9,
    "palavras": 1912
  },
  {
    "cadeira": "zai-glm-5-3-flashx",
    "label": "zai:glm-5.3-flashx",
    "ok": true,
    "segundos": 59.8,
    "palavras": 2221
  }
]

===== r2_openai-codex-gpt-6-2-sol.md =====

**Mantenha contratos como âncora. Use conciliação contábil como bloco de transferência e uma checagem de fatura como contraste de workflow.** O contrato tem o verificador semântico mais fraco dos finalistas, mas é justamente onde o curso ensina algo que um teste de código não ensina sozinho: como combinar prova mecânica, julgamento especializado e uma regra de parada sem confundir os três.

## 1. Crítica cruzada: três furos por proposta

### Proposta 1

1. **Confunde consequência econômica com necessidade de um agente.** Em licitação, a consequência de errar é alta, mas uma matriz fixa pode conferir documentos, marcar lacunas e encaminhar ambiguidades. O harness só ganha espaço se decidir *qual evidência buscar a seguir* ou *qual hipótese descartar*, sob regras de aceitação. Risco justifica controles; não justifica autonomia.
2. **Usa desfecho operacional como gabarito de uma decisão intermediária.** Ganhar um chargeback não prova que o dossiê estava correto: a decisão também depende da contraparte e de fatos fora do pacote. Analogamente, o resultado oficial da licitação não prova que todas as justificativas estavam certas. Para avaliar o harness, rotule o que ele controla: evidência válida, prazo, enquadramento e encaminhamento.
3. **Chama teste diferencial de prova exata de modernização.** A igualdade é exata *nas entradas executadas*, não para todos os estados possíveis. O legado também pode estar errado. Sem decidir quais comportamentos preservar e quais corrigir, o verificador recompensa a reprodução de defeitos. Para dez horas, migração SQL delimitada dá a mesma lição com menos preparação.

### Proposta 2

1. **Faz a obrigatoriedade depender da facilidade de automatizar o verificador.** Uma atividade pode exigir isolamento e escalonamento mesmo quando só um especialista consegue julgar o mérito. E uma consulta, sem ação de escrita, pode exigir controles específicos de acesso. A qualidade da prova define se o caso é ensinável; não define sozinha quais controles são indispensáveis.
2. **Trata precedentes aduaneiros públicos como gabarito transferível.** Uma decisão sobre um produto depende dos atributos apresentados, da jurisdição e da versão da nomenclatura. Recuperar a decisão do próprio caso mede busca; aplicar uma decisão análoga sem verificar as diferenças mede pouco. Um teste sério separaria precedentes disponíveis de casos ocultos e aceitaria “atributo decisivo ausente”.
3. **Superestima o recall observável em revisão sistemática.** A lista publicada de artigos incluídos não reconstitui, por si só, o universo recuperado, os excluídos e a data de corte. Dá para medir recuperação dos positivos conhecidos; não dá para anunciar recall da revisão inteira ou parar com segurança com base nisso. É um bom bloco se vier com corpus congelado e decisões de triagem rotuladas.

### Proposta 3

1. **Toma fechamento contábil por correção do pareamento.** Um lançamento pode ser conciliado com o item errado de mesmo valor e o saldo ainda fechar. A prova precisa comparar *quais itens* foram pareados, além de testar conservação de valores, ausência de dupla baixa e tratamento de estornos.
2. **Troca validade por concordância na correção dissertativa.** Dois avaliadores podem concordar e aplicar mal a mesma rubrica. Uma estatística de concordância mede consistência sob aquele protocolo, não correção nem aprendizagem. O caso é útil para ensinar avaliação humana, mas não como demonstração barata de que o harness acertou.
3. **Usa “genérico basta” onde a conclusão é “não automatizar”.** Na triagem de currículos, falta de critério de aceitação e risco de discriminação não favorecem o genérico. São motivos para não delegar a seleção. Os vereditos sobre arquitetura só fazem sentido depois de decidir se a tarefa deve ser delegada.

## 2. O que adoto dos outros conselheiros

- Da **proposta 1**, adoto começar pelo custo da prova: definir o que pode ser reexecutado, o que precisa de revisão e o que não se consegue observar antes de escolher ferramentas.
- Da **proposta 2**, adoto separar execução de avaliação e distinguir um verificador que bloqueia a entrega de uma métrica calculada depois.
- Da **proposta 3**, adoto fazer do mapa de áreas um apêndice e usar um pareamento errado que fecha o saldo como teste obrigatório do bloco contábil.

## 3. Posição sobre as divergências

**Contrato é forte, embora o domínio seja familiar.** A demo clichê é “suba um PDF e receba um resumo”. O exercício forte é identificar um desvio que depende de um aditivo, citar a versão efetiva e se abster quando a evidência não basta. Uma citação literal pode ser irrelevante; uma regra bem identificada pode ter sido aplicada ao contrato errado. Entregue o parser pronto e faça o aluno resolver essas diferenças. Eu só trocaria a âncora por conciliação de exceções se não houvesse revisão jurídica do gabarito.

**A unidade de decisão é a tarefa, não a indústria.** Revisão contratual com precedência documental, conciliação de exceções com busca adaptativa e suporte com ações autorizadas são casos de harness específico quando o estado do domínio determina o que o agente pode fazer, verificar ou entregar. Consulta a manual é **retrieval**; conferência tarifária com entradas completas é **workflow com calculadora**; elegibilidade formalizada é **motor de regras**; escalas são **solver**; isolamento, segredos, controle físico e prazo de tempo real são **runtime ou infraestrutura**. Um harness pode chamar todos eles. Isso não faz dele o componente que resolve o problema.

**Execução e avaliação são artefatos separados.** O primeiro governa uma tarefa: ferramentas, estado, limites, evidência e aceite. O segundo compara variantes sobre tarefas ocultas e inclui falhas que o sistema não deve conhecer antes do teste. Podem compartilhar funções de verificação, mas não o gabarito. Um bom benchmark específico não torna específico o harness de execução.

**O humano pode verificar ou autorizar; a assinatura não diz qual papel exerceu.** É prova suficiente para a alegação limitada de que um especialista revisou a evidência e considerou aquele resultado aceitável, quando há rubrica, registro e tratamento de discordâncias. Assinar para liberar um pagamento ou assumir responsabilidade é autorização, não prova de correção. Para alegar superioridade, use revisão cega de uma amostra definida antes do teste e reporte discordâncias, não apenas aceites.

**Melhor prova binária: migração SQL em bases sintéticas pareadas.** Cada caso passa ou falha pela comparação dos resultados, preservando duplicatas e exigindo ordem só quando ela faz parte do contrato. Inclua nulos e datas em casos ocultos; não prometa equivalência universal. Fatura é ainda mais transparente para o júri, mas demonstra por que um workflow basta. Contabilidade é o melhor **bloco**: mostra quando a regra termina e a investigação começa. CAS é o melhor exercício curto para mostrar um verificador condicionado a hipóteses.

## 4. Onde o agregador tem razão — e onde exagera

- **(a) Compliance engolir a aula:** tem razão se os alunos construírem gestão de identidade, retenção ou prevenção de vazamento. Exagera se quiser tirar toda política: um único teste de exportação entre matérias, com dados-canário, ensina que autorização e correção são propriedades independentes. Um teste aprovado não garante ausência de vazamento.
- **(b) Quarenta áreas não cabem:** tem razão sobre o currículo, não sobre o valor do mapa. O mapa serve para seleção; não se converte em quarenta demos. Um caso é construído de ponta a ponta.
- **(c) Vertical com RAG:** tem razão se retirar a interface especializada deixar só “buscar e responder”. Exagera se exigir escrita externa: um agente de leitura já pode precisar buscar um aditivo adicional, resolver precedência e impedir a entrega de um achado sem suporte.
- **(d) Implementação longa demais:** tem razão para PDF bruto, conectores reais ou ambientes complexos. Pré-entregue texto com âncoras, adaptadores, base de teste e comandos de avaliação. O aluno implementa decisões sobre estado, verificação, nova busca e abstenção, não integração.
- **(e) Verificador jurídico fraco:** tem razão sobre mérito semântico. Exagera se usar força do oráculo como único critério para a âncora. A lição é mostrar, separadamente, localização válida, desvio correto e entrega autorizada. Não os esconda numa nota agregada.

## 5. Plano final

### Regra de decisão em quatro perguntas

1. **O próximo passo depende da evidência encontrada, ou um workflow, uma consulta ou um solver já resolve a tarefa?**
2. **Que regra do domínio deve ser imposta fora do modelo para consultar, mudar estado ou entregar o resultado?**
3. **Qual propriedade se verifica automaticamente, quem julga o restante e em que condição o sistema deve parar ou se abster?**
4. **Dá para demonstrar ganho sobre um workflow forte com dados públicos ou sintéticos, preparação compatível com a aula e custo comparável?**

### Cinco melhores, em ordem

1. **Âncora — contratos contra playbook:** aditivo muda a regra aplicável; o aluno implementa busca adicional, validação de citação e abstenção. Sem redline automática.
2. **Bloco — conciliação contábil de exceções:** matcher resolve o padrão; o agente investiga estornos e agrupamentos; o conjunto oculto testa pares corretos e dupla baixa.
3. **Exercício curto — migração SQL:** compare resultados nos dois dialetos e mostre uma consulta que roda, mas produz resultado errado.
4. **Contraste — fatura tarifária:** recalcule a cobrança usando tabelas congeladas; se os passos são fixos, não introduza um agente.
5. **Exercício curto — CAS:** verifique uma equivalência sob hipóteses explícitas e mostre um contraexemplo quando elas são removidas.

**Orçamento das dez horas:** uma para a régua e o contraste de fatura; cinco para contratos; duas para conciliação; uma para provas curtas de SQL e CAS, com material pronto; uma para comparar resultados. Na âncora, compare genérico, workflow forte e harness com o mesmo modelo, fontes autorizadas, casos ocultos e teto de custo. Mantenha o isolamento básico em todos os braços; teste as políticas separadamente. Retire o verificador de citação numa ablação e reporte omissões graves, acerto semântico, localização e custo separadamente.

### Três piores

1. **Despacho de emergência:** a prova depende de contexto operacional e desfechos que uma simulação curta não valida.
2. **Reconciliação de medicamentos na alta:** acertar a lista de discrepâncias não demonstra que a decisão clínica é segura.
3. **Seleção de candidatos:** concordância histórica não prova validade da seleção e pode reproduzir discriminação.

### Três exemplos existentes

*Descrições de arquitetura publicada, não verificadas nesta rodada; conferir a documentação primária antes de citar versões ou capacidades.*

- **Inspect Evals / SWE-bench sobre Inspect AI:** acrescenta tarefas ligadas a repositórios, ambientes de execução e avaliação de patches. A prova é a execução dos testes definidos para cada instância. É exemplo de **avaliação**, não de governança de produção.
- **LeanDojo sobre Lean, para agentes de prova:** oferece acesso estruturado a premissas e ao estado da prova, além de feedback durante a busca. A prova é a aceitação do teorema formalizado pelo Lean; isso não valida se o enunciado formal corresponde ao problema pretendido.
- **Voyager sobre um modelo de linguagem e o ambiente Minecraft:** acrescenta interface de ação, biblioteca persistente de habilidades e feedback de execução. A evidência é mudança observável no mundo para objetivos checáveis; isso não prova que a habilidade generaliza a outros estados.

### Dez áreas que parecem específicas, mas ficam fora da prática

1. **Conformidade estrutural de dossiê eCTD:** esquema e checklist dão o núcleo da prova; prefira workflow.
2. **Classificação NCM por decisões públicas:** preparar casos independentes com atributos completos custa mais que o bloco comporta.
3. **Screening de revisão sistemática:** sem corpus fechado e exclusões rotuladas, o recall vira métrica enganosa.
4. **Investigação AML:** decisões históricas não fornecem gabarito independente; dados reais são sensíveis.
5. **Timing de circuitos em EDA:** tem oráculo útil, mas instalação e pré-requisitos competem com a lição.
6. **Mudança de componente em CAD/PLM:** licenças, revisões e modelos realistas dominam a preparação.
7. **Simulação DFT:** o exercício tende a virar gestão de jobs e convergência, não desenho do loop do agente.
8. **Benefícios com regras formalizadas:** motor de elegibilidade e via de contestação são o núcleo; não delegue indeferimento.
9. **Despacho de rede elétrica:** controle determinístico e segurança física dominam; um simulador de aula não demonstra prontidão operacional.
10. **Localização de interfaces:** glossário, lint de placeholders e revisão demonstram um bom workflow, sem justificar um segundo bloco de contraste.

===== r2_deepseek-deepseek-v4-pro.md =====

## 1. Três furos de cada proposta alheia

### Proposta 1

1. **Confunde "controlado/auditável" com "harness específico".** Em AML, underwriting e farmacovigilância, o que a camada adiciona é governança: trilha, fila de aprovação, separação de acesso. Isso é compliance acoplada ao agente, não uma alteração do loop de decisão. O harness específico existe quando a política muda *o que o modelo pode escolher como próximo passo* e a verificação é do domínio. Colocar supervisão humana no fluxo não cria, por si, um verificador de domínio.

2. **A parte boa de "reconciliação de caixa" é do motor determinístico, não do agente.** A proposta reconhece que o matcher é determinístico, mas ainda posiciona o caso como exemplo de harness. O risco pedagógico é exatamente o aluno atribuir ao LLM um ganho que vem do solver. O caso só vale se o curso obrigar a ablação: retirar o matcher e deixar o agente sozinho para mostrar onde ele falha.

3. **Mistura harness de execução e harness de avaliação.** Em "migração SQL com equivalência semântica", o que se descreve é basicamente um eval set com dois motores e fixtures; não está claro o que a camada de execução decide. Um avaliador de domínio não se torna um harness de domínio só porque é específico. A proposta 1 usa "prova" como se fosse sempre parte do harness, quando em alguns casos é apenas o conjunto de teste.

### Proposta 2

1. **Superestima o gabarito público da classificação aduaneira.** Decisões e rulings públicos cobrem uma fração dos itens e, frequentemente, o ponto de dúvida está em atributos que a descrição pública não contém. O verificador barato confere apenas validade na árvore NCM/HS e obediência às regras gerais de interpretação; não confere classificação correta para itens ambíguos. Isso enfraquece o caso como demonstração de prova objetiva.

2. **Atribui "obrigatório" a casos clínicos sem decompor o verificador.** Reconciliação de medicamentos e farmacovigilância são obrigatórios no mundo regulado, mas a parte clínica — interação relevante, causalidade, seriedade — não é codificável de forma barata. O que o harness consegue verificar é prazo, elementos mínimos, duplicata e completude. Colocar esses casos como bloco prático leva o aluno a achar que fez um verificador clínico quando fez um checklist regulatório.

3. **CAS como Top 5 confunde ferramenta de domínio com harness específico.** O CAS é tool use com verificador determinístico: não exige estado longo, política de permissão, gate de confidencialidade ou trilha de decisão. É um ótimo exemplo de como importar um compilador para outro domínio, mas não ensina a construir a camada que liga permissão, estado e critério de parada. A proposta 2 critica exatamente isso em "solver", porém não aplica a régua ao CAS.

### Proposta 3

1. **Rotula "fechamento contábil" como bloco de harness quando sua prova vem do motor de regras.** O núcleo do ganho é o matcher e o invariante débito/crédito. Isso é justamente o contraste valioso, mas transformá-lo em bloco central de harness pode ensinar a mentira pedagógica que o próprio autor denuncia: o aluno aprende a chamar uma biblioteca e acha que construiu harness. Precisa ser apresentado como "workflow forte versus agente" e não como caso de harness específico.

2. **Trata kappa como prova de qualidade da correção, quando ele mede consistência.** Uma banca pode estar sistematicamente enviesada e mesmo assim ter concordância alta. O harness gera consistência; não gera validade. O caso só funciona se o curso separar "concordância entre revisores" de "acerto contra gabarito independente". Sem isso, é o mesmo vício do recrutamento que a proposta condena.

3. **Há inconsistência na linha ética.** A proposta posiciona recrutamento como anti-caso e correção de dissertação como bloco. Ambos são decisão sobre pessoas, com viés e risco de consequência. A diferença não é de mecanismo: é de contexto e de disposição do sistema educacional. Se recrutamento é "não usar" por ausência de gabarito e risco de discriminação, a correção automática de prova dissertativa carrega o mesmo problema; o único salvamento é anonimização e dupla avaliação, que também seria possível no recrutamento. A proposta não justifica a diferença.

## 2. O que adoto

- **Proposta 1:** régua de decisão por tipo de prova, e a definição de "obrigatório" como "se houver um agente com este escopo, ele precisa desses controles" — não como "esta atividade precisa de IA".
- **Proposta 2:** separar harness de execução e harness de avaliação; a tese do coding é parcial porque também há volume de treino e RL; o baseline "genérico justo" precisa de mesmo modelo, mesmo acesso e mesma restrição de custo.
- **Proposta 3:** ensinar política como código, não infraestrutura de DLP/SIEM; o teste de vazamento com texto-canário; e a ideia de publicar as 40 áreas como apêndice de decisão, não como currículo.

## 3. Posição sobre as divergências

**O caso âncora de contrato é forte ou clichê demais?** Ele é clichê de domínio, mas não de mecanismo. O júri entende em trinta segundos, há dados públicos e sintéticos, e o risco de confidencialidade é controlável. O problema é que "cláusula fora do padrão" é julgamento humano, não prova barata. Manter como âncora, mas explícito: o âncora serve para decompor o verificador em níveis — span literal que existe, regra do playbook que dispara, amostra assinada por advogado. Se eu trocasse, a âncora perderia o ganho de familiaridade. Manter.

**Quais áreas são realmente harness específico?** Harness específico de execução: revisão contratual contra playbook, e-discovery com privilégio, triagem SOC, migração com gates de etapa, suporte com ações reversíveis, classificação aduaneira com precedente versionado. Workflow/retrieval: tesouraria, conciliação simples, FAQ, tradução com glossário, edital com requisitos padronizados, elegibilidade de benefícios, inventário de reposição. Solver/motor de regras: escalas de produção, despacho, fatura tarifária, cenários de liquidez, IVA/ICMS, boa parte da conciliação. Runtime/infraestrutura: energia elétrica, robótica, bioinformática com pipeline HPC, EDA, CAD/PLM, operação de rede. Motor de regras com acesso restrito: KYC/AML e farmacovigilância, onde o agente organiza evidência, mas a decisão e o risco são de outra natureza.

**Harness de execução e de avaliação devem ser separados?** Sim, como artefatos distintos. A execução responde "o que o agente pode fazer e sob qual política"; a avaliação responde "como sei que o sistema acertou". O curso deve mostrar que um harness específico maduro quase sempre precisa dos dois, mas que confundi-los impede o aluno de entender o que está construindo. O momento mais claro é a ablação: tiro o verificador e mantenho as ferramentas; tiro as ferramentas e mantenho o verificador. O que quebra primeiro revela a natureza do artefato.

**Qual é o papel do verificador humano?** "Humano assina" é prova suficiente quando há amostragem pré-definida, critério registrado antes da revisão, concordância medida e cegamento entre a decisão do sistema e a revisão. Caso contrário, é aprovação, não verificação. Aprovação pode ser legítima para operação, mas não serve como evidência de que o harness acertou. O curso deve usar a palavra aprovação quando for aprovação.

**Qual é o melhor caso para mostrar prova binária e barata?** Fechamento contábil. Não é exatamente o mais excitante, mas é o análogo mais puro do compilador: "o razão fecha ou não fecha", com dados sintéticos que o aluno pode gerar. Fatura recalculada é parecida; migração é forte, porém adiciona atrito de SQL; CAS é excelente, mas não exercita estado e permissão. Contabilidade vence como bloco didático porque gera um número binário sem depender de sistema externo.

**Manter âncora jurídico e usar contabilidade como bloco, ou trocar?** Manter âncora jurídico e colocar contabilidade como bloco de prova binária. São complementares: o âncora ensina a fraqueza do verificador humano e a confidencialidade; o bloco ensina a prova barata que o âncora não tem. Não trocar.

## 4. Ataque às objeções do agregador

**(a) Curso virar compliance.** O agregador está certo se o currículo seguir a lista por tamanho. A correção é dedicar um único bloco à política como código: regra de acesso por campo, escalonamento, retenção de evidência e canário de vazamento. Nada de DLP, SIEM, idP ou trilha imutável como infraestrutura.

**(b) 40 áreas é agenda de pesquisa.** Correto. O curso deve usar quatro a seis peças: âncora, bloco binário, bloco de estado/permissão, um contraste de workflow e um contraste de "não fazer". As 40 áreas viram apêndice com a régua de decisão. O valor do apêndice é o critério, não a cobertura.

**(c) Harness específico pode ser só vertical com RAG.** O agregador está certo se o ensino não estabelecer o teste: o que o agente fez que um path fixo não faria, e como eu sei que fez certo. Se a resposta aceitar "base proprietária + prompt longo + log de produto", o curso perde a tese. A régua no início deve ser literal: sem verificador de domínio, sem harness específico.

**(d) Melhores casos trabalhosos demais.** Isso é real para EDA, CAD, energia, robótica e BI. A solução é restringir o curso a casos que funcionem com fixtures prontas, conectores simulados e verificação local. O agregador exagera se pensa que o aluno precisa construir qualquer coisa próxima de produção; basta que construa a ligação entre ferramenta, estado, política e verificação.

**(e) Âncora de contrato tem verificador mais fraco.** O agregador está certo. Mas essa fraqueza é a lição, não um defeito a esconder. Se o curso escolhesse contabilidade como âncora, ensinaria melhor o verificador, mas ensinaria pior a confidencialidade e o contrato social do domínio. O ideal é manter contrato como âncora e dizer abertamente: este é o caso de verificador fraco; o bloco de contabilidade é o caso de verificador forte. A comparação entre os dois é o que ensina.

## 5. Plano final fechado

**Regra de decisão em quatro perguntas**

1. Existe um verificador barato que o curso pode reexecutar ou recodificar localmente?  
2. O caminho é previsível a ponto de um fluxo fixo, solver ou motor de regras resolver melhor?  
3. O erro tem consequência e precisa de uma pessoa formalmente responsável pela decisão?  
4. O aluno consegue acessar os dados ou ferramentas necessários em tempo de aula e sem risco regulatório?

Se a pergunta 2 for "sim", é workflow. Se a 1 for "não" e a 3 for "sim", é aprovação humana dentro de um harness de governança. Se a 4 for "não", não use.

**Cinco melhores casos, em ordem**

1. **Revisão de contrato contra playbook — âncora.** Ensina o verificador fraco por decomposição em três níveis: citação literal, regra do playbook, amostra do advogado. Ensina confidencialidade com canário e bastião.
2. **Fechamento contábil com razão sintético — bloco de prova binária.** O razão fecha ou não. O aluno gera os lançamentos e descobre que o ganho real está no matcher determinístico; a ablação contra o LLM puro é devastadora.
3. **Migração de esquema com gates — bloco de estado, permissão e aprovação.** Dry-run, checksum, contagem, gate por etapa. Pouco depende de julgamento humano; quase tudo é invariante.
4. **Triagem SOC com logs sintéticos — exercício curto.** Ensina hipótese falsificável e evidência rastreada sem tocar produção; prova contra um playbook rotulado.
5. **Suporte com ações reversíveis em sandbox — contraste.** Mostra onde o chatbot genérico falha ao poder reembolsar, reativar ou trocar. O padrão τ-bench garante verificação por estado final do banco.

**Três piores casos**

1. **Recrutamento e triagem de candidatos** — sem gabarito independente, o harness amplifica viés; não é demonstrável de forma responsável.
2. **Reconciliação de medicamentos na alta** — a verificação clínica é humana e cara; com dados sintéticos, vira teatro e ensina checklist, não prova.
3. **Emergência, energia e defesa** — runtime crítico, sem sandbox, dano irreversível; confunde harness com infraestrutura de segurança.

**Três exemplos existentes de camada construída em cima de uma base**

- **SWE-agent** (aroeira de engenharia de software): adiciona interface de arquivo, busca própria e lint obrigatório que rejeita edição inválida. A prova continua sendo o teste/CI, mas a camada muda o loop de edição do modelo.
- **ChemCrow** (aroeira de química): adiciona ferramentas moleculares, checagem de segurança e consulta a reações. A prova barata é equilíbrio estequiométrico e validade química; a prova cara é o laboratório.
- **PaperQA2/LitQA** (aroeira de literatura científica): adiciona grounding por citação, verificação de que a referência existe e um benchmark próprio. É o melhor exemplo de harness de avaliação específico separado do executor.

**Dez áreas que parecem específicas, mas devem ficar de fora**

1. **KYC/AML** — regulado, sem gabarito real, dado sensível; serve só como contraste de governança.
2. **Farmacovigilância** — MedDRA licenciado, causalidade clínica sem verificador.
3. **Auditoria de prontuário** — PHI, regras locais, risco de sugerir cobrança indevida.
4. **Elegibilidade de benefícios** — o núcleo é motor de regras e decisão sobre pessoas.
5. **Operação de energia elétrica** — runtime de segurança, não harness.
6. **Robótica** — hardware, envelope físico, risco irreversível.
7. **EDA** — licenças caras, NDAs, sem valor didático marginal sobre código.
8. **CAD/PLM** — software proprietário e BOM confidencial; ferramenta não replicável.
9. **Field service com telemetria real** — acesso a produção e possibilidade de ação física.
10. **Bioinformática de pipeline HPC** — problema de infraestrutura e computação, não de contexto/verificação.

===== r2_anthropic-claude-opus-5-5.md =====

# Crítica cruzada e posição final

## 1. Três furos de cada proposta

### Conselheiro 1

- **Rebaixa o caso com melhor verificador.** Ele classifica a derivação com CAS como "workflow/contraste" porque "verificador bom não torna necessário um harness completo". Isso confunde *existir* um verificador com o *caminho ser fixo*. Numa derivação, o agente escolhe o próximo passo de forma aberta. O harness entra quando põe o CAS como **portão dentro do laço**, recusando o passo que não fecha. Essa é exatamente a tese do curso. Um workflow só chamaria o CAS no fim.
- **Contradição no próprio top 5.** Ele escolhe o confronto pedido–recebimento–fatura como caso âncora e, na mesma linha, escreve "confronto padrão é workflow, não caso de agente". O top 5 dele tem três casos com o mesmo mecanismo: invariantes, estado e aritmética (caixa, compras, disputas). Falta um caso em que a prova seja julgamento humano medido. Falta também um caso em que a ferramenta do domínio não exista no genérico.
- **Exemplos existentes que ilustram a taxonomia, não uma camada provada.** O pedido era "camada sobre uma base, e o que ela adiciona". Inspect com SWE-bench é harness de avaliação. STORM fica perto de workflow. FinRobot, como ele mesmo admite, não tem prova auditada. Nenhum dos três mostra **camada mais prova**, que é o que o júri precisa ver.

### Conselheiro 2

- **Boletim meteorológico no top 5.** Comparar o alerta com a observação posterior mede a habilidade do modelo numérico de previsão, não a do harness. O agente redige, não prevê. A prova chega atrasada, é probabilística e mistura a qualidade da previsão com a qualidade do texto. Além disso, aplicar limiar por região é um motor de regras.
- **SOC como "top candidate".** O ganho vem do enriquecimento, ou seja, de **acesso a dados** (IP, hash, ATT&CK), e não de verificação. O verificador proposto, "conjunto rotulado de alertas", é avaliação de classificador, e os rótulos dos datasets sintéticos vêm da própria injeção de ataque. Na comparação com o genérico, isso mede acesso, não harness.
- **Inflação de "obrigatório".** Ele marca como OBR áreas cuja prova é "comparação com auditor" ou "resultado oficial", por exemplo atuária, licitação e codificação clínica. Isso confunde **gravidade do erro** com **necessidade de harness**. Atuária é motor de cálculo. Chargeback usa o resultado da arbitragem como prova, mas esse resultado depende mais da evidência do lojista do que do dossiê. Voyager também não é uma camada "sobre um agente base": é um agente de pesquisa que roda sobre a API do jogo.

### Conselheiro 3

- **Contradição interna.** O melhor caso nº 3 dele, "fatura de energia recalculada centavo a centavo", é um cálculo determinístico. O pior caso nº 5 dele é "cálculo determinístico apresentado como harness". O mesmo mecanismo aparece nas duas listas.
- **Correção dissertativa: concordância tratada como validade.** Kappa mede consistência entre corretores, não acerto: dois corretores podem concordar no erro. O caso também é avaliação de pessoas, que é exatamente o motivo pelo qual ele próprio descarta recrutamento. Possivelmente cai em "alto risco" em regulações de IA para educação (não verificado).
- **Erro de categoria no veredito.** Ele marca recrutamento como "G" (genérico basta). "Não deveria ser automatizado" é diferente de "não precisa de harness". Ele também marca reconciliação de medicamentos como bloco, apesar de listar PHI e gabarito clínico caro. E declara a migração de esquema "o único caso" em que estado e aprovação são núcleo, o que ignora contratos (isolamento por matéria) e disputas (relógio de prazo).

## 2. O que adoto

- **Três braços de comparação (C1):** genérico com acesso legítimo às mesmas fontes, workflow forte e harness, todos com o mesmo modelo e o mesmo teto de custo. Isso supera a minha ablação isolada, porque também mede contra o workflow.
- **Definição de "obrigatório" (C1):** "se existir agente com este escopo, ele precisa destes controles". Isso desarma a crítica de que estaríamos defendendo IA em tudo.
- **"Validar o código não valida a classificação" (C1):** isso corrige a minha NCM. A árvore garante código existente; a classificação certa continua dependendo de precedente e atributo.
- **Canário e abstenção (C1, C3):** "não vaza" se prova com dado-canário. Abstenção é categoria própria, não acerto.
- **Tipos de prova (C2):** objetiva, revisão humana, auditoria e defasada. Devem ser explícitos por caso.
- **Regra de quatro perguntas (C3):** é o formato certo para o apêndice.
- **Política como código, não infraestrutura de compliance (C3):** DLP, SIEM e retenção ficam fora do curso.
- **Teste de mutação como verificador da qualidade do teste (C3):** é uma ideia original e pode virar exercício extra.

## 3. Posição sobre as divergências

**Âncora de contrato: forte ou clichê?** É clichê de domínio, não de mecanismo. Mantenho. O verificador fraco é justamente a lição: decompor a prova em três níveis.
- Citação literal: binária.
- Canário de vazamento: binário.
- Julgamento de desvio: medido por amostra cega.

Dois dos três níveis são binários. Trocar por contabilidade perde confidencialidade, isolamento por matéria e citação, que são o que distingue harness de solver.

**O que é harness e o que é outra coisa.**

| Categoria | Áreas |
|---|---|
| Harness específico de verdade (caminho aberto + verificador de domínio como portão + política) | contrato, e-discovery, NCM, disputas, screening de revisão sistemática, conciliação com exceções, migração com aprovação por etapa |
| Motor de regras ou solver com casca fina | elegibilidade de benefícios, escalas, atuária, liquidez, tarifas de energia, ICMS padrão |
| Retrieval | manual de compras, FAQ, field service simples |
| Runtime/infraestrutura | SRE, SOC, bioinformática, DFT, robótica, rede elétrica |

**Execução e avaliação: um artefato ou dois?** Dois, com uma ponte explícita. O verificador de execução só checa **propriedades sem gabarito**: citação existe, saldo fecha, código existe na árvore. O harness de avaliação checa **contra gabarito**. O mesmo código pode servir aos dois, mas o aluno precisa saber qual pergunta cada um responde. Essa distinção é mais nítida que a minha da primeira rodada.

**Verificador humano: prova ou aprovação?** "Humano assina" vale como prova quando quatro condições valem juntas:
1. a revisão é cega à saída do agente, ou ao menos à identidade do braço;
2. há amostragem desenhada;
3. o desacordo é registrado;
4. existe referência independente.

Sem isso, é aprovação: um controle de permissão que impede a ação, não uma medida de acerto. Um humano que vê a sugestão antes de decidir ancora no agente e infla a métrica.

**Melhor caso de prova binária e barata.** Conciliação contábil sintética, com uma ressalva que ninguém fez: o saldo pode fechar com pareamento errado ou com um lançamento de ajuste (plug). O verificador precisa ser **invariante + pares de gabarito + proibição de plug sem aprovação**. Migração SQL é o segundo melhor, mas fica perto demais de coding. CAS é o mais puro, mas acadêmico.

**Âncora jurídico ou troca?** Mantenho o âncora jurídico. A contabilidade entra como bloco **antes** do âncora (horas 2 a 3), para que o aluno veja o análogo do compilador primeiro e depois enfrente a prova em níveis.

## 4. Objeções do agregador

- **(a) Virar curso de compliance.** Certo como risco, exagerado como diagnóstico. Permissão entra como **um** módulo de política como código (isolamento por matéria, bloqueio de exportação, canário), e o log é o mesmo trace da avaliação. Regra prática: nenhum controle entra no curso sem um teste que falha quando ele é removido.
- **(b) Quarenta áreas são agenda de pesquisa.** Certo. Quatro ou cinco casos no corpo, o resto em apêndice com a regra de quatro perguntas.
- **(c) Vertical com RAG.** Parcialmente certo. O teste de corte é a ablação: remova o portão do verificador e a política. Se a precisão e o teste de canário não mudarem, era RAG vertical. O curso deve rodar esse teste diante do júri.
- **(d) Trabalhoso demais.** Certo para EDA, bioinformática, legado e SOC. Exagerado para contrato, conciliação e NCM, desde que o curso entregue parser, fixtures, conectores simulados e o contrato do verificador. O aluno constrói estado, portão, política e eval.
- **(e) Âncora com verificador fraco.** Certo no julgamento de desvio, errado no conjunto. Citação e vazamento são binários. A fraqueza vira conteúdo: medir cada nível separadamente.

## 5. Plano final

### Regra de decisão

1. **Verificador:** existe uma propriedade do resultado que dá para checar sem humano (span, invariante, reexecução, esquema)? Se não, só entra com amostra cega desenhada.
2. **Caminho:** o próximo passo depende do que foi encontrado, ou o caminho é fixo? Se é fixo, use workflow, motor de regras ou solver.
3. **Consequência:** o resultado é uma ação ou decisão com responsável nomeado, ou só uma consulta? Se é consulta, retrieval resolve.
4. **Acesso:** o aluno consegue dado público ou sintético e ferramenta sem licença nem produção? Se não, a área fica fora do curso.

### Cinco melhores casos, em ordem

1. **Revisão de contrato contra playbook: âncora.** Contratos públicos (EDGAR/CUAD, não verificado quanto à licença atual) com playbook sintético. Verificador em três níveis, canário de vazamento e três braços de comparação.
2. **Conciliação contábil sintética: bloco.** Prova binária (invariante + pares de gabarito + proibição de plug). Ensina a divisão entre regra e LLM.
3. **Classificação NCM/HS com precedentes publicados: bloco.** Ensina a ferramenta que não existe no genérico (árvore + ordem das RGIs) e a diferença entre "código válido" e "classificação correta". Usar só casos com decisão publicada.
4. **Screening de revisão sistemática: exercício curto.** O gabarito vem dos incluídos em revisões publicadas. Ensina orçamento e regra de parada por recall estimado. CAS como gate fica como alternativa de uma hora.
5. **Elegibilidade com motor de regras (estilo OpenFisca) ou escala com solver: contraste.** O aluno constrói o "harness fino" e prova que adicionar autonomia piora custo e variância.

### Três piores casos

- **Reconciliação de medicamentos:** detectar discrepância não valida a decisão clínica, e com dados sintéticos vira teatro.
- **Recrutamento:** a avaliação mede viés, não acerto, e o harness amplifica o dano.
- **AML com alertas históricos:** o rótulo é o que o banco decidiu, não a verdade, e o dado é sensível.

### Três harnesses existentes

Confirmar versões e números nos artigos antes de citar; nada abaixo foi verificado.

- **SWE-agent.** Sobre o modelo, adiciona uma interface agente–computador: visualizador com janela, busca e edição com lint que rejeita sintaxe quebrada. Prova: issues resolvidas no SWE-bench, com ablações da interface reportadas no artigo.
- **PaperQA2.** Sobre busca e leitura, adiciona rastreamento de citação, verificação de que o trecho sustenta a afirmação e um conjunto próprio de avaliação (LitQA2). Prova: acerto e precisão de citação no benchmark com gabarito.
- **Provadores sobre Lean (LeanDojo; família AlphaProof).** Adicionam kernel de prova como portão, banco de lemas e estado da prova. Prova: a verificação do kernel, binária e perfeita. É o caso-limite da tese.

### Dez áreas que parecem específicas mas ficam fora

1. **SOC/triagem de alertas:** o ganho é acesso a dados, e os rótulos são sintéticos.
2. **SRE em produção:** é runtime e sandbox.
3. **Previsão ou alerta meteorológico:** a prova mede o modelo numérico, não o harness.
4. **Bioinformática e DFT:** orquestração e HPC.
5. **Robótica e rede elétrica:** segurança física e tempo real.
6. **EDA e CAD/PLM:** licença e setup consomem a aula.
7. **Atuária, liquidez e tarifas:** cálculo determinístico.
8. **Correção dissertativa:** avalia pessoas, e concordância não é validade.
9. **Benefícios em implantação real:** recurso, vigência e equidade não cabem em fixtures.
10. **Emergência, defesa e inteligência:** sem sandbox nem gabarito.

===== r2_zai-glm-5-3-flashx.md =====

## 1. Três furos em cada proposta

**Proposta 1 (organizada por tipo de prova)**

- **A régua de "obrigatório" mede o que aconteceria se você implantasse um agente, não se você deveria implantá-lo.** "Se houver um agente com este escopo, ele precisa desses controles" é verdade para quase toda ação com consequência, e por isso o rótulo aparece sempre emparelhado com "permissão por caso", "bloqueio de exportação", "idempotência" — controles que um workflow também carrega. Mecanismo: o veredito fica sobre implantação, não sobre necessidade de agência, e deixa de discriminar harness de camada de autorização.
- **Aprovação promovida a verificação na coluna Prova.** Em field service ("técnico confirma diagnóstico"), alfândega ("especialista confirma código"), sinistro ("regulador valida interpretação"), existe um assinante, não um oráculo. O próprio texto avisa que a prova é cara e ainda assim classifica as três como defensáveis. Mecanismo: a coluna registra a existência de um humano, não o desenho de amostragem; sem N, cegamento e concordância, "o especialista confirma" não produz número comparável entre braços.
- **Inflação de âncora.** Marca contratos, controles de compras, disputas e reconciliação de caixa como "caso âncora", e ainda põe SQL entre os cinco melhores. Mecanismo: "âncora" deixa de ser a peça única que sustenta a tese e vira rótulo de qualidade — o que contradiz a própria regra pedagógica do documento ("um caso completo, um bloco, contrastes curtos").

**Proposta 2 (36 áreas por indústria)**

- **Confunde "existe ferramenta de domínio" com "existe harness".** EDA com timing (obrigatório), FEA/CFD, CAD/BIM: nesses casos quem dá a prova é o simulador, e um script no lugar do LLM passaria no mesmo teste. Mecanismo: a camada avaliada é a ferramenta, não a ligação entre a decisão do agente e a evidência; o rótulo "obrigatório" herda o prestígio do domínio.
- **Os cinco melhores não têm a mesma natureza de prova.** Contrato (span literal), SQL (teste diferencial), boletim meteorológico (observação futura, estocástica e defasada) e SOC (rótulo de alerta sem dizer quem rotulou) entram no mesmo pódio. Mecanismo: "prova com números" fica incomensurável; dois dos cinco produzem números que não se comparam, e meteorologia é avaliação por retrospecto — que não serve de portão dentro do laço.
- **"Obrigatório" virou sinônimo de "alto risco", e os "piores" viraram a lista dos "não usar".** KYC, underwriting, benefícios e emergência são classificados como obrigatórios *porque são vetados no curso*. Mecanismo: o veredito passa a medir consequência, não se o harness é a parte que resolve; e "pior caso" deveria ser o caso atraente e pedagogicamente errado, não o que já está fora por definição.

**Proposta 3 (por mecanismo, com critério a/b/c)**

- **A condição (b) transforma "oráculo caro" em veredito, não em problema de desenho.** Ao exigir verificador codificável para "obrigatório", rebaixa tudo que envolve julgamento (cobertura de sinistro, codificação clínica, contrato) para "defensável com humano assinando" — e depois recomenda contrato como âncora, cujo veredito principal ("está fora do padrão") não é codificável. Mecanismo: o critério rejeita o próprio caso que o curso adota, e "humano assina" aparece como consolo em vez de protocolo.
- **Cria a separação execução/avaliação e não a aplica na tabela.** "Screening de revisão sistemática" é "quase obrigatório" porque o conjunto rotulado é o artefato; "conciliação bancária" é obrigatória porque as invariantes são o artefato. Mecanismo: onde o eval set é o produto, o aluno sai achando que montar 50 casos rotulados é construir o sistema — a coluna Veredito não diz qual dos dois artefatos está sendo julgado.
- **Rejeita casos em nome de "novidade" quando o próprio critério manda aceitar.** Descarta EDA/RTL por "pouca novidade frente a coding" e migração SQL por "muito próximo de coding", ainda que ambos cumpram (b): asserção formal e teste diferencial. Mecanismo: novidade é propriedade do domínio, não da interface de verificação; RTL é o único ponto da lista em que a aceitação é uma obrigação de prova, mais forte que teste.

## 2. O que adoto

De P1: a régua de ablação — mesmo modelo, conjunto oculto, teto de custo, três braços (genérico com as mesmas fontes, workflow forte, harness específico) — e a exigência de separar ganho de acesso a dado de ganho de orquestração; abstenção como categoria explícita, não como acerto; "nenhum vazamento observado" com dados-canário é limite, não certificado.
De P2: Voyager como o melhor exemplo aberto de **estado entre sessões** (biblioteca persistente de habilidades + feedback do ambiente); "o coding genérico não é um caso específico, é a evidência da tese"; e as quatro naturezas de prova (objetiva, revisão humana, auditoria, defasada).
De P3: separar harness de execução e harness de avaliação como artefatos distintos; SWE-agent como o melhor exemplo existente de camada sobre harness base (o lint que rejeita edição é portão, não prompt); o alerta de que, com MCP/skills, "específico" precisa nomear o que **não** se pluga; e o screening com recall/PRISMA como a melhor demonstração pública de orçamento + log.

## 3. Posição sobre as divergências

**Âncora de contrato: forte, e não é clichê de mecanismo.** É clichê de domínio, e isso é ativo — o júri entende em trinta segundos. O que precisa mudar é a manchete do número. Não anuncie "acertou X% das cláusulas fora do padrão"; anuncie as três escadas separadamente: (i) a citação existe literalmente, na página e no parágrafo; (ii) a regra do playbook disparou e é rastreável; (iii) o rótulo "fora do padrão" concorda com advogado em amostra cega. Só (i)+(ii) sustenta a comparação com o genérico; (iii) é a lição de que verificação tem preço. Trocar por contabilidade ganharia oráculo e perderia metade da tese (confidencialidade, citação, permissão).

**Classificação por mecanismo:**

| Camada que resolve | Áreas |
|---|---|
| Harness específico (portão + estado + permissão + verificação) | contrato contra playbook; e-discovery/privilégio; fechamento e conciliação contábil; reconciliação de caixa; migração SQL diferencial; triagem de incidente SRE em leitura; disputa/chargeback (estado + prazo + exportação reduzida); confronto pedido–recebimento–fatura com exceções; suporte com ação (estado final, à la τ-bench); precedência de versão em apólice; autorização prévia; ICSR de farmacovigilância (elementos mínimos + relógio + dedupe) |
| Workflow / motor de regras | elegibilidade de benefícios; documentação de importação; escalas e produção; tesouraria simples; fatura de energia; cenários de liquidez; tradução com glossário + lint; QC audiovisual; intake/roteamento; FAQ |
| Retrieval | consulta a manual/contratação pública; troubleshooting de campo; busca de precedentes; leitura de norma em compliance |
| Solver | roteamento e replanejamento logístico; programação de produção; reposição de inventário; despacho de field service |
| Runtime / infraestrutura | bioinformática; DFT/HPC; robótica; energia/SCADA; emergência; SRE em produção real |
| Harness fino sobre verificador forte (CAS/formal) | derivação em física; RTL/EDA; provas em Lean |

**Execução × avaliação: artefatos separados, no mesmo exercício.** Dono, tempo de vida e critério de aceite diferentes: o portão vive no fluxo, o eval set vive no banco de tarefas. Consequência prática: o instrutor guarda um conjunto oculto; o aluno entrega os dois artefatos e é avaliado nos dois — se o portão dispara quando deve, e se o conjunto tem casos de borda rotulados pelo ambiente (não pela saída do próprio modelo). Onde o eval set é o produto (screening, contrato), diga isso na cara: o aluno está exercitando desenho de avaliação.

**Humano: prova só com desenho; sem desenho, é aprovação.** "Humano assina" é prova suficiente quando (a) quem assina é o dono da decisão, (b) a assinatura vem de amostra com N declarado, estratificada e cega, (c) a concordância é reportada (kappa ou percentual) e (d) o rótulo é desfecho do caso, não política. Fora disso é portão de permissão: impede a ação, não mede acerto. No curso, aprovação pertence à coluna de permissão; rótulo humano pertence à seção de avaliação — nunca à mesma frase.

**Melhor prova binária e barata: fechamento contábil.** É invariante, não rótulo: débito iguala crédito, saldo fecha, nenhuma dupla baixa — e o portão é o próprio invariante. Bônus didático: obriga a comparar com o matcher determinístico e a mostrar onde o LLM só entra no resto. Segundo, teste diferencial de migração SQL; terceiro, igualdade simbólica no CAS. Fatura recalculada é bom oráculo, mas trivializa com planilha — serve melhor como contraste.

**Manter o âncora jurídico, com contabilidade/fatura como bloco.**

## 4. Objeções do agregador

(a) **Exagera ao temer compliance; certo no limite.** Errado: DLP, SIEM, retenção de log, IdP são plataforma e não são tese. Certo: se permissão e auditoria ocuparem o lugar do verificador, o curso vira curso de controles. Higiene: todo módulo de política prova seu valor numa ablação (retirar a política muda um número medido); no máximo um módulo de quatro é política. Mas não cortar a política do âncora — sem o teste de vazamento com canário, "não vaza" vira "recupera melhor".
(b) **Certo no formato, exagerado na consequência.** 40 áreas não é currículo: mova a taxonomia para apêndice com a regra de decisão anexada e restrinja o corpo a 6 casos. Mas não jogue a taxonomia fora: ela é a prova de que existe critério e o banco de onde o aluno escolhe o próprio exercício.
(c) **Certo, e o critério é mais estreito do que "estado e ferramentas".** Com MCP/skills, "específico" tem de nomear o que não se pluga: verificador como portão, política fora do modelo, estado do domínio, eval set. Um vertical com RAG é exatamente o caso de contraste que o curso precisa mostrar — mantenha um, com nome.
(d) **Exagera.** O trabalho está em fixtures e conectores, e isso é do instrutor. O aluno gasta o tempo em estado, política, composição de ferramentas e contrato do verificador. O risco real não é volume de código: é o aluno nunca ver um caso falhar. Entregue casos quebrados e o oráculo que os pega.
(e) **Certo, e é a frase mais importante do curso — mas não se responde com troca de âncora.** Responde-se com escadas: manchete na escada barata, julgamento humano medido à parte. Nenhum candidato computacional preserva as duas metades (evidência + confidencialidade) do âncora.

## 5. Plano final fechado

**Regra de decisão, quatro perguntas:**
1. É consulta ou ação? Consulta → retrieval, e pare.
2. O próximo passo pode ser fixado antes de ver o estado? Se sim → workflow, motor de regras ou solver, com agente só no intake.
3. Existe verificação barata (recalcular, invariante, span literal, teste diferencial, asserção formal)? Se não → o caso é protocolo de amostragem humana desenhado, ou não é caso.
4. O erro tem consequência externa que o modelo não pode autorizar sozinho? Se sim → portão de permissão, alçada e trilha fora do modelo.

**Cinco melhores, em ordem, com papel:**
1. Contrato contra playbook — **âncora**; manchete na escada barata; teste de vazamento com canário.
2. Fechamento/conciliação contábil sintético — **bloco**; prova binária e confronto honesto com determinístico.
3. Migração SQL com equivalência semântica — **bloco**; oráculo executável fora do jurídico, demonstra transferência do mecanismo.
4. Screening de revisão sistemática (recall/PRISMA sobre revisões publicadas) — **bloco**; orçamento de leitura, regra de parada e desenho de avaliação com gabarito público.
5. Contraste: fatura de energia recalculada por regra/planilha — **exemplo de contraste**; o mesmo critério de aceite passa sem agente, e é isso que o aluno precisa ver.
Alternativa ao 4 para audiência de produto: suporte com ação (estado final comparado ao esperado), que troca desenho de avaliação por permissão e estado.

**Três piores:**
1. Reconciliação de medicamentos na alta — gabarito clínico caro e dado proibido; com sintéticos vira teatro e a decisão que importa nunca é verificada.
2. Triagem de currículos — não há oráculo; a única métrica honesta é viés, e o harness com estado só amplia o dano.
3. Operação de rede elétrica / emergência / robótica — o núcleo é runtime e decisão de segurança; ensinar a casca ensina errado.

**Três exemplos existentes (o que a camada adiciona → a prova):**
- **SWE-agent (Princeton, 2024; versões atuais a confirmar):** sobre um harness de coding genérico, adiciona interface agente–computador com visualização por janela, busca própria e lint que **rejeita** a edição sintaticamente inválida. É portão, não prompt; prueba = diff + teste/CI. Melhor argumento de que até no coding a camada muda o resultado com o mesmo modelo.
- **ChemCrow (2023; confirmar versão):** adiciona ferramentas de química (validade via RDKit, nome↔SMILES, checagem de segurança e de substância controlada) e política que bloqueia rotas. Prova barata: validade sintática e estequiometria; a prova que decide é a bancada.
- **PaperQA2 (FutureHouse; confirmar versões):** adiciona texto completo, rastreamento de citação, verificação de que a citação sustenta a afirmação e um conjunto de avaliação próprio — o melhor exemplo de eval set como parte da camada específica; a prova é aderência a respostas com gabarito. Bônus de estado entre sessões: Voyager (biblioteca persistente de habilidades + feedback de execução).

**Dez áreas que parecem específicas e ficam de fora:** reconciliação de medicamentos (oráculo clínico caro, dado proibido); triagem de currículos (sem oráculo, métrica de viés); KYC/AML com rótulo real (o banco não sabe o que deixou passar); emergência/dispatch (vida, runtime); energia/SCADA (manobra física, tempo real); robótica/DFT/HPC (infraestrutura, não camada de agente); inteligência e defesa (classificado, avaliação impossível); decisão autônoma de underwriting de crédito (aprovação passada não valida qualidade nem equidade); CAD/PLM (software fechado, dado inacessível); EDA/RTL como âncora (licença e pré-requisitos consomem a aula — cabe como 15 min na aula de verificador, pelo valor da obrigação de prova formal).