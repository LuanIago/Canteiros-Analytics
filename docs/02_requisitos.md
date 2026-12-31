# 02 - Especificação de Requisitos

## 1. Requisitos Funcionais (RF)

- **RF01 - Obtenção de dados:** o sistema deve fazer uma requisição ao sistema atual do posto (Wesa4Biz), para coletar
  as informações dos produtos cadastrados.
- **RF02 - Modo offline (mock):** o sistema deve rodar com êxito mesmo offline, através de dados mockados usados para
  testes de funcionalidades.
- **RF03 - Leitura e limpeza do relatório:** o sistema deve marcar como 'inexistente' aqueles produtos que não constam
  mais no estoque real do posto, mantendo os mesmos no banco de dados para consultas no histórico de vendas.
- **RF04 - Persistência de produtos e histórico:** o sistema deve permitir a atualização do estoque mais de uma vez por
  dia, evitando duplicação de dados e, preservando o histórico para futuras consultas de estatísticas.
- **RF05 - Tratamento de códigos reciclados:** o sistema deve verificar se um produto com o mesmo código teve seu nome
  alterado, se sim, deverá marcar o produto anterior como 'inexistente' e o produto novo como 'ativo' em seu lugar.
- **RF06 - Alerta de estoque mínimo:** o sistema deve verificar produtos com quantidade de estoque igual ou inferior ao
  limite estabelecido, para assim, criar um alerta solicitando a compra de uma nova remessa destes produtos.
- **RF07 - Interface web (listagem e filtros):** o sistema deve permitir que o usuário liste os produtos com base em
  filtros (produtos 'ativos', 'inativos', 'todos' ou produtos com estoque abaixo do mínimo estabelecido).
- **RF08 - Sincronização manual:** o sistema deve permitir que o usuário sincronize o sistema com o estoque do posto de
  forma manual através de um botão via interface web.
- **RF09 - Execução agendada:** o sistema deve atualizar seu banco de dados através de requisições agendadas diariamente
  feitas para o sistema Wesa4Biz.
- **RF10 - Alteração da situação dos produtos:** o sistema deve permitir que o usuário altere a situação de cada
  produto, podendo alterar um produto 'ativo' para 'inativo' e vice-versa.

## 2. Requisitos Não Funcionais (RNF)

- **RNF01 - Desempenho e memória:** o sistema deve ser leve e ter um tempo de resposta para atualizar o estoque de até 5
  segundos.
- **RNF02 - Segurança e credenciais:** o sistema deve ter uma tela de login, onde somente pessoas autorizadas
  (administradores) poderão acessá-lo.
- **RNF03 - Arquitetura e manutenibilidade:** o código deve seguir a arquitetura em camadas (Controller, Service,
  Repository, Integration e Domain/Model) com POO, separando raspagem HTML, regras de negócio e SQL em módulos
  independentes.
- **RNF04 - Testabilidade:** as regras de negócio (Validação Dupla e histórico diário) e o parser HTML devem possuir
  testes unitários automatizados que rodem offline usando dados mockados.
- **RNF05 - Portabilidade (v1 → v2):** a modelagem de domínio, as regras de negócio e o contrato de dados devem ser
  independentes de linguagem e de banco, facilitando a futura migração de Python + SQLite para Java/Spring Boot +
  PostgreSQL.

## 3. Regras de Negócio (RN)

- **RN01 - Produto novo:** se um produto não possui seu código no banco de dados do sistema a ser criado, o mesmo será
  adicionado a tabela 'produtos' como 'ativo' e, um novo registro será adicionado a tabela 'historico_estoque'.
- **RN02 - Produto já existente:** se um produto possui seu código no banco de dados do sistema a ser criado, e seu nome
  permanece o mesmo, um novo registro será adicionado a tabela 'historico_estoque'.
- **RN03 - Produto alterado:** se um produto possui seu código no banco de dados do sistema a ser criado, mas seu nome
  foi alterado, a mercadoria anterior será marcada como 'inexistente' e terá seu estoque zerado; um novo produto será
  criado como 'ativo' e com o nome novo; um novo registro será adicionado a tabela 'historico_estoque'.
- **RN04 - Situação do produto:** um produto é considerado 'inexistente' quando ele possui estoque zerado e não é mais
  comercializado no posto, ou quando teve seu nome alterado. Um produto 'ativo' é aquele que é comercializado com
  frequência. Já uma mercadoria 'inativa' é aquela que possui estoque no posto mas não é mais vendido.
- **RN05 - Histórico diário (sem duplicidade):** caso a extração dos dados ocorra mais de uma vez por dia, os registros
  já presentes na tabela 'historico_estoque' serão substituídos pelos registros da última extração da mesma data.
- **RN06 - Cálculo / critério de alerta:** quando a quantidade de estoque de um produto ou mais se apresenta inferior a
  estabelecida pelo(s) administrador(es) do posto, um alerta será enviado pelo e-mail do posto.

## 4. Requisitos de Dados (Entrada)

- **Origem:** relatório *"Estoques dos Produtos por Grupo"* do ERP **Wesa4Biz** (via requisição HTTP `POST` para
  `w4b.dll/HandleEvent`, resposta `text/html; charset=utf-8` compactada em `gzip` dentro de um envelope JavaScript como
  `O1D2.update(...)` ou `O14C.update(...)`), ou arquivo mock local (`report.txt`) lido com encoding `cp1252` para testes
  offline.
- **Estrutura HTML:** cada grupo de produtos fica em um bloco `div.table-wrapper` contendo duas tabelas: a primeira traz
  o nome da categoria (`th`) e a segunda (`table.fl-table`) traz os produtos em linhas (`tbody tr`) com células (`td`).
  Linhas vazias ou com menos de 5 colunas são ignoradas.
- **Campos capturados:**
    - `categoria`: texto do cabeçalho `<th>` da tabela de título do grupo (com `.strip()`).
    - `codigo` e `nome`: extraídos da coluna 0 (`td[0]`), separados no **primeiro hífen** (`split("-", 1)`) com
      `.strip()`, preservando hifens que façam parte da descrição do produto.
    - `saldo_estoque`: coluna 1 (`td[1]`).
    - `preco_compra` (último custo unitário): coluna 2 (`td[2]`).
    - `preco_venda` (preço de venda unitário): coluna 4 (`td[4]`).
    - *(As colunas de valor total `td[3]` e `td[5]` são ignoradas).*
- **Formato numérico e texto:**
    - **Desescape do HTML:** substituir `\"` por `"` e `\n` literal por quebra de linha antes de fazer o parse com
      BeautifulSoup.
    - **Estoque:** remover espaços em branco e pontos de milhar (`.`), trocar vírgula decimal (`,`) por ponto (`.`) e
      converter para número decimal (campo vazio assume `0.0`).
    - **Preços (compra e venda):** remover o prefixo `R$`, espaços em branco e pontos de milhar (`.`), trocar vírgula
      decimal (`,`) por ponto (`.`) e converter para número decimal (campo vazio assume `0.0`).
    - **Precisão:** na versão atual do protótipo usa-se `float`, com recomendação de migrar para `Decimal` na
      refatoração em Python e `BigDecimal` na versão em Java para evitar erros de arredondamento.
