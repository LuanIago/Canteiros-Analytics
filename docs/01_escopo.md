# 01 - Escopo do Projeto

## 1. Visão Geral
- **Nome do Projeto:** Sistema de Controle de Estoque - Posto Canteiros 
- **Responsável:** Luan Marques
- **Versão do Documento:** 1.0
- **Data:** 29/12/2026 

## 2. Problema

- **Situação atual:** em um posto de combustível, quando um ou mais produtos estão com estoque baixo ou zerado, é realizado pedido dos mesmos a uma fornecedora. Contudo, a verificação do estoque dos produtos é feita de forma manual através do sistema atual do posto (Wesa), o qual gerá dezenas de páginas constando todos os produtos do estabelecimento.
- **Impacto do problema:** o problema ocorre pelo fato de, muitos destes produtos não serem mais comercializados no estabelecimento, fazendo com que a conferência dos mesmos seja demorada, levando em torno de 10 a 15 minutos.

## 3. Objetivo do Projeto

- **Objetivo principal:** o sistema a ser criado tem como objetivo ter um controle maior da quantidade dos produtos do estabelecimento, como também, agilizar e automatizar a verificação dos mesmos. Além disso, será preciso garantir que pedidos sejam feitos antes de o estoque zerar.
- **Objetivos secundários:** praticar meus conhecimentos de arquitetura em camadas, POO e Python.

## 4. Público-Alvo / Usuários
- **Quem vai utilizar o sistema?** os responsáveis pela administração do posto.
- **Como vai acessar?** será acessado pelo navegador na rede local.

## 5. Escopo da Primeira Versão (MVP - Dentro do Escopo)

- [ ] **Extração de dados:** coletar o relatório *"Estoques dos Produtos por Grupo"* a partir do sistema Wesa (via requisição HTTP `POST` para o endpoint de relatório) e suportar leitura de arquivo mock local para testes offline.
- [ ] **Parser HTML:** extrair e limpar os dados das tabelas `.fl-table` por categoria (ex.: `ADITIVOS`, `COMBUSTIVEIS`, `DIVERSOS`, `FILTROS`), capturando código, descrição, saldo em estoque, último custo e preço de venda.
- [ ] **Persistência em SQLite:** salvar os produtos e o histórico diário do estoque em banco local, garantindo que execuções no mesmo dia atualizem os registros em vez de duplicá-los.
- [ ] **Validação Dupla (regra de negócio):** comparar código e nome do produto para evitar conflito de códigos reciclados, inativando o cadastro antigo e criando um novo quando necessário.
- [ ] **Alertas de estoque mínimo:** identificar produtos com saldo abaixo do limite configurado.
- [ ] **Interface web básica (Flask):** exibir a lista de produtos com filtros simples e um botão para disparar a sincronização manual.
- [ ] **Automação e configuração:** permitir agendamento diário da extração e gerenciar caminhos/credenciais via arquivo `.env`.
- [ ] **Estrutura e testes:** organizar o código em arquitetura em camadas com POO e incluir testes unitários para as regras de negócio e para o parser HTML.

## 6. Fora de Escopo (Fica para Versões Futuras)

- [ ] **Notificação por e-mail:** enviar um aviso ao e-mail do posto, alertando sobre produtos com estoque baixo.
- [ ] **Gráficos avançados:** mostrar gráficos que exibam os produtos mais vendidos pelo estabelecimento, para saber quais precisam ser comprados com mais frequência e/ou maior quantidade.
- [ ] **Migração para Java/Spring Boot + PostgreSQL:** migrar para outras ferramentas, com o objetivo de, aplicar os meus conhecimentos em outros ecossistemas.

## 7. Restrições e Premissas

- **Hardware / Infraestrutura:** o sistema será executado em computador de escritório com recursos limitados (processador Intel Core i5 e 4 GB de RAM, Windows), exigindo baixo consumo de memória e processamento.
- **Rede / Sistema de Origem:** o relatório de estoque é obtido a partir de um sistema ERP interno (Wesa4Biz) hospedado na rede local (Microsoft-IIS/10.0), que responde a requisições HTTP `POST` no endpoint `w4b.dll/HandleEvent` com HTML compactado em `gzip` (UTF-8) dentro de um envelope JavaScript (`O1D2.update(...) ou O14C.update(...)`).
- **Premissa de execução offline:** fora da rede do posto (desenvolvimento e testes), o sistema deve funcionar normalmente usando um arquivo HTML mock local.
- **Segurança:** endereços internos, portas e credenciais não serão versionados no GitHub, ficando isolados em variáveis de ambiente (`.env`).
- **Tecnologias definidas para a v1:** Python, Flask, BeautifulSoup, SQLite, pytest e arquitetura em camadas com POO.
- **Tecnologias previstas para a v2:** Java, Spring Boot, Spring Data JPA, Jsoup, Thymeleaf e PostgreSQL (com uso de *profiles* para manter a execução leve no PC do posto).

## 8. Critérios de Sucesso

- [ ] **Extração fiel:** o sistema lê corretamente o relatório *"Estoques dos Produtos por Grupo"* (tanto via arquivo mock offline quanto na requisição ao `w4b.dll/HandleEvent`), extraindo código, descrição, saldo em estoque, último custo e preço de venda de todas as tabelas `.fl-table`.
- [ ] **Integridade dos dados:** rodar a sincronização duas vezes no mesmo dia não gera registros duplicados no histórico do SQLite, apenas atualiza o registro do dia.
- [ ] **Validação Dupla comprovada:** um teste automatizado com código reciclado (mesmo código, nome diferente) confirma que o cadastro antigo é marcado como inexistente e o novo é criado como ativo.
- [ ] **Testes automatizados passando:** a suíte de testes unitários (`pytest`) cobre o parser HTML e as regras de negócio da camada `service` sem depender da rede do posto.
- [ ] **Desempenho no PC do posto:** a execução completa roda de forma leve, sem travar a máquina do escritório (4 GB de RAM) e sem depender de navegador aberto.
- [ ] **Documentação e arquitetura prontas para a v2:** o código está separado em camadas com POO e a pasta `docs/` contém escopo, requisitos, arquitetura e plano de testes claros o suficiente para guiar a migração para Java/Spring Boot.