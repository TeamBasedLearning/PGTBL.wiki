# Plano de Gameficação

## Histórico de Revisão

| Data | Versão | Descrição | Autores |
| ---  |  ---   |  ---  |  ---  |
|23/09/2018|0.0.1|Criação do documento|Mariana Mendes|
|23/09/2018|0.0.2|Adição do tópicos 1 e 2|Mariana Mendes|
|26/09/2018|0.0.3|Adição dos tópicos 3, 4 e 5|Victor Arnaud|
|30/09/2018|0.0.4|Adição do tópico 6|Laércio Silva|
|02/10/2018|1.0.0|Finalizando documento e adicionando octalysis do pgtbl|Victor Arnaud|
|04/10/2018|1.0.1|Correções de português|Mariana de Souza Mendes|
|04/10/2018|1.0.1|Adição do tipo de jogadores|Mariana de Souza Mendes|
|04/10/2018|1.0.2|Atualização de técnicas Black Hat|Luciano Almeida|

## Sumário

* [Introdução](#introducao)
* [Estrutura da Gameficação](#estrutura)
* [Fases da Gameficação](#jornada)
* [Desenvolvimento](#desenvolvimento)
* [Arquitetura](#arquitetura)
* [Infraestrutura de TI](#infraestrutura)

<a name="introducao"></a>
## 1. Introdução

### 1.1 Contexto

O mercado de engenharia exige algumas competências que devem ser enfatizadas, entre elas destacam-se: capacidade de trabalho em equipe, análise de dados, resolução de problemas reais. As metodologias ativas de aprendizagem tem como objetivo preencher essas lacunas que o mercado exige dos alunos, entre elas temos o “Team-Base Learning” (TBL) que é uma metodologia de aprendizagem colaborativa e o “Problem-Based Learning” (PBL) que é mais focada na resolução de problemas complexos com um toque ainda na abordagem pedagógica de ensino tradicional.

A abordagem de aprendizado baseada em problema ou PBL é uma abordagem pedagógica dentro dos paradigmas de aprendizagem construtiva e social, pelo qual os alunos colaboram para resolver problemas específicos e complexos com ajuda de seminários e aulas. Já o TBL implementa o construtivismo que dá ênfase no papel do aluno como mestre de suas próprias experiências educacionais. Eles saem de agente passivo do conhecimento para um agente ativo.

![tbl](https://user-images.githubusercontent.com/14116020/36345612-6802041a-1415-11e8-8fc2-21cc84d39553.png)

Aprendizagem baseada em equipe ou TBL é uma estratégia de ensino aprendizagem colaborativa que se concentra em um ciclo de quatro passos:

* **Preparação**: Basicamente a(o) professor(a) irá disponibilizar de artigos, exercícios e livros para estudo que será a preparação para a avaliação;

* **Avaliações em classe**: A primeira avaliação é individual e a segunda em grupo para testar o conhecimento adquirido na preparação cada um com seu respectivo peso;

* **Pequeno projeto centrado na aplicação**: Aplicar todo o conhecimento adquirido em um contexto real do tópico proposto.

* **Avaliação em pares**: Essa é a parte em que um colega avalia o desempenho do outro de forma anônima.

Já a gamificação é a habilidade de derivar todos os elementos divertidos e envolventes encontrados em jogos e aplicá-los a atividades reais ou produtivas.

Neste trabalho teremos um foco maior na gameficação da metodologia TBL, mais especificamente na parte de preparação dessa metodologia. Porém a metodologia TBL já por si só apresenta alguns conceitos relacionados ao framework Octalysis. Este é um Framework criado por [Yu-kai Chou](https://yukaichou.com/gamification-expert/) após mais de 10 anos de pesquisa e estudo da Gamification.

![octalysis](https://user-images.githubusercontent.com/14116020/44881023-a1804a00-ac84-11e8-85fa-ae0525dd4783.png)

### 1.2 Objetivo

O objetivo deste trabalho é a gamificação da fase de preparação dessa metodologia ativa de aprendizado com foco na ferramenta PGTBL para engajar os estudantes a se prepararem para as avaliações que se segue na metodologia. Temos como objetivos específicos:

* Estudar o contexto do Team Based Learning;
* Especificar os requisitos da gamificação;
* Desenvolver a gameficação.

### 1.3 Público-alvo

O público alvo principal do software são instituições de ensino que gostariam de melhorar o ensino e sua forma de avaliação.

O público alvo da gamificação são os próprios estudantes.

<a name="estrutura"></a>
## 2. Estrutura da Gameficação

![Octalysis-pgtbl](https://images.zenhubusercontent.com/57576b3fbf93871ccd9c4291/1dea5f4c-2a5b-4471-80fa-6102c58ec22f)

### 2.1 Tema

Gamificação da fase de preparação da metodologia ativa de aprendizado TBL.

### 2.2 Ações dos jogadores

Como já foi dito na fase de **preparação** o professor irá disponibilizar de artigos, exercícios e livros para estudo que será a preparação para a avaliação, ou seja, os alunos terão esses materiais para se preparar para as próximas fases do TBL;

A gameficação entrará especificamente na lista de exercícios que será disponibilizada pelo professor na ferramenta. Na metodologia temos sessões de TBL na qual será aplicado os três passos citados na introdução: preparação, avaliação e pequeno projeto centrado na aplicação, assim que a sessão for aberta será disponibilizado a lista de exercícios para os alunos responderem, essa lista terá "n" questões estipuladas pelo professor e monitores.

A metodologia é baseada em equipes, ou seja, existe o engajamento do estudante em ajudar a equipe a alcançar o objetivo, que é a aprendizagem. Com isso existirá uma competição para que os grupos de alunos se preparem para as avaliações que irá por vir para que se possa rankear o grupo na disciplina. Ou seja, os alunos irão se preparar para as avaliações ao mesmo tempo que ajuda o grupo a competir pela primeira colocação do rank e ganhar prêmios além de se classificar no hall da fama da disciplina.

### 2.3 Regras

1. A cada questão certa respondida pelo membro do grupo, irá somar a quantidade de pontos acertadas na questão para o grupo, ou seja, de 1 a 4.
2. A cada questão errada respondida pelo membro do grupo, irá subtrair 2 ponto do grupo, ou seja, se o aluno não conseguir marcar nenhum ponto na alternativa ele irá diminuir um ponto no grupo.
3. A lista de exercício terá 10 questões randômicas de 'n' questões criadas e essas poderão ser resetadas ao final da lista para que se possa sortear mais 10 questões e assim acumular pontos para a equipe.
4. Os grupos poderão acumular pontos até a finalização da sessão de TBL, ou seja, os grupos poderão continuar pontuando mesmo depois de realizar as avaliações.
5. No dashboard de cada equipe terá quantos pontos cada membro contribuiu para a equipe, e o total de pontos e não irá mostrar a pontuação das outras equipes.
6. Ao final da sessão de TBL será bonificada a equipe que tiver mais pontos.
7. Durante a sessão a equipe pode ganhar badges positivas e negativas.

### 2.4 Mecânicas e Técnicas

Abaixo será especificado os 8 principais motores da motivação humana. O design focado no humano utiliza esses 8 drives essenciais para motivar os usuários a realizar uma ação. Onde eles se localizam no Octalysis e como eles serão aplicados ao nosso contexto.

Os core drives do lado esquerdo da Octalysis estão associados à lógica, cálculos e propriedade, são motivadores extrínsecos, ou seja, o usuário é motivado por que deseja obter algo:

* [Desenvolvimento e Realização](#2.4.2)
* [Propriedade e Posse](#2.4.4)
* [Escassez e Impaciência](#2.4.6)

Os core drives no lado direito da Octalysis está relacionado à criatividade, auto-expressão e aspectos sociais. São motivadores intrínsecos, ou seja, um usuário não precisa de um recompensa para usa sua criatividade, para conviver com os amigos ou para sentir o suspense da imprevisibilidade, a atividade em si é recompensadora por conta própria.

* [Capacitação da Criatividade e Feedback](#2.4.3)
* [Influência Social e Relacionamentos](#2.4.5)
* [Imprevisibilidade e Curiosidade](#2.4.7)

Os Core Drives do topo do Octalysis são motivadores muito positivos.

* [Significado Épico e Chamado](#2.4.1)
* [Desenvolvimento e Realização](#2.4.2)
* [Capacitação da Criatividade e Feedback](#2.4.3)

Os Core Drives da parte de baixo são mais motivadores negativos.

* [Escassez e impaciência](#2.4.6)
* [Imprevisibilidade e curiosidade](#2.4.7)
* [Perda e Evitação](#2.4.8)

<a name="2.4.1"></a>
#### 2.4.1 Significado Épico e Chamado:

Significado Épico e Chamado é o Core Drive, no qual o usuário acredita estar fazendo algo maior do que ele ou que foi "escolhido" para fazer algo importante.

Para esse Core Drive será aplicado a técnica de Narrativa para engajar os usuários a conhecerem o software e será aplicado junto com o Core Drive Imprevisibilidade e Curiosidade.

Criaremos uma narrativa interessante que desperta o sentimento de que o usuário irá fazer parte de algo maior que ele, por exemplo heróis que adquirem conhecimento de forma compartilhada e colaborativa, isso será inserido no vídeo na fase de Descoberta que será falado mais a diante.

<a name="2.4.2"></a>
#### 2.4.2 Desenvolvimento e Realização:

Desenvolvimento e Realização é o impulso interno de progredir, desenvolver habilidades e, eventualmente, superar desafios.

Esse será o principal Core Drive aplicado a TBL que terá como base Rank, Hall da Fama, Badges e pontuações.

#### 2.4.3 Capacitação da Criatividade e Feedback

O fortalecimento da criatividade e feedback é quando os usuários estão engajados em um processo criativo em que precisam descobrir as coisas repetidas vezes e tentar combinações diferentes.

Aqui entra no fato dos estudantes terem uma gama de exercícios para resolver e que esses de forma aleatória e de 10 em 10 pode gerar pontuações para a equipe, fazendo com que o usuário faça repetidas vezes os exercícios fixando o conteúdo. Além de que na fase de avaliações em grupo que será respondida por meio de raspadinhas o grupo terá um feedback imediato da sua resposta.

#### 2.4.4 Propriedade e Posse

Esta é a unidade em que os usuários são motivados porque sentem que possuem algo, ou seja, eles se sentem dono de algo e quer melhora-lo constantemente. Além de ser o principal impulsionador do desejo de acumular riqueza.

Esse Core drive não se aplica muito ao nosso projeto, já que o conhecimento não é algo material que se pode tomar posse.

#### 2.4.5 Influência Social e Relacionamentos

Esse impulso incorpora todos os elementos sociais que impulsionam as pessoas, incluindo: orientação, aceitação, respostas sociais, companheirismo, bem como competição e inveja.

Para o projeto será feito competições entre equipes de uma mesma disciplina, quando você faz parte de um grupo que está engajado a alcançar um objetivo, você se torna levado a alcançar o mesmo nível que eles estudando e responder a lista de exercício para acumular pontos a sua equipe e ajudar nas avaliações que se segue.

#### 2.4.6 Escassez e Impaciência

Este é o desejo de querer algo que você não pode ter. Normalmente gera muita ansiedade no jogador por conta de recursos limitados.

Esse Core será aplicado na quantidade de pontos que os jogadores podem receber.

#### 2.4.7 Imprevisibilidade e Curiosidade

Geralmente, esta é uma tentativa inofensiva de querer descobrir o que acontecerá a seguir. Para o nosso caso será utilizado esse core na fase de descoberta para gerar curiosidade aos usuários sobre o que é o TBL e quais os benefícios de se utilizar ele no seu ambiente acadêmico.

#### 2.4.8 Perda e Evitação

Este impulso central baseia-se na evitação de algo negativo acontecendo. Esse core será utilizado na pontuação negativa ao errar uma questão da lista de exercícios, fazendo com que o membro do grupo não queira prejudicar o mesmo perdendo ponto e o engaje a estudar antes de responder a lista de exercício. 
Além disso, esse core drive está presente na vontade do aluno de passar na matéria e evitar que tenha que fazê-la novamente no semestre seguinte.

### 2.5 Sistema de Recompensas

O professora dará um peso para essa fase de preparação, ou seja, o grupo que conseguir mais pontos irá ganhar uma pontuação extra na média final da sessão de TBL.

No dashboard terá um sistema de badges que a equipe pode conseguir conquistar ao longo da sessão, isso irá ficar registrado no Hall da Fama caso a equipe consiga se classificar para isso. As badges podem ser positivas ou negativas.

#### 2.5.1 Badges positivas:

* **Equipe Engajada**: Grupo conseguiu 500 pontos.
* **Equipe TOP**:  Grupo conseguiu 1500 pontos.
* **Equipe TOPSTER**: Grupo conseguir 3000 pontos.
* **Número Um**: Grupo ficou em primeiro lugar em pelo menos uma sessão de TBL
* **Campeã**: Grupo ficou em primeiro lugar em todas as sessões.
* **Equipe Unida**:  O grupo com a média de pontos iguais e a média precisa ser acima de 500 pontos.
* **Vice Campeã**: Grupo ficou em segundo lugar na média de pontos
* **Terceirão**: Grupo ficou em terceiro lugar na média de pontos


#### 2.5.2 Badges negativas:

* **Equipe Esforçada**: até o final da sessão de TBL a equipe não conseguiu alcançar os (50*numero_de_membros) pontos.
* **Equipe Desunida**: membros da equipe que não estão pontuando para a equipe, ou seja, diferença gritante de pontuação.


### 2.6. Tipo de Jogadores:

#### 2.6.1. Exploradores (Explorers):

São conduzidos pela vontade de descobrir o máximo possível sobre o jogo, incluindo desde o mapeamento da área geográfica até a compreensão da mecânica. Eles são curiosos e vão querer entender o porquê e como cumprir um desafio proposto.

É composto por interessados em desvendar todas as possibilidades e porquês do jogo. Por serem curiosos, podem chegar a dedicar-se a estudos ou ao desenvolvimento de habilidades que os ajudem a solucionar desafios específicos. Em sua visão, outros jogadores também adicionam positivamente à experiência, mas não são considerados essenciais. Como fator de diferenciação, valorizam o reconhecimento da comunidade quanto ao grau de conhecimento demonstrado, apresentando duas motivações paralelas: a fuga da realidade e, principalmente, o aprendizado decorrente da atividade. Para esse perfil, o mais importante é a trajetória, e não a conquista.

Como para o TBL é importante estudar e descobrir mais e mais para conseguir uma boa pontuação e assim um bom Bagde, o perfil de Explorador é ideal para esse caso.


#### 2.6.2. Conquistadores (Achievers)
São movidos por objetivos no jogo para se destacar dos outros jogadores, geralmente alguma forma de acumular pontos – sejam eles pontos de experiência, níveis ou mesmo cupons de desconto. Eles serão atraídos por um inventário de badges ou troféus, por exemplo.

Como no jogo há um sistema de pontuação e de bagdes, os jogadores também podem ser motivados por isso.


#### 2.6.3. Socializadores (Socialites):
Estão interessados em pessoas, e no que elas têm a dizer. O jogo é apenas um pano de fundo para socializarem com outros jogadores. Os socializadores são os maiores comentadores de status e os que motivam os desafios em time.

Como é um jogo em equipe e os jogadores precisam socializar na fase em grupo para conseguirem uma pontuação melhor esse perfil também se encaixa no contexto do jogo.


### 2.6.4. Composição dos Jogadores:
* **Exploradores**: 30%
* **Conquistadores**: 30%
* **Socializadores**: 40% 

Esse porcentagem foi feita com base em uma pesquisa com os alunos de Medição. Eles atualmente usam o sistema de avaliação semelhante ao do Jogo, o TBL.

<a name="jornada"></a>
## 3. Fases da Gameficação (Jornada)

De acordo com [Yu-kai Chou](https://yukaichou.com/gamification-expert/) a maioria das pessoas vê o produto ou serviço como uma experiência resumida, ou seja, o produto é bom, ruim, interessante e etc... Isso parece intuitivo, no entento, quando se trata de design de engajamento do usuário, acredita-se que seja um grande erro.

Do ponto de vista da motivação, a interação e a jornada de um usuário com um produto estão em constante evolução. A razão pela qual uma pessoa está usando um produto no primeiro dia geralmente é muito diferente do motivo pelo qual essa pessoa está usando o mesmo produto no dia cem, o objetivo que ela está tentando cumprir é diferente, e até mesmo os recursos que ela vê são diferentes!

Se um produto atrai as pessoas no começo, mas com o passar do tempo se torna entediante e sem inspiração, isso é uma falha no design. Uma maneira melhor de pensar sobre o produto é visualizá-lo como uma jornada do usuário em fases de evolução da percepção ou experiência do produto. Com cada fase, o produto parece ser diferente, em essência, um produto único e diferente.

### 3.1 Descoberta (Discovery)

Essa fase é mais conhecida como a fase de descoberta, ou seja, é o primeiro contato com que o usuário terá com o software, por exemplo, quando alguém ouve falar sobre o software. A primeira fase da jornada de um jogador começa quando o jogador descobre e aprende sobre seu produto ou serviço.

Para o nosso contexto teremos uma página inicial com informações importantes sobre o software na qual todo mundo terá acesso sem precisar logar ou se cadastrar no sistema, teremos também um vídeo explicando o que é a metodologia ativa de aprendizado TBL e outro explicando como funciona e os benefícios de utilizar a ferramenta PGTBL.

Iremos utilizar o **Core Drive 05: Imprevisibilidade e Curiosidade** para que os usuários fiquem curiosos ao saber o que é o Team Based Learning e como ele pode me ajudar a chegar no objetivo que minha instituição de ensino almeja por meio de uma técnica chamada narrativa do **Core Drive 01: Significo Épico e Chamado**.

### 3.2 Entrada (Onboarding)

Nessa fase temos o treinamento, ou seja, você treina os usuários para se familiarizarem com as regras do jogo, as opções, a mecânica e os estados de vitória.

De acordo com [Yu-kai Chou](https://yukaichou.com/gamification-expert/) quando os usuários estão aprendendo sobre as etapas do uso de seu produto, eles não querem ler um grande guia para começar, ninguém gosta de ler os manuais. e Não gostam de videos extremamente longos e chatos.

Isso é melhor realizado por meio de um tutorial interativo, mas passo a passo, onde você faz o usuário se comprometer com as Ações Desejadas que você projetou, e recompensando-as com pequenos High-Fives (Técnica de Jogo #17), uma vez que o realizem. Porém não tem como aplicar isso ao nosso caso.

Por esse motivo entraremos com alguns vídeos tutoriais iterativo curtos explicando como funciona o software do ponto de vista dos 3 usuários.

### 3.3 Dia-a-Dia (Scaffolding)

A terceira fase como o nome já diz é o dia-a-dia do usuário, ou seja, lugar onde o usuário utiliza-se de todas as regras e opções que aprenderam durante a integração para tentar alcançar os objetivos da metodologia e da gameficação.

A fase de Scaffolding é onde os usuários voltam regularmente ou diariamente para realizar ações desejadas repetitivas. É aqui que entra a gameficação em si, já que os pontos serão acumulativos e só serão calculados para gerar o ganhador no final de cada sessão TBL, ou seja, os alunos mesmo depois de realizar as avaliações ainda poderá continuar estudando para gerar pontos para a equipe.

A fase do Scaffolding termina quando os usuários acreditam que tentaram tudo o que seu produto oferece pelo menos uma vez, ou seja, quando passa uma sessão de TBL. Eles agora são um usuário veterano pronto para o jogo final.

### 3.4 Saída (The Endgame)

O Endgame é quando os jogadores acreditam ter feito tudo o que há para fazer pelo menos uma vez e estão começando a sentir que já não existem estados inexplorados. Isso acontece ao finalizar uma disciplina, os estudantes já terão todo o conhecimento para realizar outras disciplinas utilizando essa metodologia na plataforma.

<a name="desenvolvimento"></a>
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

A metodologia de desenvolvimento será uma mistura da metodologia ágil SCRUM com algumas práticas do XP.

#### 4.3.1 SCRUM

No SCRUM utilizaremos histórias de usuário granularizadas com critérios de aceitação para o desenvolvimento do mesmo. Os rituais como daily, retrospectiva e revisão serão feitos porém não documentados e as sprints serão de 1 semana.

#### 4.3.2 XP

Como práticas do XP apenas adotaremos a Integração continua e a refatoração.

<a name="arquitetura"></a>
## 5. Deploy e Arquitetura

### 5.1 Arquitetura

A arquitetura do software é baseada no padrão arquitetura MVT do Framework Django

![Arquitetura](https://user-images.githubusercontent.com/14116020/38155355-b1b6269c-344d-11e8-82a2-dcb89ed534f4.png)

* O web client (navegador) manda uma requisição para o web server (Nginx) com o protocolo HTTP.

* Os arquivos estáticos armazenados no sistema de arquivos, como CSS, JavaScript, Imagens e documentos PDF, podem ser processados diretamente pelo web server (Nginx).

* A parte dinâmica é delegada ao servidor de aplicativos WSGI (Web Server Gateway Interface) do django, no caso o gunicorn que é um servidor WSGI para Unix feito em python puro, ele irá converter solicitações HTTP recebidas do servidor em chamadas python em colaboração com o framework django que irá ter um arquivo chamado urls.py que diz ao nginx qual código deverá ser executado de acordo com o path e código HTTP recebido, através de proxy reverso será feito o redirecionamento inicial do Nginx com o servidor da aplicação, ou seja, o proxy reverso irá funcionar como uma ponte de ligação entre o nginx e o django através do gunicorn.

* Dentro do django a requisição recebida pelo web server é mapeado para uma view especifica através das urls, a view pede dados a modelo, a model pega os dados do banco de dados postgresql e retorna a view, a view seleciona o template e fornece os dados, com isso o template é preenchido e devolvido a view, a view devolve o template como resposta ao web server.

* O web server (nginx) retorna a resposta para o web client (navegador)

O projeto será implementado utilizando o framework Django na versão 2.0. O django utiliza-se do MVT (Model-View-Template) como uma adaptação do MVC (Model-View-Controller), o que muda é que a view do MVC virou template do MVT e a controller do MVC virou view do MVT, nas views utilizaremos as Classe Based Views. Esse framework fará comunicação com o banco de dados Postgresql e o servidor nginx.

<a name="infraestrutura"></a>
## 6. Infraestrutura

Para a implantação do sistema é necessário uma infraestrutura de TI com ao menos um servidor para que a aplicação seja executada e acessada pelos alunos e professores.

De acordo com nossas pesquisas a máquina, que será o servidor, deverá ter as seguintes configurações:
* Número de núcleos: 2
* RAM: 4 GB
* Armazenamento: 30 GB
* Sistema operacional: Ubuntu Server 16.04
* Transferência: maior que 100GB/mês

Além de uma máquina para ser o servidor da plataforma é necessário um nome de domínio para a aplicação.

### 6.1 Outras informações

Para mais informações do software acesse: https://victorarnaud.github.io/PGTBL/