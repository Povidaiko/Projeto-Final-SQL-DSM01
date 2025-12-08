## 1-Cenário

Esse banco de dados foi feito para um sistema de controle de lotes/validades de um açougue voltado para o varejo. Nesse açougue o dono estava tendo muitos problemas com seus produtos pois muitas vezes, por falta de controle de validades, muitos cortes e carnes foram perdidos e desperdiçados. 
Com o nosso sistema, o dono e seus funcionários terão controle total de seus lotes, podendo ver quais carnes estão mais perto da validade e quantos quilogramas ainda estão disponíveis em cada lote.

### 1.2 - Identificação clara das entidades e atributos

##### Cortes = PK-ID_Corte, Nome_Corte, Tipo_Carne, Preco_Kg;
##### Fornecedores = PK-ID_Fornecedor, Nome_Fornecedor, CNPJ, Logradouro, Bairro, Numero;
##### Contato = PK-ID_Contato, FK-ID_Fornecedor Telefone, Email;
##### Catalogo_Fornecedor = PK/FK-ID_Fornecedor, PK/FK-ID_Corte, Preco_Cotacao, Prazo_Entrega_Dias;
##### Lote = PK-ID_Lote, FK-ID_Corte, FK-ID_Fornecedor, Data_Entrada, Data_Validade, Peso_Entrada_kg, Peso_Atual_kg;
##### Itens_Venda = PK-ID_Venda, FK-ID_Lote, Peso_Vendido_KG, Data_Hora_Venda, Valor_Total;
##### Perdas_Descartes = PK-ID_Descarte, FK-ID_Lote, Peso_Descarte_kg, motivo, Data_Descarte.

## 2-Modelagem Conceitual(DER)

Aqui fazemos a modelagem conceitual, como pontapé inicial para o nosso sistema

<img width="1366" height="702" alt="Modelagem_Conceitual_SQL" src="https://github.com/user-attachments/assets/70251706-72ff-42b4-8bcb-2a4862b654c3" />

## 3-Modelagem Lógica

Aqui temos nossa modelagem lógica, seguindo todas as regras do DER, e separando as tabelas com coerência ja atribuindo as chaves primarias e estrangeiras

<img width="1426" height="687" alt="Captura de tela 2025-12-07 210315" src="https://github.com/user-attachments/assets/d21630de-2689-473c-bf16-6f077e22f3dc" />

## 4- Modelagem Fisíca

Aqui mostramos as tabelas criadas pelo supabase

```sql
CREATE schema Acougue;

-- Tabela dos cortes do açougue

CREATE TABLE Acougue.cortes (
  id_corte SERIAL PRIMARY KEY,
  nome_corte varchar(40) unique not null,
  tipo_carne varchar(30) not null,
  preco_kg decimal(7,2) not null
);

-- Tabela de Fornecedores

CREATE TABLE Acougue.fornecedores (
  id_fornecedor SERIAL primary key,
  nome_fornecedor varchar(80) not null,
  CNPJ varchar(14) unique not null,
  logradouro varchar(200) not null,
  bairro varchar(30) not null,
  numero varchar(10) not null
);

CREATE TABLE Acougue.contato (
  id_contato SERIAL primary key,
  telefone varchar(30) not null, 
  email varchar(200) not null,
  id_fornecedor int references acougue.fornecedores(id_fornecedor)
);

-- Tabela dos lotes das carnes/cortes

CREATE TABLE Acougue.lote (
  id_lote SERIAL primary key,
  data_entrada date not null,
  data_validade date not null, 
  peso_entrada_kg decimal(9,3) not null,
  peso_atual_kg decimal(9,3) not null,
  id_fornecedor int references acougue.fornecedores(id_fornecedor),
  id_corte int references acougue.cortes(id_corte)
);

-- Tabela dos carnes/cortes vendidos

CREATE TABLE Acougue.itens_venda (
  id_venda SERIAL primary key,
  peso_vendido_kg decimal(9,3) not null,
  data_hora_venda timestamp not null,
  valor_total decimal(8,2) not null,
  id_lote int references acougue.lote(id_lote)
);

-- Tabela das carnes/cortes descartadas

CREATE TABLE Acougue.descartes (
  id_descarte SERIAL primary key,
  peso_descarte_kg decimal(9,3) not null,
  motivo varchar(100) not null,
  data_descarte date not null,
  id_lote int references acougue.lote(id_lote)
  );

-- Tabela do catalogo fornecedor

CREATE TABLE Acougue.catalogo_fornecedor (
  id_fornecedor INT REFERENCES Acougue.fornecedores(id_fornecedor),
  id_corte INT REFERENCES Acougue.cortes(id_corte),
  preco_cotacao DECIMAL(10,2) NOT NULL,
  prazo_entrega_dias INT DEFAULT 1,
  PRIMARY KEY (id_fornecedor, id_corte) 
);
```

## 5-Dados

Aqui colocarei uma pequena amostragem dos inserts dos dados, pois são muitas linhas de código.

```sql
-- Insert dos cortes

INSERT INTO Acougue.cortes (nome_corte, tipo_carne, preco_kg) VALUES 
('Picanha Premium', 'Bovina', 89.90),
('Alcatra Completa', 'Bovina', 49.90),
('Filé de Peito', 'Ave', 22.50);

-- Insert dos fornecedores e contatos

INSERT INTO Acougue.fornecedores (nome_fornecedor, CNPJ, logradouro, bairro, numero) VALUES 
('Frigorífico Boi Gordo', '11111111000111', 'Rodovia do Gado', 'Industrial', '100'),
('Granja Sol Nascente', '22222222000122', 'Estrada do Campo', 'Rural', '20'),
('Embutidos do Sul', '33333333000133', 'Rua das Flores', 'Centro', '300');

INSERT INTO Acougue.contato (telefone, email, id_fornecedor) VALUES 
('(11) 99999-1001', 'vendas@boigordo.com', 1),
('(11) 99999-1002', 'financeiro@boigordo.com', 1),
('(41) 98888-2001', 'comercial@granjasol.com', 2);

-- Insert dos lotes

INSERT INTO Acougue.lote (data_entrada, data_validade, peso_entrada_kg, peso_atual_kg, id_fornecedor, id_corte) VALUES
('2025-10-10', '2025-11-10', 80.000, 5.000, 1, 1),
('2025-11-01', '2025-11-20', 60.000, 2.500, 1, 2),
('2025-11-10', '2025-11-30', 40.000, 0.000, 2, 3);

-- Insert das carnes/corte vendidos

INSERT INTO Acougue.itens_venda (peso_vendido_kg, data_hora_venda, valor_total, id_lote) VALUES
(1.500, '2025-11-02 09:00:00', 134.85, 1),
(2.000, '2025-11-02 10:15:00', 179.80, 1),
(0.500, '2025-11-02 11:30:00', 24.95, 2);

-- Insert das carnes/cortes descartados

INSERT INTO Acougue.descartes (peso_descarte_kg, motivo, data_descarte, id_lote) VALUES
(2.000, 'Vencimento Natural', '2025-11-15', 1),
(0.500, 'Embalagem Rasgada', '2025-11-05', 2),
(1.500, 'Aspecto Escurecido', '2025-11-28', 3);

-- Insert dos fornecedores

INSERT INTO Acougue.catalogo_fornecedor (id_fornecedor, id_corte, preco_cotacao, prazo_entrega_dias) VALUES 
(1, 1, 45.00, 2),
(4, 1, 42.50, 5),
(5, 1, 60.00, 1);
```

## 6-CRUD

Fazendo CRUD

6.1 - Insert
```sql
INSERT INTO Acougue.cortes (nome_corte, tipo_carne, preco_kg) 
VALUES ('Wagyu A5', 'Bovina', 1200.00);
```

<img width="383" height="359" alt="Captura de tela 2025-12-07 221254" src="https://github.com/user-attachments/assets/c3294c97-b44b-44d3-8ec5-d291e6afd96f" />


6.2 - Select
```sql
SELECT nome_corte, preco_kg 
FROM Acougue.cortes 
WHERE tipo_carne = 'Bovina' AND preco_kg > 100.00;
```

<img width="183" height="61" alt="Captura de tela 2025-12-07 221356" src="https://github.com/user-attachments/assets/e69305e3-2b32-426b-a013-739fc065dbc1" />


6.3 - Update
```sql
UPDATE Acougue.cortes 
SET preco_kg = 1350.50 
WHERE nome_corte = 'Wagyu A5';
```

<img width="358" height="65" alt="Captura de tela 2025-12-07 221426" src="https://github.com/user-attachments/assets/75ef085b-9ba5-4207-91c3-98ef4bac91d7" />

6.4 - Delete
```sql
DELETE FROM Acougue.cortes 
WHERE nome_corte = 'Wagyu A5';
```

<img width="380" height="359" alt="Captura de tela 2025-12-07 221446" src="https://github.com/user-attachments/assets/8edcc7fb-67a2-4af4-af74-60ae6020eb35" />

## 7-Relatórios

7.1 - Relatório de Estoque Crítico (O que vai vencer?)

Pergunta: Quais carnes eu tenho no estoque hoje que vencem nos próximos 15 dias?

```sql
SELECT 
  c.nome_corte,
  l.data_validade,
  l.peso_atual_kg,
  f.nome_fornecedor
FROM Acougue.lote l
JOIN Acougue.cortes c ON l.id_corte = c.id_corte
JOIN Acougue.fornecedores f ON l.id_fornecedor = f.id_fornecedor
WHERE l.peso_atual_kg > 0 
AND l.data_validade BETWEEN CURRENT_DATE AND (CURRENT_DATE + INTERVAL '15 days')
ORDER BY l.data_validade ASC;
```

7.2 - Ranking de Vendas por Tipo de Carne

Pergunta: O que está dando mais dinheiro: Bovino, Suíno ou Aves?

```sql
SELECT 
  c.tipo_carne,
  SUM(iv.peso_vendido_kg) as total_peso_vendido,
  SUM(iv.valor_total) as receita_total
FROM Acougue.itens_venda iv
JOIN Acougue.lote l ON iv.id_lote = l.id_lote
JOIN Acougue.cortes c ON l.id_corte = c.id_corte
GROUP BY c.tipo_carne
ORDER BY receita_total DESC;
```

7.3 - Cotação de Preços

Pergunta: Quem vende a "Picanha Premium" mais barata e qual o prazo de entrega?

```sql
SELECT 
  f.nome_fornecedor,
  cat.preco_cotacao,
  cat.prazo_entrega_dias
FROM Acougue.catalogo_fornecedor cat
JOIN Acougue.fornecedores f ON cat.id_fornecedor = f.id_fornecedor
JOIN Acougue.cortes c ON cat.id_corte = c.id_corte
WHERE c.nome_corte = 'Picanha Premium'
ORDER BY cat.preco_cotacao ASC;
```

7.4 - Auditoria de Prejuízos (Descartes)

Pergunta: Qual fornecedor está me dando mais prejuízo com produtos estragados?

```sql
SELECT 
  f.nome_fornecedor,
  COUNT(d.id_descarte) as qtd_ocorrencias,
  SUM(d.peso_descarte_kg) as total_kilos_jogados_fora
FROM Acougue.descartes d
JOIN Acougue.lote l ON d.id_lote = l.id_lote
JOIN Acougue.fornecedores f ON l.id_fornecedor = f.id_fornecedor
GROUP BY f.nome_fornecedor
ORDER BY total_kilos_jogados_fora DESC;
```

7.5 - Histórico de Vendas Recente

Pergunta: Mostre todas as vendas realizadas nos últimos 7 dias, detalhando o corte e o valor.

```sql
SELECT 
  iv.data_hora_venda,
  c.nome_corte,
  iv.peso_vendido_kg,
  iv.valor_total
FROM Acougue.itens_venda iv
JOIN Acougue.lote l ON iv.id_lote = l.id_lote
JOIN Acougue.cortes c ON l.id_corte = c.id_corte
WHERE iv.data_hora_venda >= (CURRENT_DATE - INTERVAL '7 days')
ORDER BY iv.data_hora_venda DESC;
```

7.6 - Contatos para Reposição Urgente

Pergunta: Preciso comprar "Alcatra Completa" urgente. Quem fornece e qual o telefone do vendedor?

```sql
SELECT 
  f.nome_fornecedor,
  cont.telefone,
  cont.email,
  cat.prazo_entrega_dias
FROM Acougue.catalogo_fornecedor cat
JOIN Acougue.fornecedores f ON cat.id_fornecedor = f.id_fornecedor
JOIN Acougue.cortes c ON cat.id_corte = c.id_corte
JOIN Acougue.contato cont ON f.id_fornecedor = cont.id_fornecedor
WHERE c.nome_corte = 'Alcatra Completa'
ORDER BY cat.prazo_entrega_dias ASC;
```

7.7 - Valorização do Estoque Atual

Pergunta: Se eu vendesse tudo que tenho na geladeira hoje pelo preço de tabela, quanto eu ganharia?

```sql
SELECT 
  c.nome_corte,
  l.peso_atual_kg,
  c.preco_kg as preco_venda_atual,
  (l.peso_atual_kg * c.preco_kg) as valor_estimado_estoque
FROM Acougue.lote l
JOIN Acougue.cortes c ON l.id_corte = c.id_corte
WHERE l.peso_atual_kg > 0
ORDER BY valor_estimado_estoque DESC;
```

7.8 - Análise de Motivos de Descarte

Pergunta: Por que estamos jogando carne fora? É vencimento ou avaria?

```sql
SELECT 
  motivo,
  COUNT(id_descarte) as quantidade_casos,
  SUM(peso_descarte_kg) as peso_total
FROM Acougue.descartes
GROUP BY motivo
ORDER BY peso_total DESC;
```

7.9 - Rastreabilidade Total (Do cliente ao fornecedor)

Pergunta: A Venda de ID 10 deu problema. De qual fornecedor veio essa carne e quando ela chegou?

```sql
SELECT 
  iv.id_venda,
  c.nome_corte,
  f.nome_fornecedor,
  l.data_entrada,
  l.id_lote
FROM Acougue.itens_venda iv
JOIN Acougue.lote l ON iv.id_lote = l.id_lote
JOIN Acougue.cortes c ON l.id_corte = c.id_corte
JOIN Acougue.fornecedores f ON l.id_fornecedor = f.id_fornecedor
WHERE iv.id_venda = 10;
```

7.10 - Fornecedores sem Estoque Ativo

Pergunta: Tenho algum fornecedor cadastrado de quem eu não tenho nenhum lote no estoque atual?

```sql
SELECT 
  f.nome_fornecedor
FROM Acougue.fornecedores f
LEFT JOIN Acougue.lote l ON f.id_fornecedor = l.id_fornecedor AND l.peso_atual_kg > 0
WHERE l.id_lote IS NULL;
```
