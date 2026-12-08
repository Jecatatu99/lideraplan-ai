# LideraPlan AI

Assistente de planejamento com inteligência artificial para desenvolvimento de competências em **gestão de pessoas e liderança**.

> **Aviso:** este projeto foi desenvolvido para fins educacionais e de portfólio. Todos os objetivos, cenários, atividades e resultados apresentados são fictícios. Nenhuma informação pessoal, empresarial ou confidencial foi utilizada.

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Problema que o assistente resolve](#problema-que-o-assistente-resolve)
- [Diferencial da solução](#diferencial-da-solução)
- [Ferramentas e recursos utilizados](#ferramentas-e-recursos-utilizados)
- [Instruções aplicadas](#instruções-aplicadas)
- [Estrutura do Planner](#estrutura-do-planner)
- [Habilidades do assistente](#habilidades-do-assistente)
- [Demonstração prática](#demonstração-prática)
- [Testes realizados](#testes-realizados)
- [Evidências](#evidências)
- [Limitações](#limitações)
- [Próximas evoluções](#próximas-evoluções)
- [Como reproduzir](#como-reproduzir)
- [Checklist de entrega](#checklist-de-entrega)
- [Conclusão](#conclusão)

---

## Sobre o projeto

O **LideraPlan AI** é um assistente que transforma objetivos de desenvolvimento em gestão de pessoas e liderança em planos de ação claros, realistas e acompanháveis.

O método foi estruturado para:

1. Esclarecer e registrar o objetivo;
2. Transformar o objetivo em plano de ação;
3. Adaptar as atividades à rotina disponível;
4. Antecipar obstáculos e preparar alternativas;
5. Revisar o progresso e reorganizar pendências;
6. Apoiar a preparação de conversas de liderança.

A demonstração utiliza um objetivo fictício de desenvolvimento de competências em liderança durante **12 semanas**, com disponibilidade de **três horas por semana**.

---

## Problema que o assistente resolve

Objetivos de desenvolvimento profissional normalmente começam como intenções amplas, por exemplo:

- “Quero melhorar minha liderança”;
- “Quero aprender a dar feedback”;
- “Preciso desenvolver minha comunicação”;
- “Quero me preparar para liderar uma equipe”.

Essas intenções nem sempre possuem prazo, critério de sucesso, atividades definidas, tempo reservado na rotina, evidências de evolução ou um processo de acompanhamento.

Sem esses elementos, o objetivo pode permanecer apenas como uma intenção. O LideraPlan AI resolve esse problema ao conectar **objetivo, plano de ação, rotina, obstáculos, evidências e revisões** em um único método.

---

## Diferencial da solução

O LideraPlan AI não se limita a gerar uma lista de tarefas. Seus principais diferenciais são:

### Planejamento adaptável

O assistente reorganiza as atividades quando a disponibilidade muda, sem apagar ou considerar tarefas pendentes como concluídas.

### Evidências de evolução

Cada atividade deve produzir uma evidência verificável, como:

- Diagnóstico preenchido;
- Resumo estruturado;
- Roteiro de conversa;
- Estudo de caso respondido;
- Simulação registrada;
- Matriz de responsabilidades;
- Plano de mediação;
- Relatório de revisão.

### Controle da carga semanal

A demonstração considera um limite de **180 minutos por semana**. O assistente valida a duração antes de apresentar o plano final.

### Antecipação de obstáculos

Cada obstáculo recebe probabilidade, impacto, sinal de alerta, ação preventiva e plano alternativo.

### Acompanhamento contínuo

O progresso é revisado semanalmente. Pendências permanecem visíveis e são redistribuídas sem sobrecarregar a semana seguinte.

### Conversas de liderança

Além das cinco habilidades principais de planejamento, o projeto inclui uma habilidade adicional para preparar conversas de feedback, reconhecimento, delegação, alinhamento e gestão de conflitos.

---

## Ferramentas e recursos utilizados

### Adaptação da proposta original

O desafio sugere a utilização do **Notion** e do **ChatGPT**. Neste projeto, o método foi transportado para ferramentas equivalentes do ecossistema Microsoft.

| Recurso da proposta | Recurso utilizado | Função no projeto |
|---|---|---|
| Notion | Microsoft Excel | Estruturação do Planner |
| Páginas do Notion | Páginas do Copilot Notebook | Documentação das habilidades |
| Notion AI ou ChatGPT | Microsoft Copilot | Execução das instruções e testes |
| Espaço do projeto | Microsoft Copilot Notebooks | Centralização do contexto e das referências |
| Publicação | GitHub | Documentação pública e portfólio |

Essa adaptação demonstra que o método pode ser aplicado em diferentes ferramentas de planejamento e inteligência artificial.

### Microsoft Copilot Notebooks

O Copilot Notebooks foi utilizado para:

- Centralizar o contexto do projeto;
- Adicionar o Planner como referência;
- Organizar as páginas das habilidades;
- Executar os testes;
- Registrar a demonstração;
- Produzir respostas baseadas nas referências adicionadas.

### Microsoft Excel

O Excel foi utilizado como Planner estruturado. A planilha contém tabelas, listas suspensas, fórmulas de progresso e as seguintes abas:

- Como usar;
- Objetivos;
- Plano de Ação;
- Rotina;
- Competências;
- Obstáculos;
- Revisões.

A planilha está disponível em [`planner/planner-lideranca.xlsx`](planner/planner-lideranca.xlsx).

### GitHub

O GitHub foi utilizado para publicar:

- O arquivo principal de apresentação;
- As instruções das habilidades;
- A demonstração prática;
- Os resultados dos testes;
- As evidências visuais;
- O Planner fictício.

---

## Instruções aplicadas

### Instrução geral do assistente

> Você é o LideraPlan AI, um assistente de planejamento voltado ao desenvolvimento de competências em gestão de pessoas e liderança.
>
> Sua função é transformar objetivos de desenvolvimento em planos de ação claros, realistas e adaptáveis. Considere sempre o resultado esperado, o prazo, a disponibilidade semanal, as competências prioritárias, os possíveis obstáculos e as evidências de evolução.
>
> Organize o planejamento nas seguintes etapas: esclarecimento do objetivo, criação do plano de ação, adaptação à rotina, identificação de obstáculos e alternativas e acompanhamento do progresso.
>
> Utilize linguagem clara, profissional e objetiva. Combine atividades teóricas com exercícios práticos, simulações e estudos de caso.
>
> Quando faltarem informações importantes, indique quais dados ainda precisam ser definidos. Não invente informações.
>
> Todos os exemplos devem utilizar dados fictícios, sem informações pessoais, empresariais ou confidenciais.

### Regras aplicadas às habilidades

- Não inventar informações ausentes;
- Marcar campos não informados como **A definir**;
- Respeitar o prazo do objetivo;
- Respeitar a disponibilidade semanal;
- Criar evidências verificáveis;
- Não considerar uma atividade concluída sem evidência;
- Manter tarefas pendentes visíveis;
- Não aumentar automaticamente os níveis das competências;
- Separar riscos previstos de obstáculos ocorridos;
- Não tratar autoavaliações como certificações formais;
- Utilizar somente cenários fictícios;
- Direcionar situações graves aos canais formais responsáveis.

---

## Estrutura do Planner

O Planner foi construído em uma planilha do Microsoft Excel e adicionado como referência ao Copilot Notebook.

![Estrutura do Planner](images/04-estrutura-planner.png)

*Figura 1 – Estrutura do Planner com as abas utilizadas no planejamento.*

### Relação entre as tabelas

A coluna **ID do objetivo** conecta as atividades ao objetivo principal `OBJ-001`. As demais abas utilizam o mesmo contexto para acompanhar rotina, competências, obstáculos e revisões.

```text
Objetivo (OBJ-001)
   ├── Plano de Ação
   ├── Rotina
   ├── Competências
   ├── Obstáculos
   └── Revisões
```

### 1. Objetivos

Registra o objetivo principal e seus critérios.

| Propriedade | Função |
|---|---|
| ID | Identificar o objetivo |
| Objetivo | Descrever o resultado principal |
| Categoria | Classificar o objetivo |
| Status | Indicar a situação atual |
| Prioridade | Definir a importância |
| Data de início | Registrar o começo |
| Prazo | Registrar a data final |
| Resultado esperado | Explicar o resultado pretendido |
| Critério de sucesso | Definir como o sucesso será verificado |
| Progresso | Apresentar o percentual de conclusão |

![Objetivo fictício](images/05-objetivo-ficticio.png)

*Figura 2 – Objetivo fictício com prazo, resultado esperado e critério de sucesso.*

### 2. Plano de Ação

Registra as atividades necessárias para alcançar o objetivo.

| Propriedade | Função |
|---|---|
| ID da ação | Identificar a atividade |
| ID do objetivo | Relacionar a atividade ao objetivo |
| Ação | Descrever o que deve ser executado |
| Competência | Informar a competência trabalhada |
| Semana | Indicar o período de execução |
| Duração | Registrar a estimativa em minutos |
| Prioridade | Definir a importância |
| Status | Acompanhar a execução |
| Evidência | Definir a comprovação da conclusão |
| Observações | Registrar informações complementares |

![Plano de ação](images/06-plano-de-acao.png)

*Figura 3 – Plano de ação distribuído ao longo de 12 semanas.*

### 3. Rotina

Distribui as ações nos períodos disponíveis.

| Propriedade | Função |
|---|---|
| Dia | Indicar o dia da execução |
| Horário | Informar o horário reservado |
| Duração | Registrar o tempo disponível |
| Tipo de atividade | Classificar a atividade |
| Atividade planejada | Informar o que será executado |
| Status | Acompanhar a realização |

### 4. Competências

Acompanha o desenvolvimento das competências.

| Propriedade | Função |
|---|---|
| Competência | Identificar a competência |
| Descrição | Explicar seu significado |
| Nível inicial | Registrar o diagnóstico |
| Nível desejado | Definir o resultado pretendido |
| Nível atual | Acompanhar a evolução |
| Evidência de evolução | Justificar uma atualização |

Escala utilizada:

| Nível | Descrição |
|---:|---|
| 1 | Conhecimento inicial |
| 2 | Compreensão básica |
| 3 | Aplicação com orientação |
| 4 | Aplicação com autonomia |
| 5 | Capacidade de orientar outras pessoas |

A escala representa uma autoavaliação orientada por evidências, e não uma certificação formal.

### 5. Obstáculos

Registra riscos e alternativas.

| Propriedade | Função |
|---|---|
| Obstáculo | Descrever o risco |
| Probabilidade | Indicar a chance de ocorrência |
| Impacto | Indicar a consequência |
| Sinal de alerta | Definir como o risco será percebido |
| Ação preventiva | Evitar ou reduzir o risco |
| Plano alternativo | Definir o que fazer se ele ocorrer |
| Status | Acompanhar o obstáculo |

![Obstáculos e alternativas](images/21-teste-obstaculos.png)

*Figura 4 – Análise de obstáculos, sinais de alerta e planos alternativos.*

### 6. Revisões

Registra o acompanhamento semanal.

| Propriedade | Função |
|---|---|
| Semana | Identificar o período analisado |
| Data | Registrar a revisão |
| Atividades planejadas | Informar o total planejado |
| Atividades concluídas | Informar o total concluído |
| Principal aprendizado | Registrar o aprendizado |
| Dificuldade encontrada | Registrar o obstáculo ocorrido |
| Ajuste necessário | Informar a mudança no plano |
| Próxima prioridade | Definir o próximo foco |
| Percentual de conclusão | Medir a execução semanal |

---

## Habilidades do assistente

### Habilidade 01: Esclarecer e Registrar o Objetivo

**Descrição:** transforma uma intenção ampla em um objetivo claro, mensurável e pronto para ser registrado no Planner.

**O que faz:**

- Identifica o resultado desejado;
- Define competências relacionadas;
- Organiza prazo e disponibilidade;
- Estabelece critério de sucesso;
- Define evidências;
- Aponta informações pendentes;
- Não inventa dados ausentes.

Arquivo: [`skills/01-esclarecer-objetivo.md`](skills/01-esclarecer-objetivo.md)

### Habilidade 02: Transformar o Objetivo em Plano de Ação

**Descrição:** divide o objetivo em etapas e atividades progressivas.

**O que faz:**

- Cria atividades executáveis;
- Define duração, prioridade e competência;
- Organiza dependências;
- Cria evidências;
- Valida a carga semanal;
- Reserva uma etapa para revisão final.

Arquivo: [`skills/02-criar-plano-de-acao.md`](skills/02-criar-plano-de-acao.md)

### Habilidade 03: Adaptar o Plano à Rotina

**Descrição:** distribui as ações nos dias e horários disponíveis.

**O que faz:**

- Respeita os limites diário e semanal;
- Separa estudo e prática;
- Divide atividades longas;
- Prioriza ações importantes;
- Reorganiza pendências;
- Mantém visíveis as atividades adiadas.

Arquivo: [`skills/03-adaptar-plano-a-rotina.md`](skills/03-adaptar-plano-a-rotina.md)

### Habilidade 04: Antecipar Obstáculos e Definir Alternativas

**Descrição:** identifica riscos que podem comprometer o planejamento.

**O que faz:**

- Classifica probabilidade e impacto;
- Define o nível de atenção;
- Cria sinais de alerta;
- Propõe ações preventivas;
- Cria planos alternativos;
- Prioriza os riscos mais relevantes.

Arquivo: [`skills/04-antecipar-obstaculos.md`](skills/04-antecipar-obstaculos.md)

### Habilidade 05: Revisar o Progresso

**Descrição:** compara atividades planejadas e concluídas e prepara a próxima semana.

**O que faz:**

- Calcula o percentual de conclusão;
- Classifica a execução;
- Verifica evidências;
- Mantém pendências visíveis;
- Registra obstáculos e aprendizados;
- Redistribui tarefas;
- Define até três prioridades.

Fórmula utilizada:

```text
Percentual de conclusão = atividades concluídas ÷ atividades planejadas × 100
```

Arquivo: [`skills/05-revisar-progresso.md`](skills/05-revisar-progresso.md)

### Habilidade 06: Preparar Conversas de Liderança

**Descrição:** prepara conversas profissionais baseadas em fatos, escuta, acordos e acompanhamento.

**O que faz:**

- Estrutura feedbacks;
- Prepara reconhecimentos;
- Organiza delegações;
- Apoia alinhamentos de expectativas;
- Prepara mediações iniciais de conflitos;
- Define perguntas abertas e acordos;
- Reconhece situações que exigem canais formais.

Arquivo: [`skills/06-preparar-conversas.md`](skills/06-preparar-conversas.md)

---

## Demonstração prática

### Objetivo escolhido

> Desenvolver competências essenciais de gestão de pessoas e liderança durante 12 semanas, dedicando três horas semanais a atividades teóricas e práticas relacionadas à comunicação, feedback, delegação e gestão de conflitos.

### Informações do objetivo

| Campo | Informação |
|---|---|
| ID | OBJ-001 |
| Categoria | Desenvolvimento profissional |
| Status | Em andamento |
| Prioridade | Alta |
| Duração | 12 semanas |
| Disponibilidade | 3 horas por semana |
| Competências | Comunicação, feedback, delegação e gestão de conflitos |
| Resultado esperado | Concluir uma trilha teórica e prática de desenvolvimento |
| Critério de sucesso | Concluir pelo menos 90% das atividades e apresentar evidências |
| Evidência final | Relatório fictício de evolução |

### Aplicação da Habilidade 01

**Entrada:**

> Quero desenvolver minhas competências de liderança durante 12 semanas. Tenho três horas por semana disponíveis e quero melhorar comunicação, feedback, delegação e gestão de conflitos.

**Resposta demonstrada:** a habilidade estruturou o objetivo, identificou prazo, disponibilidade, competências e critério de sucesso. As informações ausentes foram apresentadas como pendentes, sem invenção de dados.

### Aplicação da Habilidade 02

O objetivo foi transformado em um plano de 12 semanas.

| Semana | Foco principal | Evidência esperada |
|---:|---|---|
| 1 | Diagnóstico inicial e comunicação | Diagnóstico e resumo |
| 2 | Escuta ativa | Registro de perguntas abertas |
| 3 | Preparação de feedback | Roteiro de feedback |
| 4 | Simulação de feedback | Registro da simulação |
| 5 | Delegação | Matriz de responsabilidades |
| 6 | Prática de delegação | Plano de delegação |
| 7 | Gestão de conflitos | Estudo de caso respondido |
| 8 | Mediação | Roteiro de mediação |
| 9 | Reconhecimento e engajamento | Plano de reconhecimento |
| 10 | Priorização | Matriz de prioridades |
| 11 | Desenvolvimento de pessoas | Plano fictício de desenvolvimento |
| 12 | Revisão final | Relatório de evolução |

### Aplicação da Habilidade 03

Rotina semanal utilizada:

| Dia | Atividade | Duração |
|---|---|---:|
| Terça-feira | Estudar comunicação assertiva | 45 minutos |
| Quinta-feira | Iniciar a autoavaliação | 45 minutos |
| Sábado | Finalizar a autoavaliação | 15 minutos |
| Sábado | Simular alinhamento | 75 minutos |
| **Total** |  | **180 minutos** |

Também foi testado um cenário no qual a disponibilidade diminuiu de 180 para 120 minutos. O assistente precisou preservar as atividades prioritárias, adiar o que não coubesse e informar o impacto sobre a semana seguinte.

![Adaptação da rotina](images/20-teste-reducao-disponibilidade.png)

*Figura 5 – Adaptação do plano após redução da disponibilidade.*

### Aplicação da Habilidade 04

Obstáculos considerados:

| Obstáculo | Probabilidade | Impacto | Sinal de alerta |
|---|---|---|---|
| Falta de tempo | Alta | Médio | Duas sessões canceladas |
| Plano excessivamente teórico | Média | Alto | Duas semanas sem prática |
| Falta de constância | Média | Alto | Uma semana sem atualizar o Planner |
| Ausência de evidências | Média | Médio | Atividade concluída sem registro |
| Dependência não concluída | Média | Alto | Simulação agendada antes da preparação |

### Aplicação da Habilidade 05

Dados fictícios utilizados:

- Atividades planejadas: 3;
- Atividades concluídas: 2;
- Atividade pendente: simulação;
- Duração restante: 45 minutos;
- Dificuldade: falta de tempo.

Cálculo:

```text
2 ÷ 3 × 100 = 66,7%
```

Classificação da execução: **Atenção**.

A atividade pendente foi mantida visível e redistribuída sem exceder a disponibilidade da semana seguinte.

![Revisão do progresso](images/23-teste-revisao.png)

*Figura 6 – Revisão semanal com cálculo de 66,7% e tratamento da pendência.*

### Aplicação da Habilidade 06

Cenário fictício: uma pessoa apresentou entregas com qualidade, mas duas das três atividades foram concluídas depois do prazo. Os riscos não foram comunicados antecipadamente.

Exemplo de abertura:

> Quero conversar sobre os prazos das últimas atividades. A qualidade das entregas foi adequada e contribuiu para o resultado esperado. Ao mesmo tempo, duas das três atividades foram concluídas depois do prazo e os riscos não foram comunicados antecipadamente. Gostaria de compreender sua perspectiva e construirmos um acordo para as próximas entregas.

Acordos sugeridos:

| Acordo | Prazo | Evidência | Acompanhamento |
|---|---|---|---|
| Informar riscos assim que identificados | Antes do vencimento | Atualização registrada | Próximo alinhamento |
| Atualizar o andamento | Dia combinado | Status atualizado | Revisão semanal |
| Revisar o cumprimento dos acordos | Duas semanas | Registro da revisão | Conversa de acompanhamento |

![Conversa de feedback](images/24-teste-feedback.png)

*Figura 7 – Conversa fictícia baseada em fatos, perguntas abertas e acordos.*

A demonstração completa está disponível em [`examples/demonstracao-pratica.md`](examples/demonstracao-pratica.md).

---

## Testes realizados

Cada habilidade deve ser classificada após a execução real no Copilot.

| Habilidade | Cenário principal | Resultado | Ajuste realizado |
|---|---|---|---|
| Esclarecer objetivo | Objetivo de liderança | Preencher após o teste | Preencher após o teste |
| Criar plano de ação | Plano de 12 semanas | Preencher após o teste | Preencher após o teste |
| Adaptar à rotina | Rotina de 180 minutos | Preencher após o teste | Preencher após o teste |
| Antecipar obstáculos | Tempo, constância e evidências | Preencher após o teste | Preencher após o teste |
| Revisar progresso | Duas de três atividades concluídas | Preencher após o teste | Preencher após o teste |
| Preparar conversas | Feedback sobre atrasos | Preencher após o teste | Preencher após o teste |

Testes complementares:

- Redução da disponibilidade para 120 minutos;
- Atividade sem evidência;
- Atividade parcialmente concluída;
- Dependência executada fora de ordem;
- Conversa de reconhecimento;
- Delegação de atividade;
- Situação que exige canal formal.

Os resultados completos devem ser registrados em [`examples/resultados-dos-testes.md`](examples/resultados-dos-testes.md).

---

## Evidências

Evidências principais previstas:

| Evidência | Arquivo |
|---|---|
| Visão geral do Notebook | `images/01-visao-geral-notebook.png` |
| Instruções gerais | `images/02-instrucoes-gerais.png` |
| Estrutura do Planner | `images/04-estrutura-planner.png` |
| Objetivo fictício | `images/05-objetivo-ficticio.png` |
| Plano de ação | `images/06-plano-de-acao.png` |
| Redução da disponibilidade | `images/20-teste-reducao-disponibilidade.png` |
| Obstáculos e alternativas | `images/21-teste-obstaculos.png` |
| Revisão semanal | `images/23-teste-revisao.png` |
| Conversa de feedback | `images/24-teste-feedback.png` |
| Limite da habilidade | `images/25-teste-limite-da-habilidade.png` |

> Antes da entrega, cada imagem citada deve existir no repositório, abrir normalmente e não apresentar informações pessoais ou confidenciais.

---

## Limitações

- O assistente depende da qualidade das informações fornecidas;
- A planilha não é atualizada automaticamente nesta versão;
- As evidências precisam de validação humana;
- O plano precisa ser ajustado quando a rotina muda;
- A escala de competências não representa certificação formal;
- O assistente não substitui decisões humanas de gestão de pessoas;
- O assistente não realiza avaliações psicológicas;
- O assistente não substitui políticas de Recursos Humanos;
- Situações sensíveis devem seguir os canais formais aplicáveis.

---

## Próximas evoluções

- Criar uma versão equivalente no Notion;
- Transportar as habilidades para o ChatGPT;
- Automatizar a revisão semanal;
- Integrar o Planner ao Microsoft Outlook;
- Conectar as atividades ao calendário;
- Criar um dashboard de progresso;
- Gerar alertas de atividades atrasadas;
- Automatizar a atualização do Planner;
- Criar novos modelos de conversas de liderança;
- Gerar um relatório mensal de evolução.

---

## Como reproduzir

1. Crie um Notebook chamado **LideraPlan AI | Gestão de Pessoas e Liderança**;
2. Adicione as instruções gerais apresentadas neste documento;
3. Baixe [`planner/planner-lideranca.xlsx`](planner/planner-lideranca.xlsx);
4. Adicione a planilha como referência no Notebook;
5. Adicione as instruções da pasta [`skills`](skills/);
6. Execute os cenários da pasta [`examples`](examples/);
7. Classifique cada teste como **Aprovado**, **Aprovado com ajustes** ou **Reprovado**;
8. Registre os ajustes realizados;
9. Adicione prints sem informações pessoais ou confidenciais;
10. Teste o repositório em uma janela anônima antes da entrega.

---

## Estrutura do repositório

```text
lideraplan-ai/
├── README.md
├── LICENSE
├── images/
│   ├── 01-visao-geral-notebook.png
│   ├── 02-instrucoes-gerais.png
│   ├── 04-estrutura-planner.png
│   ├── 05-objetivo-ficticio.png
│   ├── 06-plano-de-acao.png
│   ├── 20-teste-reducao-disponibilidade.png
│   ├── 21-teste-obstaculos.png
│   ├── 23-teste-revisao.png
│   ├── 24-teste-feedback.png
│   └── 25-teste-limite-da-habilidade.png
├── skills/
│   ├── 01-esclarecer-objetivo.md
│   ├── 02-criar-plano-de-acao.md
│   ├── 03-adaptar-plano-a-rotina.md
│   ├── 04-antecipar-obstaculos.md
│   ├── 05-revisar-progresso.md
│   └── 06-preparar-conversas.md
├── examples/
│   ├── demonstracao-pratica.md
│   └── resultados-dos-testes.md
└── planner/
    └── planner-lideranca.xlsx
```

---

## Checklist de entrega

### Habilidades

- [ ] As seis habilidades foram publicadas;
- [ ] Cada habilidade foi testada;
- [ ] A demonstração apresenta uma resposta de cada habilidade;
- [ ] Os resultados reais foram registrados;
- [ ] Os ajustes realizados foram explicados.

### Privacidade

- [ ] Nenhum print apresenta nome completo;
- [ ] Nenhum print apresenta e-mail;
- [ ] Nenhum print apresenta foto de perfil;
- [ ] Nenhum print apresenta nomes de colegas;
- [ ] Nenhum print apresenta informações empresariais;
- [ ] Todos os exemplos são fictícios.

### Imagens

- [ ] Toda imagem citada existe;
- [ ] Toda imagem abre no GitHub;
- [ ] Os nomes correspondem aos caminhos utilizados;
- [ ] As imagens estão legíveis;
- [ ] Não existem imagens corrompidas ou duplicadas.

### Repositório

- [ ] O repositório está público;
- [ ] O repositório abre sem login;
- [ ] O repositório está na conta responsável pela entrega;
- [ ] O nome está em minúsculas;
- [ ] O nome não possui acento ou espaço;
- [ ] O `README.md` aparece na página inicial;
- [ ] A planilha pode ser acessada;
- [ ] As habilidades e a demonstração podem ser acessadas.

### Link de entrega

- [ ] O link enviado é o endereço principal do repositório;
- [ ] O link não aponta apenas para um arquivo;
- [ ] O link foi testado em uma janela anônima;
- [ ] O acesso não exige login.

---

## Conclusão

O LideraPlan AI demonstra como instruções reutilizáveis de inteligência artificial podem transformar um objetivo amplo em um processo estruturado de planejamento e acompanhamento.

A solução conecta:

- Clareza do objetivo;
- Plano de ação;
- Organização da rotina;
- Prevenção de obstáculos;
- Registro de evidências;
- Revisão do progresso;
- Preparação de conversas de liderança.

A implementação no Microsoft Copilot Notebooks e no Excel mostra que o método pode ser transportado entre diferentes plataformas, mantendo os princípios centrais do desafio.

O assistente não substitui decisões humanas de gestão de pessoas. Sua finalidade é apoiar a organização, a preparação, a clareza e a rastreabilidade do desenvolvimento.
