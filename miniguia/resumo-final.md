## Miniguia de Estudo

### 1. Resumo Estruturado

#### O que são agentes de IA?
Agentes de IA são sistemas que utilizam modelos de linguagem e outros componentes para interpretar objetivos, planejar ações, consultar ferramentas, usar contexto e executar tarefas com algum nível de autonomia.

#### Diferença entre agente e prompt simples
Um prompt simples normalmente gera apenas uma resposta textual.  
Já um agente pode raciocinar em múltiplas etapas, acessar ferramentas, consultar memória, avaliar resultados e continuar a execução até atingir um objetivo.

#### Componentes principais
- **Objetivo:** o que o agente precisa resolver.
- **Contexto:** informações usadas para orientar a resposta.
- **Memória:** dados persistentes ou temporários utilizados durante a execução.
- **Planejamento:** decomposição da tarefa em etapas.
- **Ferramentas:** APIs, buscadores, bancos de dados, arquivos, calculadoras etc.
- **Execução:** realização das ações necessárias para completar a tarefa.
- **Avaliação:** verificação do resultado antes de encerrar o fluxo.

#### Casos de uso
- Assistentes de programação.
- Automação de atendimento e suporte.
- Análise de documentos.
- Geração de relatórios.
- Orquestração de tarefas operacionais.
- Agentes para busca, síntese e decisão assistida.

#### Limitações
- Dependência da qualidade do contexto.
- Possibilidade de respostas incorretas.
- Custos computacionais.
- Necessidade de controle, validação e observabilidade.
- Riscos ao executar ações sem restrições adequadas.

---

### 2. Glossário

- **Agente de IA:** sistema que interpreta objetivos e executa ações com apoio de modelos e ferramentas.
- **LLM:** modelo de linguagem de grande porte capaz de compreender e gerar texto.
- **Prompt:** instrução enviada ao modelo para orientar a saída.
- **Memória:** mecanismo para manter informações úteis entre etapas ou interações.
- **Ferramenta:** recurso externo que o agente pode usar, como busca, banco de dados ou API.
- **Planejamento:** divisão de uma tarefa complexa em passos menores.
- **RAG:** abordagem em que o modelo consulta fontes externas antes de responder.
- **Contexto:** conjunto de informações disponíveis no momento da geração da resposta.
- **Autonomia:** capacidade de agir com menor dependência de instruções manuais a cada passo.
- **Orquestração:** coordenação de etapas, ferramentas e regras dentro do fluxo do agente.

---

### 3. Prompts Reutilizáveis

#### Para entendimento inicial
- `Explique [conceito] em linguagem simples e com foco em desenvolvimento de software.`
- `Resuma este material em 5 tópicos principais.`

#### Para aprofundamento
- `Explique como [conceito] funciona em etapas.`
- `Compare [conceito A] e [conceito B] em uma tabela com diferenças práticas.`

#### Para revisão
- `Crie 10 perguntas de revisão com gabarito sobre este conteúdo.`
- `Monte um glossário com os principais termos e definições curtas.`

#### Para síntese
- `Transforme este conteúdo em um miniguia de estudo com resumo, glossário e checklist final.`
- `Liste os pontos mais importantes usando apenas as fontes fornecidas.`

#### Para troubleshooting
- `A resposta ficou genérica. Reescreva com foco em exemplos práticos.`
- `Refaça a explicação em nível intermediário, com mais precisão técnica e menos generalidades.`

---

## Aprendizados Principais

Ao longo deste estudo, percebi que o valor do NotebookLM não está apenas em resumir fontes, mas em permitir um ciclo iterativo de aprendizado baseado em perguntas melhores.

Também ficou claro que a qualidade da resposta depende fortemente de três fatores:
- qualidade das fontes;
- clareza do objetivo;
- precisão do prompt.

Em outras palavras, estudar com IA exige curadoria, direcionamento e senso crítico.
