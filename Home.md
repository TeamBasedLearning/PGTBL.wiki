# Plano de Gameficação

## 1. Introdução

### 1.1 Contexto

O mercado de engenharia exige algumas competências que devem ser enfatizadas, entre elas destacam-se: capacidade de trabalho em equipe, análise de dados, resolução de problemas reais. As metodologias ativas de aprendizagem tem como objetivo preencher essas lacunas que o mercado exige dos alunos, entre elas temos o “Team-Base Learning” (TBL) que é uma metodologia de aprendizagem colaborativa e o “Problem-Based Learning” (PBL) que é mais focada na resolução de problemas complexos com um toque ainda na abordagem pedagógica de ensino tradicional.

A abordagem de aprendizado baseada em problema ou PBL é uma abordagem pedagógica dentro dos paradigmas de aprendizagem construtiva e social, pelo qual os alunos colaboram para resolver problemas específicos e complexos com ajuda de seminários e aulas. Já o TBL implementa o construtivismo que dá ênfase no papel do aluno como mestre de suas próprias experiências educacionais. Eles saem de agente passivo do conhecimento para um agente ativo.

Aprendizagem baseada em equipe ou TBL é uma estratégia de ensino aprendizagem colaborativa que se concentra em um ciclo de três passos:

* **Preparação**: Basicamente a(o) professor(a) irá disponibilizar de artigos, exercícios e livros para estudo que será a preparação para a avaliação;

* **Avaliações em classe**: A primeira avaliação é individual e a segunda em grupo para testar o conhecimento adquirido na preparação cada um com seu respectivo peso;

* **Pequeno projeto centrado na aplicação**: Aplicar todo o conhecimento adquirido em um contexto real do tópico proposto.

Neste trabalho teremos um foco maior na gameficação da metodologia TBL, mais especificamente na parte de preparação dessa metodologia.

A gamificação é a habilidade de derivar todos os elementos divertidos e envolventes encontrados em jogos e aplicá-los a atividades reais ou produtivas.

### 1.2 Objetivo

O objetivo deste trabalho é a gamificação da fase de preparação dessa metodologia ativa de aprendizado com foco na ferramenta PGTBL para engajar os estudantes a se prepararem para as avaliações que se segue na metodologia. Temos como objetivos específicos:

* Estudar o contexto do Team Based Learning;
* Especificar os requisitos da gamificação;
* Desenvolver a gameficação.

### 1.3 Público-alvo

#### 1.3.1 Usuário professor

| | |
|-|-|
|**Descrição:**|Pessoas que busca melhorar o ensino e a forma de avaliação das escolas e universidades.|
|**Responsabilidade:**|Gerenciamento das disciplinas e alunos usando o sistema. O professor também é responsável por criar e gerenciar listas e avaliações. Tem o papel de facilitador dentro da metodologia.|
|**Critérios:**|Permite que os alunos possam aprender de uma maneira mais ativa e colaborativa.|
|**Envolvimento:**|Alto|

#### 1.3.2 Usuário monitor

| | |
|-|-|
|**Descrição:**|Alunos ou professores que buscam ajudar na aplicação do TBL dentro da plataforma.|
|**Responsabilidade:**|Gerenciar questões da lista de exercícios, arquivos da disciplina e das sessões de TBL, tirar dúvidas, entre outras.|
|**Critérios:**|Permite que os alunos possam aprender de uma maneira mais ativa e colaborativa.|
|**Envolvimento:**|Médio|

#### 1.3.3 Usuário aluno

| | |
|-|-|
|**Descrição:**|Pessoas que queiram aprender e se preparar para o mercado de trabalho de forma colaborativa e não competitiva|
|**Responsabilidade:**|Se preparar e fazer todas as atividades relacionadas ao TBL.|
|**Critérios:**|Aprender as disciplinas e se sentir preparado para atuar no mercado.|
|**Envolvimento:**|Alto|

## 2. Estrutura da Gameficação

### 2.1 Tema


### 2.2 Ações dos jogadores
### 2.3 Regras
### 2.4 Mecânicas e Técnicas
### 2.5 Sistema de Recompensas

## 3. Fases da Gameficação

### 3.1 Descoberta (Discovery)
### 3.2 Entrada (Onboarding)
### 3.3 Dia-a-Dia (Scaffolding)
### 3.4 Saída (The Endgame)

## 4. Desenvolvimento

### 4.1 Definição das Ferramentas, linguagens e Infraestrutura

#### 4.1.1 Ferramentas

|Ferramenta|Descrição|
|:--------:|:--------|
|Git|Ferramenta utilizada para o controle e versionamento do código|
|GitHub|Plataforma onde será hospedado o repositório do código da aplicação|
|Zenhub|Plugin para criação do kanban de projeto, e outras ferramentas agil no github|
|Travis CI|Ferramenta responsável por realizar a integração contínua das funcionalidades realizadas|
|Codacy|Ferramenta para cobertura de testes e análise estática de código, usado para coletar métricas e melhorar a qualidade do código|
|Docker|Ferramentas responsáveis por criar um ambientes de desenvolvimento e produção|
|Octalysis|Framework criado por [Yu-kai Chou](https://yukaichou.com/gamification-expert/) após mais de 10 anos de pesquisa e estudo da Gamification|

### 4.2 Conteúdos multimídia

Todo conteúdo de multimídia está dentro da pasta static de cada app do django.

![organizacao](https://user-images.githubusercontent.com/14116020/44312142-d6a9b400-a3c9-11e8-91aa-b5efb1d0dd03.png)

### 4.3 Instalação e Contribuição

Todo o processo de instalação e contribuição se encontra no documento: https://victorarnaud.github.io/PGTBL/contribuicao/install/

### 4.3 Metodologia de desenvolvimento

A metodologia de desenvolvimento será uma mistura da métodologia ágil SCRUM com algumas práticas do XP.

#### 4.3.1 SCRUM

No SCRUM utilizaremos histórias de usuário granularizadas com critérios de aceitação para o desenvolvimento do mesmo. Os rituais como daily, retrospectiva e revisão serão feitos porém não documentados e as sprints serão de 1 semana.

#### 4.3.2 XP

Como práticas do XP apenas adotaremos a Integração continua e a refatoração.

## 5. Deploy e Arquitetura

### 5.1 Arquitetura

A arquitetura do software é baseada no padrão arquitetura MVT do Framework Django

![Arquitetura](https://user-images.githubusercontent.com/14116020/38155355-b1b6269c-344d-11e8-82a2-dcb89ed534f4.png)

1 - O web client (navegador) manda uma requisição para o web server (Nginx) com o protocolo HTTP.

2 - Os arquivos estáticos armazenados no sistema de arquivos, como CSS, JavaScript, Imagens e documentos PDF, podem ser processados diretamente pelo web server (Nginx).

3 - A parte dinâmica é delegada ao servidor de aplicativos WSGI (Web Server Gateway Interface) do django, no caso o gunicorn que é um servidor WSGI para Unix feito em python puro, ele irá converter solicitações HTTP recebidas do servidor em chamadas python em colaboração com o framework django que irá ter um arquivo chamado urls.py que diz ao nginx qual código deverá ser executado de acordo com o path e código HTTP recebido, através de proxy reverso será feito o redirecionamento inicial do Nginx com o servidor da aplicação, ou seja, o proxy reverso irá funcionar como uma ponte de ligação entre o nginx e o django através do gunicorn.

4 - Dentro do django a requisição recebida pelo web server é mapeado para uma view especifica através das urls, a view pede dados a modelo, a model pega os dados do banco de dados postgresql e retorna a view, a view seleciona o template e fornece os dados, com isso o template é preenchido e devolvido a view, a view devolve o template como resposta ao web server.

5 - O web server (nginx) retorna a resposta para o web client (navegador)

O projeto será implementado utilizando o framework Django na versão 2.0. O django utiliza-se do MVT (Model-View-Template) como uma adaptação do MVC (Model-View-Controller), o que muda é que a view do MVC virou template do MVT e a controller do MVC virou view do MVT, nas views utilizaremos as Classe Based Views. Esse framework fará comunicação com o banco de dados Postgresql e o servidor nginx.

### 5.2 Deploy

O deploy da aplicação não será realizado, pois como se trata de um trabalho de conclusão de curso até a apresentação do TCC 2 não pode haver código de outras pessoas no repositório oficial, onde foi implementado um processo de integração contínua e deploy contínuo. Porém assim que finalizado o TCC será feito um merge das modificações desse fork e colocadas no ar junto das outras funcionalidades do software.

### 5.3 Outras informações

Para mais informações do software acesse: https://victorarnaud.github.io/PGTBL/