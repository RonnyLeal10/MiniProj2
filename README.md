# MiniProj2 — Animalec | Tarefa 3.2

## 1. Objetivo do trabalho

O presente trabalho foi desenvolvido no âmbito da unidade curricular de Programação Web Avançada, do Mestrado em Engenharia Informática e Tecnologia Web (UAb/UTAD).

O principal objetivo consistiu na replicação local da aplicação Animalec, apresentada no livro *Desenvolvimento Avançado para a Web*, garantindo o funcionamento integrado do frontend, do backend e da base de dados, bem como a implementação das novas entidades propostas na Tarefa 3.1.

## 2. Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Vue.js 2 | Desenvolvimento do frontend |
| Vuex | Gestão do estado da aplicação |
| Vue Router | Gestão das rotas e navegação |
| Node.js | Ambiente de execução do backend |
| Express.js | Desenvolvimento da API REST |
| MongoDB | Armazenamento de dados |
| Mongoose | Modelação e acesso aos dados |
| JWT | Autenticação |
| Postman | Testes dos endpoints da API |
| Studio 3T | Gestão e importação da base de dados |
| Git e GitHub | Controlo de versões |

## 3. Arquitetura da aplicação

Foi mantida a arquitetura original do Animalec, garantindo a separação entre a interface gráfica, a lógica aplicacional e a persistência dos dados.

```mermaid
flowchart TD
    A[Utilizador / Administrador]
    B[Frontend - Vue.js]
    C[API REST - Node.js e Express]
    D[Mongoose]
    E[(MongoDB - animalec)]

    A <--> B
    B <-->|HTTP / JSON / JWT| C
    C <--> D
    D <--> E
```

O frontend comunica com o backend através de pedidos HTTP à API REST. O backend processa os pedidos, aplica os mecanismos de autenticação e comunica com a base de dados MongoDB através do Mongoose.

## 4. Implementação das novas entidades

Na sequência do trabalho desenvolvido na Tarefa 3.1, foram integradas duas novas entidades na aplicação original: Especialistas e Patrocinadores.

### 4.1. Gestão de Especialistas (Experts)

Foi implementada uma área de administração destinada à gestão de especialistas científicos associados aos grupos de animais existentes na aplicação.

A implementação contemplou:

- Criação do modelo de dados no backend;
- Implementação dos controladores e rotas da API REST;
- Integração com a base de dados MongoDB;
- Criação das interfaces de listagem e dos formulários;
- Integração com os serviços, módulos Vuex e rotas do frontend;
- Associação dos especialistas aos grupos de animais existentes;
- Operações CRUD — criação, consulta, atualização e eliminação.

### 4.2. Gestão de Patrocinadores (Sponsors)

Foi integrada uma área de administração destinada à gestão de patrocinadores associados aos animais da aplicação.

A implementação seguiu a estrutura arquitetural existente no Animalec, contemplando:

- Modelação e persistência dos dados;
- Integração dos controladores e rotas no backend;
- Comunicação entre o frontend e a API REST;
- Interfaces de gestão de patrocinadores;
- Associação dos patrocinadores aos animais.

A integração destas duas entidades permitiu dar continuidade ao trabalho de prototipagem desenvolvido na Tarefa 3.1, passando para uma implementação funcional com persistência de dados.

## 5. Replicação da base de dados original

Para garantir o funcionamento da aplicação com os dados originais, foi utilizada a ferramenta Studio 3T para estabelecer a ligação à base de dados disponibilizada pelo docente e ao servidor MongoDB local.

Os dados foram importados para a base de dados local `animalec`, preservando os registos anteriormente desenvolvidos para as novas entidades.

A base de dados local contempla as seguintes coleções:

- `animals`
- `experts`
- `questions`
- `quizzes`
- `sponsors`
- `users`
- `users_animalec`

Esta abordagem permite executar a aplicação localmente, sem depender de uma ligação permanente à base de dados remota.

## 6. Testes da API REST

Foram realizados testes através do Postman para validar a comunicação com o backend e o mecanismo de autenticação.

| Método | Endpoint | Objetivo | Resultado |
|---|---|---|---|
| POST | `/auth` | Autenticação do administrador e obtenção do token JWT | 200 OK |
| GET | `/animals` | Consulta de animais utilizando o token de autenticação | 200 OK |
| GET | `/users` | Consulta dos utilizadores | Sucesso |

Os testes permitiram confirmar o funcionamento da API REST, da autenticação e da comunicação com a base de dados.

## 7. Problemas encontrados e soluções implementadas

### 7.1. Compatibilidade com o Node.js

Durante a execução do backend, foi identificada uma incompatibilidade entre uma dependência antiga do projeto e o Node.js 26, relacionada com a utilização de `SlowBuffer`.

Para resolver este problema, foi criado o ficheiro `node-compat.js` e configurado o script de arranque no `package.json`.

Desta forma, a correção é aplicada automaticamente através do comando `npm start`.

### 7.2. Correção da gestão de utilizadores

Durante os testes do frontend, verificou-se que a tabela de utilizadores não apresentava os registos existentes, apesar de a API devolver corretamente os dados.

Após a análise do erro através das ferramentas de desenvolvimento do navegador, foi identificada a ausência da constante `SET_USERS` no ficheiro `user.constants.js`.

A correção consistiu na inclusão da seguinte constante:

```javascript
export const SET_USERS = "setUsers";
```

Esta alteração permitiu restabelecer a comunicação entre o módulo Vuex e a interface de gestão de utilizadores.

### 7.3. Atualização das dependências

Foi realizada uma análise das dependências do backend através do comando `npm audit`.

Posteriormente, foi executado o comando:

```powershell
npm audit fix
```

Os resultados obtidos foram os seguintes:

| Indicador | Resultado |
|---|---:|
| Vulnerabilidades iniciais | 24 |
| Vulnerabilidades após atualização | 2 |
| Vulnerabilidades eliminadas | 22 |
| Redução percentual | 91,7% |

As duas vulnerabilidades restantes estão associadas ao Mongoose e ao Nodemailer.

Optou-se por não realizar atualizações forçadas, uma vez que estas implicariam alterações significativas nas versões das bibliotecas, podendo comprometer a compatibilidade com o projeto original.

Após as atualizações, foram novamente realizados testes funcionais à aplicação.

## 8. Resultados obtidos

A implementação e os testes realizados permitiram validar:

- A execução local do frontend e do backend;
- A ligação à base de dados MongoDB;
- A autenticação do administrador;
- A consulta, adição e edição de animais;
- A gestão de utilizadores;
- A gestão de especialistas;
- A gestão de patrocinadores;
- A consulta de perguntas e quizzes;
- O encerramento da sessão.

O resultado final consiste numa versão funcional do Animalec, integrada com as novas entidades propostas na Tarefa 3.1 e preparada para execução em ambiente académico local.


## Pré-requisitos

- Node.js e npm instalados.
- MongoDB instalado e em execução.
- Base de dados original do Animalec importada para a base de dados local `animalec`.

## Iniciar o Back-end

Abrir um terminal na pasta principal do projeto e aceder à pasta do backend:

```powershell
cd Back-end_fca_webbook2-master\fca_webbook2-master
```

Instalar as dependências:

```powershell
npm install
```

Iniciar o servidor:

```powershell
npm start
```

O backend ficará disponível em:

http://localhost:8080

A ligação à base de dados MongoDB é efetuada através de:

```text
mongodb://localhost:27017/animalec
```

O projeto inclui o ficheiro `node-compat.js`, que permite contornar uma incompatibilidade de uma dependência antiga com o Node.js 26. Esta correção é aplicada automaticamente através do comando `npm start`, não sendo necessária qualquer configuração adicional do script de arranque.

## Iniciar o Front-end

Abrir um novo terminal na pasta principal do projeto e aceder à pasta do frontend:

```powershell
cd Front-end_Animalec-master
```

Instalar as dependências:

```powershell
npm install
```

Iniciar o servidor de desenvolvimento:

```powershell
$env:NODE_OPTIONS="--openssl-legacy-provider"; npm run serve
```

Aceder ao endereço apresentado no terminal através do navegador.

## Credenciais de acesso local

- **Administrador:** admin
- **Password:** 1234

Estas credenciais destinam-se exclusivamente ao ambiente local de demonstração.

## Validação do projeto

Após a atualização das dependências, foram testadas com sucesso as seguintes funcionalidades:

- Autenticação do administrador;
- Consulta, adição e edição de animais;
- Gestão de utilizadores;
- Gestão de especialistas (Experts);
- Gestão de patrocinadores (Sponsors);
- Consulta de perguntas e quizzes;
