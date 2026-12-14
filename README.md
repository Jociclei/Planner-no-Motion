# 🧠 Planner Inteligente com IA

### Assistente de Planejamento e Organização de Objetivos

## 📌 Sobre o Projeto

O Planner Inteligente com IA é um assistente desenvolvido para ajudar pessoas a transformar objetivos em planos de ação organizados, adaptados à rotina e acompanhados continuamente.

O projeto foi desenvolvido como Projeto Final da trilha DIO, utilizando o Notion e o ChatGPT como ferramentas de organização e inteligência artificial.

O assistente utiliza instruções reutilizáveis (habilidades) para orientar cada etapa do planejamento, reduzindo a necessidade de repetir comandos a cada interação.

## 🎯 Objetivo do Estudo de Caso

Organizar um plano de estudos para conquistar a certificação AWS Certified Cloud Practitioner.

O estudo de caso demonstra como o assistente pode:

- Organizar os conteúdos necessários para os estudos.
- Transformar o objetivo em tarefas menores.
- Criar uma rotina de aprendizagem.
- Identificar possíveis dificuldades.
- Sugerir alternativas para superar obstáculos.
- Acompanhar o progresso por meio de revisões.

**Observação:** O objetivo é demonstrar o planejamento estruturado, não necessariamente concluir a preparação ou realizar o exame.

## 💡 Problema que o Assistente Resolve

Muitas pessoas possuem objetivos, mas encontram dificuldades para transformá-los em ações concretas.

Entre os principais problemas estão:

- Falta de organização.
- Ausência de prioridades.
- Dificuldade para manter uma rotina.
- Falta de acompanhamento.
- Dificuldade para identificar obstáculos e alternativas.

O Planner Inteligente com IA busca resolver esses problemas por meio de um método estruturado e reutilizável.

## ⭐ Diferencial do Projeto

O diferencial está na combinação de duas ferramentas:

- **Notion:** utilizado para organizar objetivos, tarefas, rotinas, obstáculos e acompanhamento.
- **ChatGPT:** utilizado para interpretar objetivos, elaborar planos, adaptar rotinas e revisar resultados por meio de habilidades reutilizáveis.

A proposta é permitir que o mesmo método seja utilizado em diferentes contextos, como estudos, carreira e negócios.

## 🛠️ Ferramentas Utilizadas

| Ferramenta | Finalidade |
|---|---|
| Notion | Construção do Planner e bases de dados |
| ChatGPT | Assistente de planejamento com IA |
| GitHub | Armazenamento e documentação do projeto |
| Markdown | Formatação da documentação |

## 🗂️ Estrutura do Planner

O Planner é composto por cinco bases de dados principais.

### 1. BD – Objetivos

Responsável por registrar os objetivos que serão trabalhados pelo assistente.

**Propriedades:**

| Propriedade | Tipo |
|---|---|
| Objetivo | Title |
| Categoria | Select |
| Descrição | Text |
| Data de início | Date |
| Prazo final | Date |
| Status | Status |
| Prioridade | Select |
| Progresso | Number |

**Exemplo:** Conquistar a certificação AWS Cloud Practitioner.

### 2. BD – Plano de Ação

Responsável por dividir os objetivos em tarefas menores e organizadas.

**Propriedades:**

| Propriedade | Tipo |
|---|---|
| Tarefa | Title |
| Objetivo relacionado | Relation |
| Área de estudo | Select |
| Data de início | Date |
| Prazo | Date |
| Status | Status |
| Prioridade | Select |
| Observações | Text |

**Exemplos de tarefas:**
- Estudar computação em nuvem.
- Conhecer os principais serviços AWS.
- Estudar segurança e responsabilidade compartilhada.
- Revisar conceitos de cobrança e custos.
- Resolver questões simuladas.

### 3. BD – Rotina

Responsável por organizar as atividades dentro da disponibilidade de tempo.

**Propriedades:**

| Propriedade | Tipo |
|---|---|
| Atividade | Title |
| Objetivo relacionado | Relation |
| Dia da semana | Select |
| Horário | Text |
| Duração | Number |
| Tipo de atividade | Select |
| Concluído | Checkbox |

**Exemplo de rotina:**

| Dia | Atividade | Duração |
|---|---|---|
| Segunda | Estudar AWS | 60 minutos |
| Quarta | Revisar conteúdos | 45 minutos |
| Sexta | Resolver questões | 60 minutos |
| Sábado | Revisão geral | 90 minutos |

### 4. BD – Obstáculos

Responsável por registrar dificuldades e possíveis soluções.

**Propriedades:**

| Propriedade | Tipo |
|---|---|
| Obstáculo | Title |
| Objetivo relacionado | Relation |
| Categoria | Select |
| Impacto | Select |
| Possível solução | Text |
| Status | Status |

**Exemplos:**

| Obstáculo | Alternativa |
|---|---|
| Falta de tempo | Reorganizar a rotina |
| Dificuldade de compreensão | Revisar conceitos |
| Esquecimento dos conteúdos | Criar revisões periódicas |
| Dificuldade nas questões | Reforçar os assuntos com menor aproveitamento |

### 5. BD – Acompanhamento

Responsável por registrar o progresso e as revisões periódicas.

**Propriedades:**

| Propriedade | Tipo |
|---|---|
| Revisão | Title |
| Objetivo relacionado | Relation |
| Data da revisão | Date |
| Tarefas concluídas | Number |
| Dificuldades encontradas | Text |
| Próximas ações | Text |
| Avaliação | Select |

## 🔗 Relacionamento entre as Bases de Dados

A base de Objetivos funciona como referência principal.

As outras quatro bases são relacionadas a ela por meio da propriedade Relation do Notion.

```text
                 OBJETIVOS
                     |
          +----------+----------+
          |          |          |
          v          v          v
     PLANO DE     ROTINA    OBSTÁCULOS
       AÇÃO
                     |
                     |
              ACOMPANHAMENTO
```

Essa estrutura permite manter as informações organizadas e vinculadas ao objetivo correspondente.

## ☁️ Conteúdos do Estudo de Caso AWS

O planejamento utiliza as seguintes áreas de conhecimento:

- Computação em nuvem.
- Principais serviços AWS.
- Redes e conectividade.
- Segurança e identidade.
- Armazenamento.
- Banco de dados.
- Monitoramento.
- Custos e faturamento.
- AWS Well-Architected Framework.

## 🤖 Habilidades do Assistente

O assistente será composto por cinco habilidades principais:

| Habilidade | Função |
|---|---|
| 01 – Esclarecer objetivo | Identificar e registrar o objetivo |
| 02 – Criar plano de ação | Transformar o objetivo em tarefas |
| 03 – Adaptar rotina | Organizar atividades conforme a disponibilidade |
| 04 – Antecipar obstáculos | Identificar dificuldades e propor alternativas |
| 05 – Revisar progresso | Avaliar resultados e planejar próximos passos |

As instruções detalhadas e os testes de cada habilidade serão documentados nas próximas etapas do projeto.

## 🧪 Demonstração Prática

**Objetivo utilizado:** Organizar os estudos para conquistar a certificação AWS Cloud Practitioner.

**Exemplo de transformação do objetivo:**

Objetivo geral: preparar-se para a certificação AWS Cloud Practitioner.

Plano de ação:

1. Organizar os conteúdos necessários.
2. Estudar os conceitos de computação em nuvem.
3. Conhecer os principais serviços AWS.
4. Estudar segurança e custos.
5. Realizar revisões periódicas.
6. Resolver questões de prática.

O assistente deverá utilizar as habilidades para transformar essas informações em um planejamento organizado, adaptado à rotina e acompanhado periodicamente.

## 📸 Evidências do Projeto

As evidências serão adicionadas após a construção e os testes no Notion e no ChatGPT.

Imagens previstas:

- Página principal do Planner.
- Base de dados de Objetivos.
- Base de dados do Plano de Ação.
- Base de dados da Rotina.
- Base de dados de Obstáculos.
- Base de dados de Acompanhamento.
- Habilidades criadas.
- Demonstrações das habilidades em funcionamento.

## 🚀 Resultados Esperados

Ao finalizar o projeto, espera-se ter um assistente capaz de:

- Interpretar diferentes objetivos.
- Criar planos de ação estruturados.
- Organizar atividades e rotinas.
- Identificar obstáculos.
- Sugerir alternativas.
- Avaliar o progresso.
- Reutilizar o mesmo método em diferentes objetivos.

## 👨‍💻 Projeto Final – DIO

**Trilha:** Projeto de Assistente de Planejamento com IA.

**Ferramentas principais:** Notion e ChatGPT.

**Repositório:** Planner Inteligente com IA.

---

*Projeto desenvolvido para fins educacionais e demonstração prática de planejamento com inteligência artificial.*
