## 💼 Case de Trabalho da Aula 2: Resgate e Estratégia do Produto Legado

Este case prático visa colocar os alunos no papel de **Product Managers (PMs)** para realizar uma **reorientação estratégica e ágil** em um produto corporativo estagnado, praticando os conceitos de Visão, OKRs e Priorização por Valor.

---

### Produto Legado: "SIGE - Sistema Integrado de Gestão de Eventos"

O **SIGE** é um sistema interno, desenvolvido há 8 anos, usado pela área de **Recursos Humanos (RH)** e **Marketing** para gerenciar a organização, inscrições e logística de todos os eventos corporativos (treinamentos, workshops, conferências internas e externas).

---

### 1. 🌍 Contexto Atual e Problemas

O SIGE é funcional, mas **estagnado**. Embora seja a única ferramenta oficial, ele é amplamente criticado internamente.

* **Público-Alvo:** Colaboradores (para inscrições), RH/Treinamento (para gerenciar eventos internos) e Marketing (para gerenciar grandes conferências externas).
* **Problema Principal:** O sistema foi construído pensando nas **regras internas** (fluxos de aprovação e relatórios de conformidade) e **não na experiência do usuário**.
* **Consequências:**
    * **Baixa Adoção:** Muitas áreas voltaram a usar planilhas e e-mails para organizar eventos menores.
    * **Experiência Frustrante:** O processo de inscrição para o colaborador exige 5 telas e cliques desnecessários.
    * **Inovação Zero:** O último *release* de impacto foi há 3 anos.

#### Visão e Missão Oficiais (Legado - Foco no Controle)

| Elemento | Definição Oficial Legado |
| :--- | :--- |
| **Visão** | "Ser o sistema central e obrigatório para registrar todos os gastos e horas dedicadas aos eventos corporativos, garantindo a conformidade legal." |
| **Missão** | "Garantir que os gestores tenham relatórios de *compliance* precisos e detalhados sobre a alocação de recursos em eventos." |

---

### 2. 📝 Backlog Burocrático (Amostra de 7 Itens)

Esta é a lista atual de itens de maior prioridade (definida por influência política de algumas áreas):

| ID | Item do Backlog (Prioridade Alta) | Requerente | Justificativa Legado |
| :--- | :--- | :--- | :--- |
| **B-101** | Criar um campo obrigatório para o número da O.C. (Ordem de Compra) na tela de planejamento do evento. | *Controladoria* | "Precisamos garantir que todo gasto no planejamento esteja vinculado a uma O.C. aprovada antes da inscrição." |
| **B-102** | Desenvolver um novo relatório exportável em XML para auditoria externa. | *Jurídico* | "O atual relatório CSV é insuficiente para nossa nova auditoria. É uma exigência de conformidade." |
| **B-103** | Adicionar um pop-up de 'Lembrete de Normas' para o usuário após a inscrição. | *RH/Regulamentação* | "Os colaboradores continuam esquecendo de ler as regras de conduta para eventos externos." |
| **B-104** | Aumentar o limite de caracteres do campo "Descrição do Treinamento" de 150 para 500. | *Treinamento* | "O catálogo está muito limitado. É impossível descrever o conteúdo completo do treinamento." |
| **B-105** | Refatorar todo o código backend da funcionalidade de registro de participantes. | *TI/Sustentação* | "O código está obsoleto e difícil de manter. Não é uma feature, mas precisa ser feito logo." |
| **B-106** | Adicionar um filtro de 'Regional Geográfica' na busca de eventos para o colaborador. | *RH/Regional* | "Recebemos solicitações de regionais para filtrar apenas eventos locais. É uma melhoria de usabilidade." |
| **B-107** | Implementar integração com o sistema de crachás legados via API SOAP. | *Segurança Predial* | "Precisamos sincronizar a lista de eventos com o controle de acesso físico, e este é o único método que a Segurança tem." |

---

## 🧑‍💻 Tarefas Práticas para os Grupos PM (Aula 2)

Seu grupo é a nova equipe de Product Management e recebeu o desafio de **resgatar e inovar o SIGE** para que ele volte a ser uma ferramenta de valor e não apenas um *software de controle*.

### Etapa 1: Redefinição Estratégica (Foco no Valor)

**Ação:** Defina a nova estratégia do SIGE, focada na **Experiência do Colaborador (UX)** e na **Modernização** para impulsionar a adoção.

1.  **Nova Visão de Produto:** Crie uma Visão aspiracional e focada no valor para o colaborador.
2.  **Nova Missão de Produto:** Crie uma Missão que justifique a existência do SIGE com foco na facilitação da gestão de eventos.

### Etapa 2: OKRs de Resgate e Inovação

**Ação:** Escolha um objetivo ambicioso focado em **reverter a baixa adoção** ou **melhorar drasticamente a experiência**.

1.  **Objetivo (O):** Defina 1 objetivo que guiará o time nos próximos 3 meses (ex: "Tornar a inscrição em eventos a mais rápida e intuitiva da empresa.").
2.  **Key Results (KRs):** Defina **3 resultados-chave mensuráveis** para o objetivo acima.

### Etapa 3: Saneamento do Backlog (Priorização Ágil)

**Ação:** Usando sua nova Estratégia e OKRs como filtro, analise os 7 itens do Backlog Burocrático (B-101 a B-107).

1.  **Classificação e Justificativa:** Para cada item, decida e justifique:
    * **Prioridade Alta:** Contribui diretamente para o nosso novo OKR.
    * **Manter/Aperfeiçoar:** É importante para o negócio, mas não urgente para a inovação. Entrará no Roadmap futuro.
    * **Excluir/Adiamento (Ousadia do PM):** Não agrega valor ao cliente e não suporta nosso OKR de resgate.

2.  **Reescrita de Valor:** Escolha **2 itens** que foram classificados como **Prioridade Alta** ou **Manter/Aperfeiçoar** e **reescreva-os**. Transforme a linguagem burocrática em uma **História de Usuário** ou uma **Feature de Alto Valor** que reflita a nova visão.

---

### Apresentação e Debate (Entrega Final da Atividade)

Cada grupo deve apresentar (tempo limitado):

* A **Nova Visão** e **Missão** do SIGE.
* Os **OKRs de Inovação** definidos.
* A escolha de **Exclusão/Adiamento** mais controversa, defendendo o porquê essa decisão foi necessária para focar no valor.
* Os **2 Itens Reescrítos** em linguagem de valor.