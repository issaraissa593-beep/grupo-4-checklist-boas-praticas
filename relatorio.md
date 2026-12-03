# Grupo 4 — Checklist de Boas Práticas

## Mascote: Cãotrolador

![Mascote Cãotrolador](mascote.png)

**Descrição:** O Cãotrolador é o mascote do Grupo 4. Um cão pastor responsável por fiscalizar as boas práticas, identificar não conformidades e lembrar que qualidade não é brincadeira!

# Etapa P — Planejar (PDCA)

## 1. Identificação do problema

Atualmente, a cooperativa utiliza checklists em papel para avaliar as boas práticas dos produtores de leite. Após a avaliação, os dados são digitados em planilhas, podendo levar aproximadamente uma semana para serem atualizados.

Esse processo apresenta alguns problemas, como perda de documentos, demora na divulgação dos resultados e dificuldade para acompanhar o histórico dos produtores.

Além disso, muitos produtores só descobrem que foram reprovados ou perderam parte da bonificação quando recebem o pagamento.

Diante disso, o grupo propõe um sistema digital de checklist que permita registrar as avaliações, calcular os resultados e apresentar orientações para corrigir as não conformidades.

## 2. Análise de Ishikawa

O diagrama apresenta as possíveis causas do problema identificado na cooperativa.

![Diagrama de Ishikawa](Ishikawa.png)

**Observação:** as causas apresentadas são hipóteses iniciais do grupo e precisam ser validadas com a cooperativa.

## 3. Análise SWOT

| FORÇAS | FRAQUEZAS |
|---|---|
| A cooperativa já possui um checklist com 35 requisitos. | Utilização de formulários em papel. |
| Os requisitos estão divididos em quatro pilares. | Demora na transferência dos dados para planilhas. |
| A cooperativa já possui critérios definidos para pontuação e classificação dos produtores. | Risco de perda de documentos. |
| Os técnicos conhecem o processo de avaliação. | Dificuldade para consultar o histórico. |

| OPORTUNIDADES  | AMEAÇAS |
|---|---|
| Digitalizar o processo de avaliação. | Falta de internet em algumas propriedades. |
| Automatizar cálculos e classificações. | Resistência dos usuários à mudança. |
| Oferecer orientações para corrigir falhas. | Informações preenchidas incorretamente. |
| Criar indicadores para ajudar a gestão. | Riscos relacionados à segurança e privacidade dos dados. |

## 4. Requisitos funcionais — O que o sistema deve fazer?

1. Cadastrar produtores, com nome, propriedade, cidade e estado.
2. Cadastrar os técnicos responsáveis pelas avaliações.
3. Exibir os 35 requisitos divididos nos quatro pilares.
4. Permitir que o técnico registre cada requisito como conforme ou não conforme.
5. Identificar os requisitos obrigatórios que não foram atendidos.
6. Calcular automaticamente a pontuação dos requisitos pontuáveis.
7. Classificar o produtor como Ouro, Padrão ou Reprovado, conforme as regras da cooperativa.
8. Informar imediatamente quando um produtor for reprovado.
9. Mostrar quais requisitos não foram atendidos.
10. Disponibilizar orientações para corrigir as não conformidades.
11. Permitir consultar o histórico de avaliações dos produtores.
12. Gerar relatórios com os resultados das avaliações.
13. Apresentar indicadores sobre aprovações, reprovações e falhas frequentes.
14. Consultar a bonificação correspondente à classificação do produtor.
15. Identificar avaliações incompletas ou pendentes.

## 5. Requisitos não funcionais

- **Facilidade de uso:** o sistema deve ter uma interface simples e intuitiva.
- **Segurança:** os dados devem ser protegidos contra acessos não autorizados.
- **Privacidade:** as informações dos produtores devem ser utilizadas de forma adequada, respeitando a LGPD.
- **Confiabilidade:** os cálculos e resultados devem ser apresentados corretamente.
- **Integridade:** os registros não devem ser perdidos ou alterados indevidamente.
- **Rastreabilidade:** deve ser possível identificar quem realizou cada avaliação e quando ela aconteceu.

## 6. Regras de negócio a confirmar com a cooperativa

- A reprovação acontece quando qualquer requisito obrigatório não é atendido?
- Qual é a pontuação mínima para as classificações Ouro e Padrão?
- Quais são os valores de bonificação por litro para cada classificação?
- Os pontos são concedidos quando os requisitos pontuáveis são atendidos?

Essas regras precisam ser confirmadas com a cooperativa para garantir que o sistema apresente resultados corretos.

## D — Do (Modelagem da Solução)

Nesta etapa é apresentada a modelagem comportamental e estrutural do **Sistema de Checklist de Boas Práticas** por meio da Linguagem de Modelagem Unificada (**UML**), detalhando os perfis de usuários, as funcionalidades essenciais e a estrutura de dados que sustenta a operação offline em campo e a rastreabilidade das avaliações.

### 1. Diagrama de Casos de Uso (diagramas/diagrama_casos_de_uso.png)

O Diagrama de Casos de Uso delimita as fronteiras da aplicação, os três atores externos e as oito funcionalidades principais do sistema.

#### 1.1 Atores do Sistema
* **Técnico de Campo:** responsável por conduzir as visitas nas propriedades rurais, iniciando a avaliação, preenchendo os 35 itens do checklist (inclusive sem conexão com a internet) e sincronizando os registros com o servidor.
* **Produtor Rural:** titular da propriedade avaliada; consulta o histórico de visitas, verifica sua classificação e visualiza orientações corretivas para eventuais não conformidades.
* **Gestor da Cooperativa:** administra os requisitos, pesos e itens obrigatórios do checklist, acompanha o histórico geral das avaliações e exporta os dados para bonificação e análise no Power BI.

#### 1.2 Especificação dos Casos de Uso

| Código | Caso de Uso | Ator(es) | Descrição Funcional |
| :--- | :--- | :--- | :--- |
| **UC01** | Iniciar Avaliação na Propriedade | Técnico de Campo | Abre uma nova avaliação identificando o cooperado e a propriedade rural a ser vistoriada. |
| **UC02** | Preencher 35 Itens do Checklist (Offline) | Técnico de Campo | Registra conformidade, observações e evidências dos 35 requisitos sem depender de internet, salvando localmente. |
| **UC03** | Calcular Pontuação e Classificação | Sistema (`«include»`) | Soma os pesos dos itens conformes e classifica a propriedade (**Ouro**, **Padrão** ou **Reprovado**) conforme as regras da cooperativa. |
| **UC04** | Exibir Orientações Corretivas na Hora | Produtor Rural / Técnico (`«extend»`) | Apresenta recomendações práticas de ajuste sempre que uma não conformidade é registrada durante a visita. |
| **UC05** | Sincronizar Avaliações com Servidor | Técnico de Campo | Envia as avaliações armazenadas localmente para a base central assim que o dispositivo recupera o acesso à internet. |
| **UC06** | Consultar Histórico e Resultado da Visita | Produtor Rural / Gestor | Permite visualizar avaliações anteriores, notas obtidas e a evolução da propriedade ao longo do tempo. |
| **UC07** | Gerenciar Requisitos e Itens Obrigatórios | Gestor da Cooperativa | Permite cadastrar e atualizar critérios, pesos, orientações técnicas e itens eliminatórios do checklist. |
| **UC08** | Exportar Dados para Pagamento e Power BI | Gestor da Cooperativa | Consolida e exporta os resultados das avaliações para cálculo de bonificação por litro e painéis gerenciais no Power BI. |

#### 1.3 Relacionamentos UML
* **Inclusão (`«include»`):** `UC02` inclui obrigatoriamente `UC03`, garantindo que toda avaliação finalizada execute automaticamente o cálculo da pontuação e a definição da classificação.
* **Extensão (`«extend»`):** `UC04` estende `UC02`, sendo acionado condicionalmente apenas quando alguma não conformidade é identificada durante o preenchimento.

---

### 2. Diagrama de Classes (diagramas/diagrama_classes_avaliacao_rural.png)

O Diagrama de Classes define a arquitetura estática de dados do sistema, especificando entidades, atributos, métodos, multiplicidades e regras de negócio.

#### 2.1 Estrutura das Classes
* **`Produtor` e `Propriedade`:** armazenam os dados cadastrais do cooperado (`idProdutor`, `nome`, `cpfCnpj`, `telefone`) e de suas unidades produtivas (`idPropriedade`, `nomeFazenda`, `municipio`, `latitude`, `longitude`). Um produtor pode possuir uma ou mais propriedades (`1` para `1..*`), avaliadas de forma independente.
* **`Tecnico`:** identifica o profissional responsável pela vistoria (`idTecnico`, `nome`, `registroProfissional`) e executa o método `sincronizarDados()` para transmitir as avaliações offline.
* **`Avaliacao`:** classe central que consolida os registros da visita (`idAvaliacao`, `dataVisita`, `pontuacaoTotal`, `classificacao`, `sincronizado`). Seus métodos calculam a nota (`calcularNota()`), determinam o nível (`definirClassificacao()`) e compilam as ações corretivas (`gerarPlanoAcao()`).
* **`ItemAvaliado` e `RequisitoChecklist`:** cada avaliação é formada por uma composição obrigatória de 35 itens (`1` para `35`). Cada resposta registrada (`conforme`, `observacao`, `fotoEvidencia`) referencia um requisito oficial do catálogo (`numeroItem`, `categoria`, `descricao`, `peso`, `obrigatorio`, `orientacaoCorretiva`).

#### 2.2 Regras de Negócio Modeladas
* **Reprovação Automática por Item Obrigatório:** no método `definirClassificacao()`, caso qualquer `ItemAvaliado` possua `conforme = false` vinculado a um `RequisitoChecklist` marcado como `obrigatorio = true`, a classificação final é definida automaticamente como **Reprovado**, independentemente da nota acumulada.
