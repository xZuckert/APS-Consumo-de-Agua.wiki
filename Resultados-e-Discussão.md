# 5 - RESULTADOS E DISCUSSÃO 
Ao iniciar a aplicação, a primeira interface apresentada ao usuário é a tela de 
login, onde este deve inserir seu CPF e senha para acessar o sistema. Nessa etapa, 
há também a opção de realizar um novo cadastro. 
Figura 13 - Tela de Login. 
 
![imagem-13](https://github.com/user-attachments/assets/ec6f5bd5-ec03-496e-afb2-7ceaa1d822ad)

Fonte: Acervo dos Autores. 
 
Caso opte pelo registro, o usuário deve preencher todas as informações 
solicitadas, que são armazenadas em um banco de dados. Essas informações 
incluem a senha, que é salva de forma criptografada utilizando a biblioteca bcrypt, 
garantindo maior segurança no armazenamento dos dados sensíveis. 
Figura 14 - Tela de Registro. 

![imagem-14](https://github.com/user-attachments/assets/37c2ee51-3a8d-4ade-9396-2915c6471692)

Fonte: Acervo dos autores. 
 
Figura 15 - Senhas criptografadas. 
 
![imagem-15](https://github.com/user-attachments/assets/339c1af1-27e6-476f-8438-55f8aa255582)

Fonte acervo dos autores. 

A aplicação utiliza a biblioteca bcrypt para realizar a criptografia das senhas 
dos usuários de forma segura. Esse mecanismo funciona a partir da junção da 
senha informada com um número aleatório denominado salt. Essa combinação é 
então processada por um algoritmo de hashing, que gera um valor criptografado 
com comprimento fixo de 60 caracteres. O resultado desse processo, conhecido 
como hash, é armazenado no banco de dados, em vez da senha original. 
Durante o processo de autenticação, o sistema recupera do banco de dados o hash 
da senha associado ao CPF informado pelo usuário. Em seguida, o algoritmo Bcrypt 
utiliza esse hash, que já contém o salt embutido, para realizar a verificação. A senha 
digitada é processada e comparada com o hash armazenado. Caso a verificação 
seja bem-sucedida, o acesso é concedido. 
Após o login bem-sucedido, o usuário é redirecionado para a aba Home, que 
funciona como o painel principal da aplicação. Nessa interface, é possível visualizar, 
adicionar ou atualizar gráficos relacionados ao consumo de água. Os dados 
inseridos no gráfico devem ser informados em metros cúbicos (m³), com base na 
fatura de água do usuário. Abaixo do gráfico exibido, são apresentadas informações 
adicionais, como a média de consumo. O gráfico também inclui uma linha horizontal 
que representa o consumo ideal de água, conforme os parâmetros previamente 
definidos no sistema. Caso a média de consumo registrada ultrapasse esse valor de 
referência, é exibida uma mensagem alertando o usuário sobre a necessidade de 
reduzir o consumo. 
Figura 16 - Tab Home da aplicação. 
 
![imagem-16](https://github.com/user-attachments/assets/e8eb10dc-dfab-44b0-b72d-aa8577352080)

Fonte: Acervo dos autores. 
A interface possui um menu de navegação localizado na parte inferior da 
aplicação, que permite ao usuário alternar entre diferentes abas.  
Figura 17 - Menu de navegação 

![imagem-17](https://github.com/user-attachments/assets/19e7e791-9bf9-40ca-93b0-b906e6831751)

Fonte: Acervo dos autores. 
Na aba Usuário, é possível visualizar os dados cadastrais e alterar a 
quantidade de pessoas que residem no mesmo domicílio. Essa informação é 
essencial, pois influencia diretamente no cálculo do consumo ideal de água exibido 
nos gráficos. 
Figura 18 - Tab Usuário da aplicação. 

![imagem-18](https://github.com/user-attachments/assets/0daf1c38-35b4-4472-8cd5-7f4f5e39086e)

Fonte: Acervo dos autores. 
 
Por fim, na aba Gráficos, o usuário tem uma visão geral do consumo de água 
ao longo dos anos cadastrados. Essa tela também oferece a possibilidade de 
selecionar o tipo de gráfico a ser exibido, sendo possível alternar entre os formatos 
de barra, linha ou área, conforme a preferência do usuário. 
Figura 19 - Tab Gráficos da aplicação. 
 
![imagem-19](https://github.com/user-attachments/assets/77b48866-efaf-4b32-a236-66819c53182e)

Fonte: Acervo dos autores. 