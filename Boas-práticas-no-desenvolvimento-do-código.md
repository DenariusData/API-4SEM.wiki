# Visão Geral da Documentação

Esta documentação foi elaborada com a intenção de padronizar e guiar o desenvolvimento do projeto, visando um código limpo, organizado e de fácil entendimento, facilitando assim o acoplamento de novas features e a manutenção da aplicação.

---

# Frontend:

<details>
<summary><h3>1. Configuração do Ambiente de Desenvolvimento</h3></summary>

Para começar a trabalhar no projeto, você precisará das seguintes ferramentas:

- **Node**: É um ambiente de execução para JavaScript fora do navegador, para rodar scripts JavaScript. [Node](https://nodejs.org/pt)
- **Node Package Manager (NPM)**: Gerencia os pacotes do Node. Serve para instalar, atualizar e gerenciar bibliotecas do projeto. [NPM](https://www.npmjs.com/)
- **Node Version Manager (NVM)**: Utilizado para controlar mais facilmente a trocar de versões do Node que estão disponíveis para o projeto. [NVM](https://github.com/nvm-sh/nvm?tab=readme-ov-file#readme)

</details>

<details>
<summary><h3>2. Estrutura do Projeto e Padrões de Código</h3></summary>

### 2.1. Arquitetura

O projeto é organizado com base nos seguintes pacotes, seguindo uma arquitetura modular:
- `views`: Telas ou páginas principais do módulo.
- `components`: Componentes reutilizáveis do módulo.
- `routers`: Definições de rotas do módulo.
- `services`: Serviços para requisições HTTP ou lógica de negócio.
- `mock`: Respostas simuladas das requisições HTTP feitas ao backend.
- `store`: Gerenciamento de estado (Vuex, Pinia, etc.), se necessário.
- `utils`: Funções utilitárias específicas do módulo.

### 2.2. Boas Práticas e Padrões de Código

- **Idioma**: O código, incluindo nomes de arquivos, métodos e variáveis, deve ser em **inglês**.
- **Estilização**: Manter estilos com tag **scoped** dentro do componente, para que não haja vazamento de estilos.
- **Mock**: Manutenção de lógicas para todos os endpoints existentes. É necessário que o projeto inteiro funcione quando mockado.
- **Tratamento de erros**: Implementar tratamento de erros em requisições e fluxos críticos.
- **Componentização**: Dividir a interface em componentes reutilizáveis e de responsabilidade única.
- **Organização de Pastas**: Seguir uma estrutura de pastas modular e consistente.
- **Sem código morto**: Remover código, arquivos e imports não utilizados.

</details>

# Backend:

<details>
<summary><h3>1. Configuração do Ambiente de Desenvolvimento</h3></summary>


Para começar a trabalhar no projeto, você precisará das seguintes ferramentas:

- **Java Development Kit (JDK) 21**: Certifique-se de que a variável de ambiente `JAVA_HOME` esteja configurada. Usaremos o pacote [Azul - Java 21](https://www.azul.com/downloads/?version=java-21-lts&package=jdk#zulu)
- **Maven**: Para gerenciar as dependências do projeto.
- **PostgreSQL**: O banco de dados utilizado.
- **Editor de Código/IDE**:  Por padrão, utilizaremos o [IntelliJ Idea](https://www.jetbrains.com/idea/download/?section=linux). Recomendamos a utilização da versão Ultimate.
- **Docker**: Para a padronização do ambiente de desenvolvimento, utilizaremos os containers do [Docker](https://docs.docker.com/engine/install/).

### 1.1. Configuração do Banco de Dados

1. Instale o **PostgreSQL** em sua máquina.
2. Crie um novo banco de dados.
3. No arquivo `src/main/resources/application.properties` (ou `application.yml`), configure as credenciais de acesso ao banco de dados:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/denarius_db
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```
</details>

<details>
<summary><h3>2. Estrutura do Projeto e Padrões de Código</h3></summary>

### 2.1. Arquitetura

O projeto é organizado com base nos seguintes pacotes, seguindo uma arquitetura modular:

- `controllers`: Lida com as requisições HTTP e interage com os serviços.
- `entities`: Representa as tabelas do banco de dados (entidades).
- `repositories`: Interfaces que estendem `JpaRepository` para operações de CRUD.
- `services`: Interfaces que definem a lógica de negócio.
- `services.impl`: Implementações das interfaces de serviço.
- `dtos`: Classes de Data Transfer Object, separadas em subpacotes como `request` e `response`.
- `converters`: Classes para converter Entities para DTOs e vice-versa.
- `exceptions`: Classes de exceção personalizadas.

### 2.2. Boas Práticas e Padrões de Código

- **Idioma**: O código, incluindo nomes de classes, métodos e variáveis, deve ser em **inglês**.
- **JPA**: Ao fazer uma busca de dados no banco, em um primeiro momento, utilize o **`JpaRepository`** para as operações de banco de dados. Caso não haja uma operação predefinida, então crie uma query.
- **DTOs**: Ao criar, buscar ou editar registros, use **DTOs** para todas as operações de entrada (`@RequestBody`) e saída (`@ResponseBody`). Nunca exponha as entidades diretamente nos endpoints.
- **Services**: A lógica de negócio deve residir nos serviços. Mantenha os `Controllers` o mais "leves" possível. Lembre-se de criar a interface service, com uma implementation no subdiretório.
- **Loggers**: Use a classe `org.slf4j.Logger` para logar eventos importantes, erros e informações de debug. Isso facilita a depuração e o monitoramento da aplicação.

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MyServiceImpl implements MyService {
    private static final Logger logger = LoggerFactory.getLogger(MyServiceImpl.class);

    public void myMethod() {
        logger.info("Executing myMethod...");
        // ...
    }
}
```

</details>

<details>
<summary><h3>3. Documentação da API</h3></summary>

A documentação dos endpoints é gerada automaticamente usando **Swagger-UI**.

Para visualizar a documentação:

1. Inicie a aplicação.
2. Acesse o seguinte URL no seu navegador: `http://localhost:8080/swagger-ui.html`

</details>

# Fluxo de Trabalho e Contribuição

### 1. Gerenciamento de Branches

- A branch principal é `main` , porém a cada sprint, uma branch será criada com o nome ‘Sprint’ e o número da sprint (ex.: `Sprint-1`).
- Para novas funcionalidades ou correções, crie uma branch a partir da `develop` em vigência com o prefixo da task que será desenvolvida naquela branch (ex.: `APP-001`), o tipo da task, como **`feature/`**, **`fix/`** ou **`refactor/`** seguido de uma descrição concisa (ex: `APP-001/feature-user-management`).

### 2. Commits

<details>
<summary><h4>Os commits vão seguir o padrão proposto no <a href="https://medium.com/linkapi-solutions/conventional-commits-pattern-3778d1a1e657">Conventional Commits.</a></h4></summary>

**`feat`**: Para uma nova funcionalidade no código. Exemplo: `feat: add user authentication endpoint`.

**`fix`**: Para corrigir um bug no código. Exemplo: `fix: correct password validation logic`.

**`docs`**: Para mudanças na documentação (arquivos `.md`, Swagger, etc.). Exemplo: `docs: update API documentation with new endpoint`.

**`style`**: Para formatações de código que não alteram a lógica (espaços, ponto e vírgula, etc.). Exemplo: `style: format code according to lint rules`.

**`refactor`**: Para uma mudança no código que não adiciona uma funcionalidade nem corrige um bug (ex: reestruturação de código). Exemplo: `refactor: extract user creation logic to a new service`.

**`test`**: Para a criação ou alteração de testes (unitários, de integração, etc.). Exemplo: `test: add unit tests for login service`.

**`chore`**: Para mudanças em tarefas de build, scripts ou outras ferramentas que não afetam o código de produção. Exemplo: `chore: update dependencies in pom.xml`.
</details>

### 3. Pull Requests (PRs)

Ao abrir uma PR, siga este guia:

1. **Título**: Use um título claro e descritivo (ex: "feat: Adiciona endpoint para criar usuário").
2. **Descrição**: Inclua um resumo das alterações, o problema que a PR resolve e as funcionalidades adicionadas. Se houver issues no Jira ou GitHub, referencie-as.
3. **Revisão**: Marque pelo menos um revisor para avaliar o código. A PR só será validada após a aprovação de pelo menos um revisor.
4. **Validação**: Após a aprovação, a PR pode ser mergeada na branch da sprint atual (`Sprint-X`).

<details>
<summary><h4>Quando for fazer uma Code Review, siga este guia:</h4></summary>

### 1. Entenda o Contexto

**Leia a Descrição do PR:** Antes de começar a revisar o código, leia a descrição do PR para entender o que está sendo alterado e por quê

**Verifique o PBI Relacionado:** Caso a descrição do PR não seja o suficiente para entender os requisitos e as expectativas verifique o PBI relacionado.

### 2. Teste o Código

**Verifique os Testes:** Certifique-se de que os testes existentes estão passando, caso esteja quebrados, relatar e não revisar o PR.

**Execute o Código:** Se possível, baixe e execute o código localmente para ver como ele se comporta.

### 3. Analise o Código

**Leia o Código com Atenção:** Preste atenção à lógica, à clareza e à estrutura do código.

**Considere a Legibilidade:** O código é fácil de ler e entender? Sugira melhorias se necessário.

**Siga as Convenções de Código:** Verifique se o código segue as diretrizes de estilo da equipe.

### 4. Sobre comunicação

**Seja Específico:** Ao apontar problemas, seja específico sobre o que precisa ser corrigido e por quê.

**Use Comentários Claros:** Ao deixar comentários, use uma linguagem clara e amigável.

**Discuta Mudanças:** Se houver desacordos sobre uma implementação, discuta abertamente com o autor do PR.

### 5. Acompanhe as Respostas

**Esteja Disponível para Perguntas:** O autor do PR pode ter dúvidas sobre seus comentários. Esteja disponível para discutir.

### 6. Aprovação e Merge

**Aprovação:** Se tudo estiver correto, aprove o PR.

**Merge:** Siga o processo de merge do time, garantindo que a branch principal permaneça estável.

</details>

> Fazer um bom review de Pull Request (PR) é fundamental para garantir a qualidade do código e a colaboração eficaz entre os membros da equipe.