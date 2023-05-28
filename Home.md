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

https://docs.google.com/document/d/1TLFYYI2_PuGH74cglJ8tFnqbIrAlQVBCMs31mb70Yes/edit

TG4 - Modelos de interação com aplicação de padrões GRASP

![image](https://github.com/felipih/TG1---Cen-rio-de-neg-cio-concep-o-do-sistema-e-modelo-de-caso-de-uso/assets/111023379/add58166-8aee-4c87-a6d0-1b9ca061f35e)
Utilizamos o padrão de Coesão alta, pois o sincronizador foi criado somente a partir do SincronizarController. Sendo assim, foi utilizado somente para sincronizar.
Utilizamos também o padrão de criador, pois foi necessário que uma classe criasse outra classe(Sincronizador).
foi usado o padrão de indireção, pois para o sincronizar depende do Sincronizador Controller para acontecer.
Utilizamos o padrão de Controlador, pois criamos alguns controladores para receber e tratar as mensagens.
Utilizamos o padrão de Acoplamento Baixo de forma indireta, pois as classes dependem de outras classes para execução.

TG5 - Modularização - Diagrama de componentes
![image](https://github.com/felipih/TG1---Cen-rio-de-neg-cio-concep-o-do-sistema-e-modelo-de-caso-de-uso/assets/111023379/9e314c54-072c-4301-8bc3-04cf630037fd)
O motivo é que o banco de dados(interface provedora) prove para o autenticador e o autenticador é requerido(interface requerida) para autenticar usando dados do SGBD, depois o autenticador(interface provedora) envia os dados para o LoginController(interface requerida) necessários para logar. o SGBD(interface provedora) prove para o Sincronizar Controller(interface requerida), pois ele é o único que pode criar e prover dados para o sincronizador(interface requerido do SincronizarController).

TG6 – Descrição da arquitetura do sistema
![image](https://github.com/felipih/TG1---Cen-rio-de-neg-cio-concep-o-do-sistema-e-modelo-de-caso-de-uso/assets/111023379/2a08aec7-6457-4336-8a97-864e79827053)


























