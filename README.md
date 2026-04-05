# Superbadge: Flow Error Handling

Projeto Salesforce DX com os metadados essenciais utilizados para concluir o superbadge `Superbadge: Flow Error Handling` no Trailhead.

Autor: Leandro da Silva Stampini

## Visao geral

Este repositorio foi preparado para publicar somente o conteudo estritamente necessario para representar a solucao do desafio, com foco em organizacao, rastreabilidade e facilidade de validacao.

## Conteudo incluido

- Flow `Opportunities for Main Stage Analytics`
- Flow `Consent Capture for Main Stage Analytics`
- Flow `New Account Contact`
- Flow `Flow Pro Error Messaging`
- Objeto customizado `Error_Log__c`
- Imagens de apoio em `docs/imagens`
- Workflow minimo de GitHub Actions para validar a estrutura do projeto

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

## O que foi ajustado para passar no superbadge

### Caso 4014

Flow: `Opportunities for Main Stage Analytics`

Ajustes realizados:

- Validacao adicionada no campo `Close Date`
- Formula utilizada: `Today() < {!ops_Close_Date}`
- Mensagem de erro exibida ao usuario quando a data informada nao esta no futuro
- Flow mantido ativo

Arquivo relacionado:

- `force-app/main/default/flows/Opportunities_for_Main_Stage_Analytics.flow-meta.xml`

### Caso 4021

Flow: `Consent Capture for Main Stage Analytics`

Ajustes realizados:

- `faultConnector` adicionado ao elemento `Create Contact Point Type Consent`
- Em caso de falha, o flow chama o subflow `Flow Pro Error Messaging`
- Parametros enviados ao subflow:
- `UserEmail = $User.Email`
- `FaultMessage = $Flow.FaultMessage`
- Tela de erro adicionada ao usuario
- Componente Display Text com API Name `Error_Display`
- Flow mantido ativo

Arquivos relacionados:

- `force-app/main/default/flows/Consent_Capture_for_Main_Stage_Analytics.flow-meta.xml`
- `force-app/main/default/flows/Flow_Pro_Error_Messaging.flow-meta.xml`

### Caso 4036

Flow: `New Account Contact`

Ajustes realizados:

- `faultConnector` adicionado ao elemento `Create Contact`
- Elemento `Roll Back Records` incluido para desfazer a transacao quando a criacao do contato falha
- Registro de erro criado no objeto `Error_Log__c`
- Tela de erro adicionada para o usuario
- Componente Display Text com API Name `User_Error_Display`
- Retorno configurado para a tela `New Account Contact`
- Flow mantido ativo

Arquivos relacionados:

- `force-app/main/default/flows/New_Account_Contact.flow-meta.xml`
- `force-app/main/default/objects/Error_Log__c/Error_Log__c.object-meta.xml`
- `force-app/main/default/objects/Error_Log__c/fields/Current_Record__c.field-meta.xml`
- `force-app/main/default/objects/Error_Log__c/fields/Error_Date__c.field-meta.xml`
- `force-app/main/default/objects/Error_Log__c/fields/Message__c.field-meta.xml`

## Imagens

As imagens de apoio visual foram mantidas em:

- `docs/imagens/badge.png`
- `docs/imagens/complete.png`
- `docs/imagens/five_ranger.png`
- `docs/imagens/mascote.png`
- `docs/imagens/salesforce.png`

## Validacao local

Pre-requisito:

- Salesforce CLI instalada

Comandos uteis:

```bash
sf --version
sf project deploy start --source-dir force-app --target-org <alias-da-org>
```

## Publicacao

Repositorio de destino informado:

- https://github.com/stampini81/superbadge-flow-error-handling

## Licenca

Este projeto esta licenciado sob os termos da licenca MIT. Consulte o arquivo `LICENSE` para mais detalhes.
