Cenário de negócio / Concepção
1.	As crianças estão passando muito tempo utilizando aparelhos eletrônicos.
2.	As crianças passam muito tempo em aparelhos eletrônicos, ao invés de investir esse tempo em algo mais produtivo como por exemplo: ler um livro, estudar, entre outros.
3.	O nosso aplicativo irá bloquear o aparelho eletrônico das crianças após um tempo pré-setado pelos pais ou responsáveis, o aparelho se tornará inutilizável com exceção de fazer ligações.
4.	Nosso cliente e usuário serão os pais que desejam implementar e instalar o aplicativo no celular de seus filhos, e os envolvidos será seus próprios filhos.
5.	Os principais critérios que iremos usar serão: facilidade de acesso para os pais, segurança a ser implementada com senha para os responsáveis.


Modelo de caso de uso

1.	Atores:

Pais/ Responsável: cadastrar, logar, sincronizar o aplicativo com o aparelho do filho, definir o tempo limite, aprovar o desbloqueio.

Criança : utilizar o dispositivo, solicitar desbloqueio.

2.	Casos De Usos:
a.	Cadastrar novo usuário: pai se cadastra por meio de um formulário e após isso cadastra o filho.
b.	Logar no sistema: entra na conta com o ID fornecido após o cadastramento por meio do formulário.
c.	Sincronizar aparelho do filho: clica na tela de sincronizar colocando juntamente na tela o ID do filho.
d.	Definir	tempo limite: irá clicar na tela de definir tempo, após isso o sistema irá pré-setar o tempo. 	
e.	Desbloquear aparelho do	filho: irá clicar na tela de desbloquear o aparelho do filho, e o sistema automaticamente liberará o aparelho.
3.	Especificação de casos de usos:

![imagem_2023-03-14_002819512](https://user-images.githubusercontent.com/111023379/224885874-96ba7100-af16-46f9-a380-646d983bea64.png)


 
4.	Diagrama de caso de uso.
 
![teste](https://user-images.githubusercontent.com/111023379/224879118-aedfc9cd-d2d5-4ce9-b0cb-f01dbca6e34a.png)


TG2
1.
                                           Modelo de Domínio


![imagem_2023-03-13_132852217](https://user-images.githubusercontent.com/111023379/225069247-2e177fd1-57da-4e6d-9327-d301aa5e2c44.png)

3. Usamos o exemplo de padrão de análise do Concerto Objeto, em nosso caso Era estritamente necessário que em nosso aplicativo fosse utilizado o Log Bloqueador pois com isso seria possível que o pai ou responsável conseguisse ver que horas ele tinha deixado pré-setado o celular da criança e quantas horas ele tinha deixado ela utilizar

Prototipação
Principais Elementos: ID do responsável, ID da criança, Sincronização de dispositivo, Definição de tempo.
Principais Objetivos: Sincronizar o ID do responsável com o ID da criança e definir o tempo que o responsável julgar ser correto a criança permanecer no dispositivo.


Prototipação

2. https://www.figma.com/file/DN5Ds4Dcq7AjnQhrqRCK0P/Untitled?node-id=0%3A1&t=wRTLXrs23RceCGsT-1

TG3 - Levantamento e especificação de requisitos
Levantamento de requisitos:

1.
 
![imagem_2023-03-19_164309020](https://user-images.githubusercontent.com/111023379/226204944-58f54396-7898-4c57-b024-92ff8eb28a5a.png)

2.

![image](https://user-images.githubusercontent.com/111023379/226205326-6ce04422-003b-4297-9a2e-133a79736b45.png)

Especificação de requisitos:

1.

Introdução
Este documento é o repositório de todos os requisitos do bloqueador não documentados nos casos de uso.


Segurança
•	Toda utilização requer autenticação do usuário.
•	Para pais/responsáveis e filhos, a autenticação deve ser realizada utilizando duplo fator de verificação (pais/responsável lança uma request para o celular do filho para sincronizar e após isso o filho aceita em seu celular).
•	Facilidade de recuperação de senha

Usabilidade
Fatores Humanos
•	Os pais/responsáveis poderão ver os logs do filho no sistema
•	Os pais/ responsáveis poderão definir tempo no formato(hh:mm:ss)
Velocidade, facilidade e processamento isento de erros são de importância primordial no nosso sistema de bloquear de telas, pois os pais/responsáveis desejam utilizar o aplicativo rapidamente, senão eles poderão não utilizar nosso aplicativo por consequência da demora da utilização.

Confiabilidade
•	Facilidade do sistema utilizar os dados
•	Banco de dados criado de uma forma coesa e de fácil utilização dos sistema 
•	Bloqueador não irá interferir quando o aparelho estiver desbloqueado

Desempenho
A sincronização do aparelho do pais/responsáveis com o aparelho do filho deverá ser feita de maneira extremamente rápida (no máximo 1 minuto).
O login deverá ser autenticado pelo sistema de maneira rápida e expressiva.

2. usamos o template

3.

![image](https://user-images.githubusercontent.com/111023379/226205464-cb62235c-8eb1-470a-b92a-a763f222e7c3.png)

4.

![image](https://user-images.githubusercontent.com/111023379/226205501-fa91f148-0168-457e-abdf-512ca4aa6616.png)

5.

![image](https://user-images.githubusercontent.com/111023379/226210378-a069be26-9709-43bb-b935-73fa82ee929b.png)





















