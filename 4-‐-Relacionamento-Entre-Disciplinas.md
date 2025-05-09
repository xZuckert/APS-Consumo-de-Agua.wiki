# 4 - RELACIONAMENTO ENTRE DISCIPLINAS  
## 4.1 - Linguagem de Programação Orientada a Objetos 
 
Na aplicação, existem vários exemplos de orientação a objeto especialmente 
na implementação dos gráficos, foram aplicados todos os conceitos de programação 
orientada a objetos. 
 
Figura 7 - Classes modelos dos gráficos.
 
![imagem 7](https://github.com/user-attachments/assets/a56fddeb-4b66-42ac-a37c-2a2253615477)

1. 
Fonte: Acervo dos autores. 
Inicialmente, foi criada uma classe abstrata responsável por coletar e 
organizar os dados apresentados na Figura 8, com métodos genéricos como a 
definição do ano. 
Figura 8 - Classe “pai” dos gráficos. 

![imagem 8](https://github.com/user-attachments/assets/c27a4c2d-129e-4520-8cd2-0d2cfd38b274)

Fonte: Acervo dos autores. 
 
A partir dela, foram criadas classes específicas para cada tipo de gráfico, 
utilizando herança para aproveitar a lógica comum como demonstrado na Figura 9. 
O polimorfismo foi utilizado para permitir que cada gráfico tivesse um 
comportamento diferente a partir da mesma função abstrata da classe pai Figura 10, 
e o encapsulamento foi aplicado para retornar os dados, permitindo o acesso 
controlado por meio de métodos públicos. 
 
Figura 9 - Classe GraficoAreaModel herdando a classe GraficoModel. 

![imagem 9](https://github.com/user-attachments/assets/44489b9a-b440-43d3-82a0-3ef9a70f775f)

Fonte: Acervo dos autores. 
 
Figura 10 - Funções abstratas sendo implementadas na classe “filho”. 

![imagem 10](https://github.com/user-attachments/assets/9576f560-2823-4119-afcd-8d5a208527bb)

Fonte: Acervo dos autores. 
 
Figura 11 - Permitindo o acesso controlado dos atributos privados com funções publicas. 

![imagem 11](https://github.com/user-attachments/assets/bed07cb5-bdda-4e75-9cc4-7a39434755fd)

Fonte: Acervo dos autores. 

## 4.2 - Banco de Dados 
Usando o conteúdo aprendido na matéria de banco de dados, foi realizado o 
seguinte modelo lógico de banco de dados: 
Figura 12 - Modelo Lógico de Banco de Dados. 
 
![imagem-12](https://github.com/user-attachments/assets/79d042b8-0eb6-477b-baf2-baf8228ff7a7)

Fonte: Acervo dos Autores. 
Há 3 entidades que são: Endereco, Usuario e Grafico. 
● Usuario:  armazena informações de registro do usuário 
● Endereco: armazena as informações da residência do usuário. 
● Grafico: é onde ficam armazenados os dados de consumo de água de 
todos os meses. 
Esse modelo lógico foi útil para ter uma compreensão maior de como iriamos 
implementar o banco de dados MySQL, onde integramos com a aplicação JAVA. 