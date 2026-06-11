# LabReserva

[![Docker Build CI](https://github.com/Camillaherreraa/labreserva/actions/workflows/docker-build.yml/badge.svg)](https://github.com/Camillaherreraa/labreserva/actions/workflows/docker-build.yml)

Sistema web para reserva de laboratórios acadêmicos, desenvolvido como projeto final da disciplina de DevOps.

## Sobre o projeto

O **LabReserva** é uma aplicação web criada para auxiliar no gerenciamento de reservas de laboratórios em uma instituição de ensino.

A proposta do sistema surgiu a partir da necessidade de organizar melhor o uso dos laboratórios acadêmicos, evitando conflitos de horário, reservas duplicadas e falta de controle sobre os agendamentos.

Com o LabReserva, o usuário consegue selecionar um laboratório, escolher uma data, visualizar os horários disponíveis e realizar uma reserva. Após a reserva ser cadastrada, aquele horário deixa de aparecer como disponível para o mesmo laboratório e data, evitando conflitos de agendamento.

## Problema que o sistema resolve

Em muitas instituições de ensino, o controle de uso dos laboratórios ainda pode ser feito de forma manual, por mensagens, planilhas ou anotações. Esse processo pode gerar problemas como:

* Dois professores reservando o mesmo laboratório no mesmo horário;
* Dificuldade para visualizar horários disponíveis;
* Falta de organização das reservas;
* Perda de informações importantes sobre os agendamentos;
* Ausência de uma ferramenta centralizada para consulta e controle.

O **LabReserva** busca resolver esse problema com uma aplicação simples, funcional e centralizada.

## Funcionalidades

* Listagem de laboratórios disponíveis;
* Seleção de data para reserva;
* Exibição dos horários disponíveis;
* Cadastro de reserva com nome, e-mail, disciplina, laboratório, data e horário;
* Bloqueio automático de horários já reservados;
* Listagem das reservas cadastradas;
* Persistência das reservas em banco de dados SQLite;
* Interface web simples e objetiva.

## Tecnologias utilizadas

O projeto foi desenvolvido utilizando as seguintes tecnologias:

* Python;
* Flask;
* SQLite;
* HTML;
* CSS;
* JavaScript;
* Docker;
* Git;
* GitHub;
* GitHub Actions.

## Estrutura do projeto

```bash
labreserva/
│
├── app/
│   ├── app.py
│   ├── database.py
│   ├── requirements.txt
│   ├── .env.example
│   └── templates/
│       └── index.html
│
├── .github/
│   └── workflows/
│       └── docker-build.yml
│
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

## Pré-requisitos

Para rodar o projeto na sua máquina, é necessário ter instalado:

* Git;
* Docker Desktop;
* Python 3.11 ou superior, caso deseje rodar sem Docker;
* Visual Studio Code, opcional, mas recomendado.

## Como clonar o repositório

No terminal, execute:

```bash
git clone https://github.com/Camillaherreraa/labreserva.git
```

Depois, entre na pasta do projeto:

```bash
cd labreserva
```

## Como rodar o projeto com Docker

Esta é a forma recomendada para executar o projeto, pois o Docker prepara o ambiente da aplicação de maneira padronizada.

### 1. Verificar se o Docker está instalado

Execute:

```bash
docker --version
```

Se aparecer a versão do Docker, significa que ele está instalado corretamente.

### 2. Construir a imagem Docker

Na pasta principal do projeto, execute:

```bash
docker build -t labreserva .
```

### 3. Executar o container

Execute:

```bash
docker run -p 5000:5000 labreserva
```

### 4. Acessar o sistema

Abra o navegador e acesse:

```bash
http://localhost:5000
```

ou:

```bash
http://127.0.0.1:5000
```

### Observação sobre conflito de porta

Caso a porta `5000` já esteja sendo usada por outro processo, execute o container em uma porta alternativa:

```bash
docker run -p 5001:5000 labreserva
```

Nesse caso, acesse:

```bash
http://localhost:5001
```

ou:

```bash
http://127.0.0.1:5001
```

A lógica do comando é:

```bash
docker run -p PORTA_DO_COMPUTADOR:PORTA_DO_CONTAINER labreserva
```

Exemplo:

```bash
docker run -p 5001:5000 labreserva
```

Nesse exemplo, a aplicação continua rodando na porta `5000` dentro do container, mas será acessada pela porta `5001` no computador.

## Como rodar o projeto localmente sem Docker

Também é possível executar o projeto diretamente com Python.

### 1. Criar o ambiente virtual

Na pasta principal do projeto, execute:

```bash
python -m venv .venv
```

### 2. Ativar o ambiente virtual

No Windows PowerShell, execute:

```bash
.\.venv\Scripts\Activate.ps1
```

Caso o PowerShell bloqueie a ativação do ambiente virtual, execute o comando abaixo uma vez:

```bash
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Depois tente ativar novamente:

```bash
.\.venv\Scripts\Activate.ps1
```

### 3. Instalar as dependências

Execute:

```bash
python -m pip install -r app\requirements.txt
```

### 4. Rodar a aplicação

Entre na pasta `app`:

```bash
cd app
```

Execute o arquivo principal:

```bash
python app.py
```

### 5. Acessar no navegador

Abra o navegador e acesse:

```bash
http://localhost:5000
```

ou:

```bash
http://127.0.0.1:5000
```

## Como testar o funcionamento

Após abrir o sistema no navegador:

1. Digite o nome do professor;
2. Digite o e-mail;
3. Digite a disciplina;
4. Escolha um laboratório;
5. Escolha uma data;
6. Selecione um horário disponível;
7. Clique para realizar a reserva;
8. Veja a reserva aparecer na lista de reservas cadastradas;
9. Recarregue a página;
10. Confira se a reserva continua salva;
11. Tente reservar o mesmo laboratório, na mesma data e no mesmo horário.

O sistema deve impedir reservas duplicadas para o mesmo laboratório, data e horário.

## GitHub Actions

O projeto possui uma esteira de automação com **GitHub Actions**.

O workflow está localizado em:

```bash
.github/workflows/docker-build.yml
```

Essa automação executa o build da imagem Docker automaticamente a cada push no repositório, ajudando a validar se a aplicação consegue ser construída corretamente em um ambiente externo.

O status do workflow pode ser acompanhado pelo selo exibido no topo deste README.

## Boas práticas aplicadas

O projeto utiliza boas práticas relacionadas ao ciclo de vida de desenvolvimento e à cultura DevOps, incluindo:

* Uso de Git e GitHub para controle de versão;
* Uso de `.gitignore` para evitar o envio de arquivos desnecessários;
* Uso de `.dockerignore` para otimizar o contexto de build do Docker;
* Uso de `requirements.txt` para listar as dependências da aplicação;
* Uso de Docker para containerização;
* Uso de GitHub Actions para automação do build;
* Separação entre interface, lógica da aplicação e banco de dados;
* Uso de banco SQLite para persistência das reservas;
* Uso de arquivo `.env.example` como modelo para variáveis de ambiente;
* Não envio de arquivos sensíveis, como `.env`, para o repositório.

## Controle de versão

O projeto foi versionado com Git e hospedado no GitHub.

O histórico de commits registra a evolução do desenvolvimento, incluindo criação da aplicação, ajustes no backend, interface, Dockerfile, workflow de CI/CD e documentação.

## Membros da equipe

* Amanda Victoria Araujo de Souza — Matrícula: 01698446
* Camilla Wanderley de Almeida Herrera — Matrícula: 01675618
* João Pedro Costa Lira — Matrícula: 01710065

## Status do projeto

Projeto desenvolvido para a avaliação AV2 da disciplina de DevOps.

A aplicação está funcional e permite o cadastro, listagem e controle de reservas de laboratórios acadêmicos.
