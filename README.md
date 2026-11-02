# Sistema de Lanchonete

Aplicativo desenvolvido em React Native para o gerenciamento de uma lanchonete, com controle de pedidos, mesas, funcionários, cardápio e do fluxo de produção na cozinha.

> Projeto final da disciplina de Soluções Mobile do curso Técnico em Informática (Colégio SATC).

**Integrantes:** Gustavo Budny, João Gabriel e Kaiki Mariano

## Objetivo

Otimizar o atendimento em lanchonetes integrando garçom, cozinha e gerente, trazendo mais organização, controle e agilidade no processamento dos pedidos.

## Funcionalidades

### Cozinha
- Visualização dos pedidos recebidos
- Atualização do status dos pedidos

### Garçom
- Visualização das mesas (ocupadas ou livres)
- Registro de pedidos
- Edição de pedidos
- Controle do status das mesas

### Gerente
- Cadastro, edição e exclusão de funcionários
- Gerenciamento geral das mesas
- Acompanhamento das operações da lanchonete

## Tecnologias

- React Native
- Expo
- JavaScript
- Firebase Authentication
- Firebase Firestore
- React Navigation

## Como rodar

1. Clone o repositório:

   ```bash
   git clone https://github.com/1kaiki/Sistema_Lanchonete.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd Sistema_Lanchonete/Projeto-Mobile
   ```

3. Instale as dependências:

   ```bash
   npm install
   ```

4. Execute o projeto:

   ```bash
   npx expo start
   ```

## Configuração do Firebase

O projeto usa o Firebase para armazenar e gerenciar os dados. Configure as credenciais no arquivo `Projeto-Mobile/Services/FirebaseConfig.js` com as informações do seu projeto criado no Firebase Console.
