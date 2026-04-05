# Superbadge: Flow Error Handling

![Salesforce](docs/imagens/salesforce.png)

Implementacao em Salesforce DX com os metadados essenciais usados para concluir o superbadge `Superbadge: Flow Error Handling` no Trailhead.

Autor: Leandro da Silva Stampini

## Visao geral

Este repositorio foi organizado para manter apenas o necessario para reproduzir a solucao do desafio, facilitando estudo, validacao e deploy para uma org Salesforce configurada para o superbadge.

![Badge](docs/imagens/badge.png)

## Estrutura do projeto

```text
.
|-- .github/
|   `-- workflows/
|       `-- ci.yml
|-- docs/
|   `-- imagens/
|-- force-app/
|   `-- main/
|       `-- default/
|           |-- flows/
|           `-- objects/
|               `-- Error_Log__c/
|-- .forceignore
|-- .gitignore
|-- LICENSE
|-- README.md
`-- sfdx-project.json
```

## O que este projeto resolve

Este projeto contem os ajustes necessarios para os tres casos cobrados no superbadge:

1. impedir oportunidades com `Close Date` no passado
2. tratar falhas no flow de consentimento com notificacao e tela de erro
3. impedir criacao incorreta de oportunidade quando o contato falha, fazendo rollback e registrando erro

## Arquivos principais

- `force-app/main/default/flows/Opportunities_for_Main_Stage_Analytics.flow-meta.xml`
- `force-app/main/default/flows/Consent_Capture_for_Main_Stage_Analytics.flow-meta.xml`
- `force-app/main/default/flows/Flow_Pro_Error_Messaging.flow-meta.xml`
- `force-app/main/default/flows/New_Account_Contact.flow-meta.xml`
- `force-app/main/default/objects/Error_Log__c/Error_Log__c.object-meta.xml`
- `force-app/main/default/objects/Error_Log__c/fields/Current_Record__c.field-meta.xml`
- `force-app/main/default/objects/Error_Log__c/fields/Error_Date__c.field-meta.xml`
- `force-app/main/default/objects/Error_Log__c/fields/Message__c.field-meta.xml`

## Como executar este projeto

### 1. Clonar o repositorio

```bash
git clone https://github.com/stampini81/superbadge-flow-error-handling.git
cd superbadge-flow-error-handling
```

### 2. Ter uma org valida para o superbadge

Voce precisa usar a org especial do superbadge criada a partir do link fornecido no Trailhead. Uma org comum ou playground reutilizado pode fazer a verificacao falhar.

Antes de continuar, confirme:

- a org foi criada especificamente para `Superbadge: Flow Error Handling`
- voce consegue entrar nela pelo navegador
- essa mesma org esta conectada ao Trailhead como org do desafio

![Mascote](docs/imagens/mascote.png)

### 3. Instalar e validar o Salesforce CLI

Confirme se o Salesforce CLI esta instalado:

```bash
sf --version
```

Se o comando responder com a versao da CLI, o ambiente esta pronto.

### 4. Autenticar a org no Salesforce CLI

Exemplo com login web:

```bash
sf org login web --alias flow-superbadge-org --instance-url https://login.salesforce.com
```

Depois da autenticacao, valide se a org ficou disponivel:

```bash
sf org list
```

### 5. Fazer o deploy dos metadados

```bash
sf project deploy start --source-dir force-app --target-org flow-superbadge-org
```

Se quiser usar outro alias, basta trocar `flow-superbadge-org` pelo nome da sua org autenticada.

### 6. Confirmar que os flows estao disponiveis

Apos o deploy, abra a org e revise os flows em `Setup > Flows`.

Voce deve encontrar estes flows:

- `Opportunities for Main Stage Analytics`
- `Consent Capture for Main Stage Analytics`
- `Flow Pro Error Messaging`
- `New Account Contact`

Tambem confirme a existencia do objeto customizado `Error Log`.

## Passo a passo para passar no desafio

### Caso 4014

Flow: `Opportunities for Main Stage Analytics`

O objetivo desse caso e impedir que oportunidades sejam criadas com data passada.

O que precisa existir no flow:

- validacao no campo `Close Date`
- formula `Today() < {!ops_Close_Date}`
- mensagem de erro para orientar o usuario
- flow ativo

Resultado esperado:

- se o usuario informar uma data passada, o proprio flow bloqueia o avancar da tela
- se a data estiver no futuro, o processo continua normalmente

### Caso 4021

Flow: `Consent Capture for Main Stage Analytics`

O objetivo desse caso e melhorar o tratamento de erro quando a criacao do consentimento falha.

O que precisa existir no flow:

- `faultConnector` no elemento `Create Contact Point Type Consent`
- chamada do subflow `Flow Pro Error Messaging`
- envio de `UserEmail = $User.Email`
- envio de `FaultMessage = $Flow.FaultMessage`
- tela de erro para o usuario
- componente Display Text com API Name `Error_Display`
- flow ativo

Resultado esperado:

- se ocorrer falha, o usuario nao fica sem retorno
- o flow pro recebe informacao util sobre o erro
- a execucao trata a falha de forma controlada

### Caso 4036

Flow: `New Account Contact`

O objetivo desse caso e impedir que uma oportunidade fique criada quando a criacao do contato falha.

O que precisa existir no flow:

- `faultConnector` no elemento `Create Contact`
- elemento `Roll Back Records`
- criacao de registro no objeto `Error_Log__c`
- tela de erro para o usuario
- componente Display Text com API Name `User_Error_Display`
- retorno para a tela `New Account Contact`
- flow ativo

Resultado esperado:

- se o contato falhar, a oportunidade nao permanece criada incorretamente
- a transacao e revertida
- o erro fica registrado
- o usuario recebe uma mensagem clara e pode tentar novamente

![Complete](docs/imagens/complete.png)

## Como validar no Trailhead

Depois do deploy:

1. abra o Trailhead
2. confirme que a org conectada e a mesma org autenticada no CLI
3. abra a pagina do superbadge
4. execute a verificacao de cada caso
5. se algum passo falhar, revise o flow correspondente antes de rodar a verificacao novamente

Uma boa pratica e validar manualmente dentro da org antes de clicar em `Verify`.

## Workflow do projeto

O arquivo [`.github/workflows/ci.yml`](.github/workflows/ci.yml) foi mantido propositalmente simples. Ele valida a estrutura basica do projeto e garante que o repositorio tenha os arquivos fundamentais esperados.

![Five Ranger](docs/imagens/five_ranger.png)

## Licenca

Este projeto esta licenciado sob os termos da licenca MIT. Consulte o arquivo `LICENSE` para mais detalhes.
