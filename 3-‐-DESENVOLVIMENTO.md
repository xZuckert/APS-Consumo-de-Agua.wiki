# 3 - DESENVOLVIMENTO 
## 3.1 - Código compartilhado 
No início do projeto, o desenvolvimento do código estava sendo realizado em 
apenas um computador, o que tornava o processo lento e ineficiente. Com o objetivo 
de agilizar a implementação e permitir que todos os integrantes pudessem contribuir 
simultaneamente, foi realizada uma pesquisa sobre ferramentas que possibilitem o 
desenvolvimento colaborativo. A partir disso, decidimos usar o Version Control 
Systems (VCS). 
### 3.1.1 - Version Control System (VCS) 
Um Version Control System (VCS) é uma ferramenta que nos permite fazer o 
gerenciamento e as alterações do programa. Ele registra as modificações feitas no 
arquivo, permitindo que os desenvolvedores possam acompanhar as alterações 
feitas. 
Os principais benefícios que o VCS traz, é a capacidade de rastrear e 
controlar as alterações feitas dentro do projeto,permitindo que possa reverter para 
alterações anteriores, caso seja necessário. VCS facilita a colaboração entre 
membros de uma equipe, podendo vários desenvolvedores trabalharem ao mesmo 
tempo, cada um seu próprio PC, e depois mesclar as modificações feitas por cada 
um, evitando assim o conflito e permitindo uma forma de trabalho mais eficiente e 
organizada 
### 3.1.2 - Sistema de controle de versão centralizados (CVCS) 
Os sistemas de controle de versão centralizados (CVCS) é baseado em um 
servidor central que armazena todos os arquivos e histórico de modificações , cada 
desenvolvedor faz um check-out dos arquivos no servidor, depois fazem as 
modificações localmente, logo depois fazem check-in para enviar as alterações de 
volta ao servidor. 
### 3.1.3 - Sistema de controle de versão distribuídos (DVCS) 
Os sistemas de controle de versão distribuídos(DVCS) e um sistema que não 
depende de um servidor central, cada desenvolvedor tem uma cópia completa, 
incluindo todo o histórico de modificação, permitindo que todos os desenvolvedores 
possam trabalhar offline e façam a própria modificação em seu computador  antes 
de ser enviado para o repositório central. 
### 3.1.4 - Sistema VCS utilizado na aplicação 
Usamos o DVCS git, com ele conseguimos armazenar o código em um 
repositório. Para o compartilhamento foi utilizado o Github que funciona como um 
servidor para armazenar o repositório em nuvem. 

## 3.2 - Interface do programa 
 
O aplicativo foi desenvolvido utilizando a linguagem de programação Java, 
com o auxílio da biblioteca JavaFX para a construção da interface gráfica. O 
ambiente de desenvolvimento integrado (IDE) escolhido foi o IntelliJ IDEA, que 
proporcionou uma integração eficaz com os recursos do JavaFX e facilitou o 
gerenciamento dos pacotes e módulos do projeto. 
A estrutura do sistema foi organizada em camadas lógicas, com foco na 
modularidade e na manutenção do código. A camada de apresentação foi 
implementada por meio de arquivos .fxml, que definem a estrutura visual do 
aplicativo. O principal objetivo foi criar uma interface limpa, intuitiva e funcional, que 
facilitasse a interação do usuário com o sistema. A navegação entre as telas ocorre 
de forma simples e direta, permitindo a visualização e o registro de dados com 
facilidade. 
Na camada de lógica de negócios, foram implementadas as funcionalidades 
principais do sistema, como o cadastro e a consulta de registros. As classes 
controladoras (controllers) são responsáveis por intermediar a comunicação entre a 
interface gráfica e os dados, garantindo a execução correta das operações. 
A combinação entre a interface gráfica intuitiva, a lógica bem estruturada, o 
acesso eficiente aos dados e a organização modular do código resultou em um 
aplicativo funcional, didático e alinhado com os objetivos definidos no projeto. 

Figura 1 - Scene Builder. 
 
![imagem 1](https://github.com/user-attachments/assets/7c2fde0f-a22f-46df-b9f1-e79c4d6f3c22)

Fonte: Acervo dos autores. 
## 3.3 - Organização do projeto 
Inicialmente, a aplicação estava sendo desenvolvida de forma simples, com 
os arquivos organizados em poucos diretórios e sem uma divisão clara entre as 
responsabilidades de cada parte do sistema. Com o avanço do projeto e o aumento 
da complexidade da aplicação, percebemos a necessidade de estruturar melhor o 
código. Foi a partir desse momento que passamos a estudar uma forma de 
estruturar o projeto, com isso aprendemos o conceito de arquitetura de software e 
padrões de projeto. 
### 3.3.1 - Arquitetura de software 
A arquitetura de software funciona como uma ponte entre os objetivos de 
negócio envolvidos no desenvolvimento e a construção do sistema em si, ajudando 
a garantir que o software atenda às metas traçadas (BASS, 2021). Diversos padrões 
arquiteturais foram desenvolvidos para solucionar diferentes problemas de projeto, 
cada um com suas vantagens, desvantagens e contextos de aplicação mais 
adequados.  
● Arquitetura em Camadas (Layered Architecture) 
Este é um dos padrões mais comuns, onde o sistema é dividido em camadas 
funcionais, normalmente: apresentação, lógica de negócio e acesso a dados. Cada 
camada comunica-se apenas com sua vizinha imediata, promovendo forte 
separação de responsabilidades. 
Este padrão é uma arquitetura sólida de uso geral, tornando-se um bom 
ponto de partida para a maioria das aplicações (RICHARDS, 2015, p. 2).1 
Vantagens: simplicidade, organização modular, facilidade de testes e manutenção. 
Desvantagens: pode levar à criação de aplicações monolíticas, dificultando a 
escalabilidade e tornando a manutenção mais complexa em longo prazo. 
● Cliente-Servidor (Client-Server Architecture) 
1 "This pattern is a solid general-purpose architecture, making it a good starting point for most 
applications"(RICHARDS, 2015, p. 2). 
Este modelo divide o sistema entre clientes que consomem serviços e 
servidores que os disponibilizam. É especialmente usado em aplicações distribuídas. 
Vantagens: centralização de serviços, facilidade de controle e segurança. 
Desvantagens: sobrecarga no servidor, dependência da rede e maior latência. 
● Microsserviços (Microservices Architecture) 
Trata-se de uma arquitetura baseada em pequenos serviços independentes e 
autônomos que comunicam-se entre si, geralmente por meio de APIs RESTful. 
Cada microsserviço deve ter um único propósito, ser implantável de 
forma independente e ter seu próprio armazenamento de dados (RICHARDS, 
2015, p. 15).2 
Vantagens: alta escalabilidade, resiliência e independência entre componentes. 
Desvantagens: complexidade na orquestração, versionamento e monitoramento dos 
serviços. 
● Tubos e Filtros (Pipes and Filters) 
Neste padrão, os dados passam por uma série de filtros independentes 
conectados por canais (pipes), em uma estrutura linear ou em malha. 
Esta arquitetura funciona melhor em sistemas que realizam uma série 
de transformações em um fluxo de dados (RICHARDS, 2015, p. 20).3 
Vantagens: componentes reutilizáveis e manutenção facilitada. 
Desvantagens: menos eficaz em sistemas com lógica condicional ou controle de 
fluxo dinâmico. 
● Peer-to-Peer (P2P) 
Nesse estilo, os nós da rede compartilham recursos de maneira distribuída, 
sem um servidor central. 
3 “This architecture works best in systems that perform a series of transformations on a stream of 
data”(RICHARDS, 2015, p. 20). 
2 “Each microservice should have a single purpose, be independently deployable, and have its own 
data store”(RICHARDS, 2015, p. 15). 
Vantagens: tolerância a falhas, escalabilidade e descentralização. 
Desvantagens: difícil gerenciamento e segurança mais complexa. 
● Orientada a Serviços (SOA - Service-Oriented Architecture) 
A SOA estrutura o sistema em serviços independentes e reutilizáveis que 
comunicam-se via protocolos padronizados. 
Vantagens: facilita a interoperabilidade e a integração de sistemas heterogêneos. 
Desvantagens: maior complexidade na definição de contratos de serviço e na 
governança dos mesmos. 
● Publicação/Assinatura (Publish-Subscribe) 
Este padrão se baseia na comunicação assíncrona entre componentes: os 
publicadores emitem eventos, enquanto os assinantes reagem quando recebem 
notificações de interesse. 
Vantagens: alto desacoplamento, escalabilidade e flexibilidade. 
Desvantagens: difícil rastreabilidade dos eventos e gerenciamento de dependências. 
● Model-View-Controller (MVC) 
O padrão MVC separa a interface do usuário (View), a lógica de aplicação 
(Controller) e os dados (Model), facilitando o desenvolvimento colaborativo e a 
manutenção. 
Vantagens: promove baixo acoplamento e maior reutilização de componentes. 
Desvantagens: pode ser excessivamente complexo para aplicações pequenas. 
### 3.3.2 - Arquitetura utilizada 
O padrão de arquitetura escolhido para o projeto foi o Model-View-Controller 
(MVC), principalmente por causa da ferramenta utilizada, que foi o JavaFX. O 
JavaFX é ideal para criar interfaces gráficas e combina muito bem com o padrão 
MVC, já que ajuda a separar bem a parte visual, a lógica e os dados do sistema. As 
views foram criadas com arquivos .fxml, responsáveis por definir a interface. Para 
cada view, foi criada uma classe controller, que fica responsável por gerenciar as 
interações do usuário, manipular os dados e atualizar a interface sempre que 
necessário. 
● Model (Modelo): Representa os dados e a lógica de negócios. 
Responsável pela manipulação e processamento de informações. 
● View (Interface): Exibe os dados para o usuário e captura suas 
interações, mas sem realizar nenhuma lógica de negócios. 
● Controller (Controlador): Intermediário entre o Modelo e a Interface. Ele 
processa as entradas do usuário, atualiza o Modelo e reflete mudanças 
na View. 

Figura 2 - Classes Models e Controllers. 
 
![imagem 2](https://github.com/user-attachments/assets/03d09d22-134e-45b5-97c7-ff24d8133d54)

Fonte: Acervo dos Autores. 

Figura 3 - Arquivo fxml. 
 
![imagem 3](https://github.com/user-attachments/assets/181d1dfc-fe0e-481c-aeb6-3fb4811bb126)

Fonte: Acervo dos Autores 
### 3.3.3 - Padrões de projeto (Design Patterns) 
Os padrões de design fornecem soluções comprovadas para problemas 
recorrentes de design em sistemas orientados a objetos, ajudando na criação de 
software reutilizável, flexível e fácil de manter (GAMMA, 1995).  
Os padrões de projeto são tradicionalmente organizados em três categorias 
principais: padrões criacionais, estruturais e comportamentais. 
▸ Padrões Criacionais 
Esses padrões tratam da forma como objetos são criados, buscando tornar o 
sistema mais independente da criação, composição e representação dos objetos. 
Entre os mais conhecidos, destacam-se: 
● Singleton: Garante que uma classe tenha apenas uma instância e fornece 
um ponto global de acesso a ela. É amplamente utilizado em contextos onde 
se deseja um único ponto de controle, como em gerenciadores de 
configuração ou conexões com banco de dados. 
 
● Factory Method: Define uma interface para criar um objeto, mas permite que 
as subclasses decidam qual classe instanciar. Isso facilita a criação de 
objetos sem acoplar o código às classes concretas. 
 
● Abstract Factory: Fornece uma interface para criar famílias de objetos 
relacionados ou dependentes sem especificar suas classes concretas. 
 
▸ Padrões Estruturais 
Focam na composição de classes e objetos para formar estruturas maiores e 
mais flexíveis. Alguns dos mais utilizados são: 
● Adapter: Permite que interfaces incompatíveis trabalhem juntas, convertendo 
a interface de uma classe em outra esperada pelos clientes. 
 
● Decorator: Adiciona responsabilidades a um objeto dinamicamente, 
oferecendo uma alternativa flexível à herança para estender funcionalidades. 
 
● Facade: Fornece uma interface simplificada para um subsistema complexo, 
facilitando o uso e a integração com outras partes do sistema. 
 
▸ Padrões Comportamentais 
Estão relacionados à interação e à responsabilidade entre objetos. Os mais 
comuns incluem: 
● Observer: Define uma dependência um-para-muitos entre objetos, de forma 
que, quando um objeto muda de estado, todos os seus dependentes são 
notificados automaticamente. É comum em sistemas de eventos, como 
interfaces gráficas. 
● Strategy: Define uma família de algoritmos, encapsula cada um deles e os 
torna 
intercambiáveis. 
O 
padrão 
permite 
que 
o 
algoritmo 
varie 
independentemente dos clientes que o utilizam. 
 
● Command: Encapsula uma solicitação como um objeto, permitindo 
parametrizar clientes com diferentes solicitações e suportar operações como 
desfazer (undo). 
 
### 3.3.4 - Padrões utilizados no projeto 
 
Na construção da aplicação, foram empregados alguns padrões de projeto, 
entre eles o Singleton, o Factory Method e o Observer. O padrão Singleton foi 
aplicado na classe AppModel, que atua como um componente central, responsável 
por gerenciar e facilitar a comunicação entre as demais classes da aplicação, 
garantindo que apenas uma instância dessa classe exista durante a execução do 
sistema. 

Figura 4 - Classe AppModel. 
 
![imagem 4](https://github.com/user-attachments/assets/de9bbea0-275d-411c-8617-7ce916713d96)

Fonte: Acervo dos autores. 
 
Para a criação dos diferentes tipos de gráficos, foi utilizado o padrão de 
projeto Factory Method, aliado aos princípios da programação orientada a objetos. 
Esse padrão permite ao sistema instanciar dinamicamente o tipo de gráfico desejado 
pelo usuário, promovendo flexibilidade e facilitando a manutenção e expansão do 
código. 

Figura 5 - Classe GraficoFactory. 
 
![imagem 5](https://github.com/user-attachments/assets/a87e4656-ea79-43b9-a5fa-de20d3a48692)

Fonte: Acervo dos autores. 
O JavaFX adota o padrão de projeto Observer na manipulação dos dados 
utilizados em gráficos, permitindo que alterações nos dados sejam refletidas 
automaticamente na interface. Aproveitando essa característica, a aplicação 
implementa uma estrutura de cache HashMap, onde os dados observáveis são 
armazenados juntamente com uma chave representando o ano do gráfico 
correspondente. 

Figura 6 - ObservableList contendo dados dos gráficos. 
 
![imagem 6](https://github.com/user-attachments/assets/31c6da0a-11af-47ed-ada4-2705388f42c2)

Fonte: Acervo dos autores. 
 
## 3.4 - Persistência de dados 
Com o avanço do projeto, foi necessário integrar um banco de dados MySQL 
para armazenar as informações do usuário. A maior dificuldade  que tivemos foi 
relacionado a como criar um banco de dados que permanecesse ativo, pois não 
teríamos condições de usar um computador como servidor para operar durante 
horas para um projeto pequeno, e foi aí que buscamos uma ferramenta chamada 
Railway que funciona como um servidor em nuvem para banco de dados, o que foi 
essencial para a realização do projeto (RAILWAY, 2025). 
Utilizando a plataforma Railway. A aplicação se conecta a esse banco de 
dados por meio de funções específicas no código Java, que executam operações 
SQL (Structured Query Language), como inserção e consulta de dados. Para 
viabilizar essa comunicação, foi utilizada uma API (Application Programming 
Interface) externa que gerencia a conexão chamada JDBC (Java Database 
Connectivity), garantindo o envio e o recebimento dos dados de forma segura e 
eficiente. 