# 🛠️ Guia de Configuração do Oracle Autonomous Database (ADB)

Este guia detalha os passos para configurar o acesso ao Oracle Autonomous Database (ADB) para o projeto, utilizando o *wallet* e as credenciais fornecidas.

<details>
<summary>:camera: GIF</summary>
![idea64_mvZjsZpJZR](https://github.com/user-attachments/assets/bc146d3b-d751-40bc-ac8d-39e722fd919a)
</details>

## 1\. Configuração do *Wallet* de Acesso

O *wallet* contém as informações de conexão necessárias para que a aplicação se comunique com o banco de dados de forma segura.

1.  **Descompactar o *Wallet***:
      * Descompacte o arquivo `Wallet_radarius.zip` que você recebeu.
2.  **Mover para o Projeto**:
      * Cole a pasta inteira para dentro da pasta de **recursos do Java** do projeto (`/src/main/resources/`).

-----

## 2\. Configuração das Variáveis de Ambiente (`.env`)

As credenciais e o caminho do *wallet* são configurados via variáveis de ambiente.

1.  **Criar o Arquivo `.env`**:

      * Utilize o arquivo modelo `.env.example` para criar um novo arquivo chamado **`.env`** na raiz do seu projeto.

2.  **Preencher Credenciais**:

      * Preencha as variáveis abaixo com o **nome de usuário** e a **senha** fornecidos pelo administrador do banco de dados:
        ```env
        DATABASE_USERNAME=<seu_usuario_adb>
        DATABASE_PASSWORD=<sua_senha_adb>
        ```

3.  **Configurar o Caminho do *Wallet***:

      * Copie o **caminho absoluto** da pasta do *wallet* que você moveu na **Etapa 1.2**.

      * Cole este caminho na variável `WALLET_DIR`:

        ```env
        # Exemplo (o caminho real pode variar):
        WALLET_DIR=/caminho/completo/ate/a/pasta/src/main/resources/Wallet_radarius
        WALLET_DIR=C:/caminho/completo/ate/a/pasta/src/main/resources/Wallet_radarius
        ```

    > ⚠️ **Importante**: O caminho deve apontar para a **pasta** que contém os arquivos do *wallet*, e não para um arquivo específico. E lembre-se de usar somente a barra convencional "/" no caminho do arquivo. A barra invertida "\" não é aceita nesse processo.

-----

## 3\. Configuração de Execução no IntelliJ IDEA

Para que a aplicação leia as variáveis configuradas no `.env`, precisamos configurar o ambiente de execução.

1.  **Abrir Configurações de Execução**:
      * No IntelliJ IDEA, vá para **Run** \> **Edit Configurations...**.
2.  **Criar Nova Configuração**:
      * Clique no botão **+** (Adicionar Nova Configuração) e escolha **Application** (ou localize a configuração existente para `RadariusApplication`).
3.  **Definir a Classe Principal**:
      * Certifique-se de que o campo **Main class** esteja apontando para a classe principal da aplicação: `data.denarius.radarius.RadariusApplication`.
4.  **Apontar para as Variáveis de Ambiente**:
      * Na seção **Environment**, você precisará garantir que as variáveis do `.env` sejam carregadas.
          * **Se estiver usando um plugin como *DotEnv***: Aponte o plugin para o arquivo `.env`.
          * **Se estiver configurando manualmente**: Clique no ícone de pasta/caminho ao lado do campo **Environment variables** para definir as chaves (`DATABASE_USERNAME`, `DATABASE_PASSWORD`, `WALLET_DIR`) e seus respectivos valores do `.env` (esta abordagem é menos recomendada se você tiver o *DotEnv*).
      * 
5.  **Salvar**:
      * Clique em **Apply** e depois em **OK**.

-----

## 4\. Teste Final

1.  **Rodar a Aplicação**:
      * Execute a configuração que você acabou de criar.
2.  **Verificar o *Log***:
      * Acompanhe o *log* de inicialização. Se o *log* não apresentar erros de conexão ao banco de dados e a aplicação **iniciar com sucesso**, a configuração está pronta\! 🎉

<!-- end list -->

```
# Log de Sucesso (exemplo)
... Started RadariusApplication in X seconds ...
```

**Parabéns\!** Você configurou o acesso ao Oracle ADB e está pronto para desenvolver. 🚀