# 🗄️ Atividade Prática — Modelagem de Dados Relacional

## 📌 Apresentação da Atividade

Esta atividade tem como objetivo desenvolver, de forma colaborativa e prática, as competências de análise de requisitos, modelagem conceitual/lógica e implementação física de um banco de dados relacional. Cada equipe receberá uma situação-problema diferente e deverá percorrer todas as etapas do processo de modelagem até a construção do banco de dados no pgAdmin.

---

## 🧩 Organização das Equipes

A turma será dividida em **equipes de 3 a 4 integrantes**. Cada equipe receberá um **cenário exclusivo** (sorteado ou atribuído pelo(a) professor(a)). Os cenários estão descritos na seção seguinte.

### Papéis sugeridos dentro da equipe

| Papel | Responsabilidade |
|---|---|
| **Analista de Requisitos** | Lê o cenário, identifica entidades e relacionamentos |
| **Modelador(a)** | Constrói o DER (Diagrama Entidade-Relacionamento) |
| **DBA Júnior** | Traduz o modelo lógico para DDL e implementa no pgAdmin |
| **Documentador(a)** | Registra decisões e monta a apresentação final |

> 💡 Em equipes menores, os papéis podem ser acumulados.

---

## 🏢 Cenários (Situações-Problema)

### 📦 Cenário A — Sistema de Controle de Estoque

Uma distribuidora de produtos alimentícios precisa organizar seu controle de estoque. Hoje tudo é gerenciado em planilhas, o que gera erros frequentes: produtos duplicados, quantidades desatualizadas e fornecedores sem cadastro completo.

**O sistema deve permitir:**
- Cadastrar produtos com nome, descrição, unidade de medida, quantidade em estoque e preço de custo
- Associar cada produto a uma ou mais categorias (ex.: laticínios, bebidas, grãos)
- Registrar os fornecedores com CNPJ, razão social, telefone e e-mail
- Controlar quais fornecedores fornecem quais produtos (com o preço negociado por fornecedor)
- Registrar as movimentações de entrada e saída do estoque, indicando data, quantidade e motivo

**Desafio extra:** Como garantir que o estoque nunca fique negativo? Registre sua resposta na documentação.

---

### 🏥 Cenário B — Clínica Médica

Uma clínica de pequeno porte atende pacientes de diversas especialidades. O gerente reclama que as informações estão espalhadas em fichas de papel e cadernos, dificultando o agendamento e o histórico dos pacientes.

**O sistema deve permitir:**
- Cadastrar pacientes com CPF, nome, data de nascimento, telefone e convênio (se houver)
- Cadastrar médicos com CRM, nome, especialidade e dias/horários de atendimento
- Registrar consultas com data, hora, médico responsável, paciente atendido e observações clínicas
- Controlar os convênios aceitos pela clínica, incluindo nome do convênio e percentual de cobertura
- Registrar os exames solicitados em cada consulta, com nome do exame e resultado (quando disponível)

**Desafio extra:** Um paciente pode ter vários convênios? Um médico pode ter mais de uma especialidade? Justifique suas escolhas no modelo.

---

### 🎓 Cenário C — Plataforma de Cursos Online

Uma startup de educação quer lançar uma plataforma de cursos online. O produto ainda está no início, mas já há a necessidade de estruturar o banco de dados antes do desenvolvimento.

**O sistema deve permitir:**
- Cadastrar instrutores com nome, e-mail, biografia e área de atuação
- Cadastrar cursos com título, descrição, carga horária, nível (básico/intermediário/avançado) e preço
- Organizar os cursos em módulos e cada módulo em aulas (com título e duração em minutos)
- Registrar alunos com nome, e-mail, CPF e data de cadastro
- Controlar as matrículas: qual aluno está inscrito em qual curso, data de matrícula e status (ativo, concluído, cancelado)
- Registrar o progresso do aluno por aula (assistida ou não)

**Desafio extra:** Como você modelaria a emissão de certificados apenas para alunos que concluíram 100% das aulas?

---

### 🛒 Cenário D — E-commerce de Moda

Uma loja de roupas e acessórios quer expandir suas vendas para o ambiente digital. A proprietária precisa de um banco de dados para sustentar as operações do seu novo e-commerce.

**O sistema deve permitir:**
- Cadastrar produtos com nome, descrição, preço, estoque e fotos (apenas o caminho/URL da imagem)
- Organizar produtos por categoria (ex.: camisetas, calçados, acessórios) e por marca
- Cadastrar clientes com CPF, nome, e-mail, telefone e endereços de entrega (um cliente pode ter vários endereços)
- Registrar pedidos com data, cliente, endereço de entrega escolhido e status (pendente, enviado, entregue, cancelado)
- Controlar os itens de cada pedido: produto, tamanho, cor, quantidade e preço unitário no momento da compra
- Registrar os pagamentos associados a cada pedido: forma de pagamento, valor e data

**Desafio extra:** Por que é importante salvar o preço do produto *no momento da compra* e não apenas referenciar o preço atual do produto?

---

### 🏨 Cenário E — Sistema de Reservas de Hotel

Um hotel boutique de médio porte quer digitalizar suas reservas. Atualmente, o controle é feito em um caderno na recepção, o que causa conflitos de datas e erros no faturamento.

**O sistema deve permitir:**
- Cadastrar quartos com número, tipo (simples, duplo, suíte), capacidade, descrição e diária
- Registrar hóspedes com CPF, nome, nacionalidade, telefone e e-mail
- Controlar reservas com hóspede, quarto, data de check-in, data de check-out e status (confirmada, em andamento, finalizada, cancelada)
- Registrar os serviços adicionais consumidos durante a estadia (ex.: frigobar, lavanderia, restaurante), com data, descrição e valor
- Gerar o histórico de estadias de cada hóspede

**Desafio extra:** Como o sistema deve se comportar se alguém tentar reservar um quarto já ocupado no mesmo período?

---

## 🛠️ Etapas da Atividade

### Etapa 1 — Análise de Requisitos

Leia atentamente o cenário da sua equipe e responda **em conjunto**:

1. Quais são as **entidades** (objetos principais) presentes no sistema?
2. Quais são os **atributos** de cada entidade?
3. Quais são os **relacionamentos** entre as entidades?
4. Qual é a **cardinalidade** de cada relacionamento (1:1, 1:N, N:M)?
5. Existe alguma **entidade associativa** necessária?

> 📝 Registre as respostas em um documento de texto ou papel antes de avançar.

---

### Etapa 2 — Modelagem 

Construa um modelo de dados do sistema utilizando a notação aprendida em aula.

**O diagrama deve conter:**
- Todas as entidades/Tabelas identificadas
- Atributos de cada entidade/tabela (indicando chave primária)
- Relacionamentos entre as entidades/tabelas

Indique:
- **PK** — Chave Primária
- **FK** — Chave Estrangeira (com referência à tabela de origem)
- **NOT NULL** — atributos obrigatórios
- **UNIQUE** — atributos com restrição de unicidade


> 🖊️ Ferramentas sugeridas: [draw.io](https://draw.io), [BRModelo](https://www.brmodeloweb.com), papel e caneta, ou qualquer ferramenta de diagramação.

---

### Etapa 3 — Modelo Físico: Implementação no pgAdmin

Com o modelo lógico validado pelo(a) professor(a), implemente o banco de dados no **PostgreSQL via pgAdmin**.

#### Passo a passo:

**4.1 — Criar o banco de dados**
```sql
CREATE DATABASE nome_do_sistema;
```

**4.2 — Criar as tabelas (DDL)**

Escreva os comandos `CREATE TABLE` para todas as entidades, respeitando:
- Tipos de dados adequados (`VARCHAR`, `INTEGER`, `NUMERIC`, `DATE`, `BOOLEAN`, etc.)
- Constraints de chave primária (`PRIMARY KEY`)
- Constraints de chave estrangeira (`FOREIGN KEY ... REFERENCES`)
- Constraints de integridade (`NOT NULL`, `UNIQUE`, `CHECK`)

**Exemplo de estrutura esperada:**
```sql
CREATE TABLE cliente (
    id_cliente  SERIAL PRIMARY KEY,
    cpf         VARCHAR(11) NOT NULL UNIQUE,
    nome        VARCHAR(100) NOT NULL,
    email       VARCHAR(150) NOT NULL,
    telefone    VARCHAR(20),
    dt_cadastro DATE DEFAULT CURRENT_DATE
);
```

**4.3 — Popular as tabelas (DML)**

Insira pelo menos **5 registros** em cada tabela principal usando `INSERT INTO`.

---

### Etapa 5 — Apresentação e Entrega

Cada equipe terá **5 minutos** para apresentar:

1. O cenário recebido e os principais desafios de modelagem identificados
2. Modelagem de dados construída
4. Uma demonstração ao vivo no pgAdmin com o banco de dados desenvolvido
5. A resposta ao **desafio extra** do cenário

---


## 💡 Dicas e Boas Práticas

- **Nomeie tabelas no singular e em minúsculo:** `cliente`, `produto`, `pedido`
- **Use prefixo `id_` para chaves primárias:** `id_cliente`, `id_produto`
- **Evite armazenar dados calculados** (ex.: total do pedido pode ser calculado via SQL)
- **Relacionamentos N:M sempre geram uma tabela intermediária** (ex.: `pedido_produto`)
- **Sempre defina o tipo de dado mais adequado:** use `NUMERIC(10,2)` para valores monetários, `DATE` para datas, `BOOLEAN` para flags
- **Teste seus comandos SQL antes da apresentação!**

---

## 📚 Referências de Apoio

- [Documentação oficial do PostgreSQL](https://www.postgresql.org/docs/)
- [Tutorial pgAdmin](https://www.pgadmin.org/docs/)
- [BRModelo Web — Ferramenta para DER](https://www.brmodeloweb.com)
- [draw.io — Diagramação](https://draw.io)
- Material didático da disciplina (slides e apostilas)

---

> 🎯 **Lembre-se:** o objetivo não é ter um modelo "perfeito", mas aprender a **pensar o dado antes de programar**. Boas decisões no modelo evitam grandes problemas no futuro!

