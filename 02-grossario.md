# Glossário ou vocabulário da disciplina
 - Neste arquivo, são armazenadas palavras ou expressões estudadas na disciplina, com uma breve descrição delas

## Palavras ou expressões
 - conjuto de elementos que enteragem entre si em prol de selecionar e fazer funcionar uma arquitetura

### Tarefas

 ## tarefa 1 - aula 3
 Realisar uma pesquisa (em IA generativa ou livros da area) sobre conceitos ligados aos moledelos de aruitetura de softwere:
 - PaaS
 - LaaS
 - SaaS
 - FaaS
 - DaaS
 - DSaaS
 - CEcaaS
 Para cada um deles, apresentar?
  - breve descrição (o que e para que serve)
  - um exemplo de mercado

####
 ## PaaS - Platform as a Service
  - Modelo de computação em nuvem que fornece uma platafor para desenvolvimento, teste e emplantação de aplicações, sem que
    o desenvolvedor gerenciar servidos, sistemas operacionais ou infraestrutura. Serve para facilitar o desenvolvimento de
    softwares, permitindo que os programadores foquem apenas no código.
  # Exemplo de mercado:
      - Google – Google App Engine
      -  Microsoft – Azure App Service
 ## LaaS - Infrastructure as a Service
  - Modelo que oferece infraestrutura de Ti pela internet, como servidores virtuais. armazenamento e redes. Permite que
  - empressas utilizem recursos computacionais sem precisar comprar ou manter hardwere físico.
  # Exemplo de mercado:
      - Amazon - Amazon EC2
      -  IBM - IBM Cloud
 ## SaaS - Software as a Service
  - Modelo em que o software é disponibilizado pela internet, sendo acessado pelo navegador ou aplicativo, sem necessidade
    de instalação local.Serve ára facilitar o acesso a sistemas completos sem precisar instalar ou manter programas.
  # Exemplo de mercado:
      - Google Docs
      - Salesforce
 ## FaaS - Function as a Service
  - Modelo de computação em nuvem em que o desenvolvedor executa funções ou pequenos trecho de código sob demanda, sem
    gerenciar servidores. Executar código apenas quando necessário, pagando somente pelo tempo de execução.
 # Exemplo de mercado:
      - Amazon - AWS Lambda
      - Google - Cloud Functions
 ## DaaS Desktop as a Service
  - Modelo que fornece computadores virtuais completos na nuvem, permitindo acessar um desktop remoto pela internet. Permite
    que usuários utilizem um ambiente de trabalho virtual em qualquer dispositivo.
  # Exemplo de mercado:
      -  Amazon - WorkSpaces
      -  Microsoft - Windows 365
 ## DSaaS - Data Science as a Service
  -  Serviço em nuvem que oferece ferramentas de análise de dados, machine learning e inteligência artificial sem
     necessidade de instalar enfraestrutura local. Serve para que empressas realizem análise de dados e criem modelos de IA.
     Permite que empressas realizem análise de dados e criem modelos de com mais facilidade.
     com mais facilidade.
  # Exemplo de mercado:
      - IBM - Watson Studio
      - Google - Vertex AI
 ## CEcaaS - Confidential COmputing as a Service
  - Modelo de serviço que oferece computação confidencial na nuvem, protegendo dados mesmo durante o processamento. Serve
    para garantir maior segurança e privacidade para dados sensíveis utilizados em aplicações. Garante maior segurança e
    privacidade para dados sensíveis utilizados em aplicações na nuvem.
  # Exemplo de mercado:
      - Microsoft - Azure Confidential Computing
      - Google - Confifential VMs



## Computação em Nuvem:
- Computação em nuvem é um modelo de fornecimento de recursos computacionais (como servidores, armazenamento, redes e softwares) pela internet, permitindo acesso sob demanda, escalabilidade e pagamento conforme o uso, sem a necessidade de infraestrutura física local .

## Internet das Coisas (IoT):
- A Internet das Coisas é um conceito que conecta objetos físicos (como sensores, dispositivos e máquinas) à internet, permitindo que coletem, compartilhem e processem dados automaticamente, integrando o mundo físico ao digital e possibilitando automação e tomada de decisão inteligente .

## Sistemas Pervasivos e Ubíquos:
- Sistemas pervasivos ou ubíquos são sistemas computacionais integrados ao ambiente e ao cotidiano das pessoas de forma invisível e contínua, utilizando dispositivos conectados e sensíveis ao contexto para fornecer serviços em qualquer lugar e momento, sem exigir interação direta constante do usuário (conceito ligado à computação ubíqua e IoT).

## IoT (Internet das Coisas – reforço conceitual aplicado):
- No contexto prático, IoT refere-se à aplicação dessas tecnologias em cenários reais, como casas inteligentes, cidades conectadas e indústria 4.0, onde dispositivos interagem entre si e com sistemas na nuvem para monitorar, automatizar processos e otimizar recursos com base em dados em tempo real.


## O que é metodologia e técnica:

- Uma metodologia é o conjunto organizado de princípios, etapas e estratégias que orientam como um trabalho ou estudo deve ser conduzido do início ao fim. Ela define o “caminho” geral, ou seja, a lógica e a estrutura que guiam o processo.
 - Uma técnica, por outro lado, é a forma prática e específica de executar uma tarefa dentro dessa metodologia. É o “como fazer” em nível operacional, envolvendo procedimentos concretos aplicados para alcançar um resultado.
- De forma direta: técnica é o “como fazer” específico — uma ação ou procedimento concreto, como escrever código seguindo um padrão, usar commits pequenos ou aplicar testes automatizados. Metodologia é o “como organizar o fazer” — um conjunto estruturado de práticas, princípios e etapas que guiam o trabalho como um todo, como Scrum ou Kanban.
Aplicando isso ao GitHub: o GitHub em si não é uma metodologia, é uma ferramenta. Você usa técnicas dentro dele, como fazer commits claros, criar pull requests bem descritos ou usar branches por feature. Já a metodologia aparece na forma como você organiza o uso do GitHub: por exemplo, seguir Scrum usando issues, sprints e revisões, ou Kanban com quadros de tarefas. Ou seja, o GitHub suporta tanto técnicas (ações específicas) quanto metodologias (organização do trabalho), mas não substitui nenhuma delas.


## O que é uma máquina virtual e um ambiente virtual:

Uma máquina virtual (Virtual Machine, ou VM) é como criar um “computador dentro do computador”. Ela simula um sistema inteiro: processador, memória, disco e sistema operacional. Isso permite que você rode outro sistema operacional sem precisar trocar o principal da máquina. Por exemplo, alguém usa Windows 11 no computador principal, mas cria uma VM com Ubuntu para estudar Linux, testar programas ou isolar arquivos sem afetar o sistema real. A VM funciona como uma casa completa construída dentro de outra casa: tem suas próprias paredes, regras e funcionamento independente.

Já um ambiente virtual (Virtual Environment) é algo muito mais leve. Ele não cria outro computador nem outro sistema operacional. Em vez disso, ele cria um espaço isolado para programas e bibliotecas de uma linguagem, muito usado em Python. Imagine que você tenha dois projetos diferentes: um precisa da versão 1 de uma biblioteca e outro precisa da versão 2. Sem ambiente virtual, as versões poderiam entrar em conflito. O virtual environment resolve isso criando “caixas separadas” para cada projeto, cada uma com suas próprias dependências. Ferramentas como venv e Conda fazem isso.

A correlação entre os dois é que ambos servem para isolamento, organização e segurança, mas em níveis diferentes. A máquina virtual isola um sistema inteiro; o ambiente virtual isola apenas o contexto de desenvolvimento de uma aplicação. Dá para pensar assim: a VM é como construir um apartamento separado com cozinha, quarto e banheiro próprios; o virtual environment é como criar gavetas separadas dentro do mesmo quarto para organizar objetos sem misturar tudo.


## A Lei Geral de Proteção de Dados (LGPD): 
é uma lei brasileira que diz como empresas, órgãos públicos e outras organizações podem coletar, guardar, usar e compartilhar dados pessoais das pessoas, como nome, CPF, telefone, e-mail e endereço. A ideia principal é dar mais controle para cada pessoa sobre suas próprias informações e evitar que elas sejam usadas de forma indevida. Por exemplo, uma empresa não pode simplesmente pegar seus dados e usar para qualquer finalidade sem uma justificativa válida. A LGPD também garante direitos, como saber quais dados uma empresa possui sobre você, corrigir informações erradas e, em alguns casos, pedir a exclusão desses dados.

## Governança:
é a forma como uma organização é dirigida, controlada e supervisionada para garantir que as decisões sejam tomadas de maneira correta, transparente e alinhada aos seus objetivos. Em termos simples, é o conjunto de regras, responsabilidades e processos que define quem decide o quê, como as decisões são tomadas e como se verifica se tudo está sendo feito da forma certa. Imagine uma empresa como um time de futebol: a governança define quem é o técnico, quem são os jogadores, quais são as regras do jogo e como garantir que todos estejam trabalhando para vencer a partida sem trapacear ou agir por conta própria.
