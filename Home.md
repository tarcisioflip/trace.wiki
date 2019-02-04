Apresentação
A Fênix foi fundada em 2017 por profissionais da área de computação que decidiram
se dedicar ao segmento do desenvolvimento de software. Seu princípio é a
combinação de software estruturado e qualidade no atendimento ao cliente e usuário
final.
Sua experiência baseia-se no atendimento a clientes de segmentos como
distribuição, importação, comércio eletrônico, indústria, serviços, construção civil,
editoras, entretenimento digital e outros, em empresas com operações em diferentes
estados do Brasil, nacionais e multinacionais, com portes e perfis variados.
A Fênix tem como seu maior diferencial a união da tecnologia de software com a
qualidade da prestação de serviços e do atendimento. A Fênix orgulha-se em manter
e satisfazer clientes em parcerias de longo prazo. Entender o negócio de cada
empresa e tem como prioridade garantir que qualquer cliente esteja plenamente
satisfeito com o atendimento e com seu produto.
5



Requisitos Funcionais
RF01: O sistema deverá permitir o Coordenador manter Professor.
RF02: O sistema deverá cadastrar Aluno.
RF02.1: O sistema deverá exigir Login do Aluno para utilização.
RF03: O sistema deverá permitir o Professor e Aluno manter Aluno.
RF04: O sistema deverá permitir o Professor manter Curso.
RF05: O sistema deverá permitir o Professor manter Matérias.
RF06: O sistema deverá permitir o Professor manter Eventos
RF07: O sistema deverá permitir o Aluno manter Grupo.
RF08: O sistema deverá permitir o Aluno selecionar Eventos.
RF09: O sistema deverá permitir o Aluno entregar Trabalho.
RF10: O sistema deverá permitir o Professor controle Entregas.




Requisitos Não Funcionais
RNF01: O tempo de resposta do sistema não deve ultrapassar 5 segundos.
RNF02: O sistema poderá ser operacionalizado nas plataformas Windows e IOS.
RNF03: A base de dados deve ser protegida para apenas usuários autorizados.
RNF04: O sistema deverá estar disponível 24*7(Hora*Dia).



Diagrama de Casos de Uso

Telas do Usuário Administrador
Usuário: Administrador – Tela Curso
Tela responsável por cadastrar e consultar novos cursos.
Aqui o usuário (Administrador) irá cadastrar um novo curso. Terá um id (1001), o
curso e sua área de conhecimento.
O usuário (Professor) poderá se vincular aos cursos disponibilizados pelo
administrador.
O usuário (Aluno) poderá visualizar os cursos disponibilizados pelo o administrador e
se vincular no momento do cadastro.
Permissões do Administrador: Visualizar, editar e adiciona novos cursos.
Permissões do Professor: Visualizar cursos disponíveis, podendo se vincular aos
cursos.
Permissões do Aluno: Visualizar cursos disponíveis, podendo se vincular um curso.
Usuário: Administrador – Tela Turma
Tela responsável por cadastrar, editar e consultar novas turmas.
Aqui o usuário (Administrador) irá cadastrar uma nova turma. Terá um id (Exemplo:
2003) definida automaticamente pelo o sistema, uma sigla (Exemplo: 3ADS, 5MED)
definida pelo o Administrador, o semestre em que essa turma se encontra e o Curso
dessa turma.
Permissões do Administrador: Visualizar, editar e adiciona novas turmas.
Permissões do Professor: Visualiza lista de turmas e alunos vinculados a mesma.
Permissões do Aluno: Visualiza turmas disponíveis e se vincula a mesma no ato do
cadastro.
Usuário: Administrador – Tela Matéria
Tela responsável por cadastrar, editar e consultar novas matérias.
Aqui o usuário (Administrador) irá cadastrar uma nova matéria. Terá um id (Exemplo:
3001) definido automaticamente pelo o sistema, o título (Exemplo: Sistema Cliente
Servidor) e sua devida carga horária.
Permissões do Administrador: Visualizar, editar e adiciona novas matérias



Usuário: Administrador – Tela Professor
Tela responsável por cadastrar, editar e adicionar novos professores.
Aqui o usuário (Administrador) irá cadastrar um novo professor. Terá um id
(Exemplo: 4001) definido automaticamente pelo o sistema, o nome completo, o seu
E-mail, será definido os cursos que o mesmo ministra (Exemplo: Gestão de TI,
Análise e Desenvolvimento de Sistemas), seu CPF e a Senha para acesso.
Permissões do Administrador: Visualizar, editar e adiciona novos professores.
Usuário: Administrador – Tela Aluno
Tela responsável por cadastrar, editar e adicionar novos alunos.
Nessa tela o usuário (Administrador) terá a função de visualizar, editar e excluir os
alunos independente do curso ou turma. Os atributos a serem preenchidos são:
Rgm, Nome, Email, CPF, Curso, Turma, Senha.
Permissões do Administrador: Visualizar, editar e excluir.



Telas do Usuário Professor
Usuário: Professor - Tela Evento
Tela responsável por cadastrar os eventos do semestre.
Aqui o usuário (Professor) irá lançar os eventos do semestre, assim colocando as
definições do mesmo, como um titulo do evento (Exemplo: Calculadora Android),
uma data de entrega, horário de entrega, o curso destinado a essa tarefa, a turma,
quantidade máxima permitida de integrantes e um campo para observações. Um id
(Exemplo: 5001) será gerado automaticamente.
Permissões do Professor: Visualizar, editar e adiciona novos eventos.
Usuário: Professor - Tela Controle de Entregas
Tela responsável visualizar equipes que se vincularam a o evento em especifico
podendo assim o professor atribuir uma nota.
Nessa tela o professor irá visualizar todas as equipes que realizaram os trabalhos
tais como seu anexo, podendo assim atribuir uma nota para o trabalho realizado. Os
campos dessa respectiva tela são:
Id gerado automaticamente pelo o sistema (Exemplo: 5001), o nome da equipe dado
pelo o Aluno, data que a equipe se incluiu juntamente com o horário, lista de
membros dessa equipe. 



Telas do Usuário Aluno
Usuário: Aluno – Tela Aluno
Tela responsável por cadastrar aluno
Nessa tela o próprio aluno efetua seu cadastro preenchendo todas as informações
necessárias as seguintes informações são pedidas:
Rgm, Nome, E-mail, CPF, Curso, Turma, Senha.
Após essas informações serem preenchidas apenas o usuário Administrador poderá
alterar ou excluir os dados.
Usuário: Aluno – Tela Perfil
Tela responsável por visualizar informações do aluno.
O aluno após criar seu cadastro apenas o usuário (Administrador) poderá alterar
essas informações, exceto o campo de e-mail que poderá ser atualizado também
pelo o próprio aluno.
Permissões do Aluno: atualizar E-mail cadastrado.
Usuário: Aluno – Tela Consulta Evento
Tela responsável por inserir equipe em um determinado evento
Nessa tela o aluno vai visualizar todas os eventos referentes a seu curso e turma,
assim escolhendo um para incluir sua equipe.
Usuário: Aluno – Tela Incluir Equipe
Após escolher evento para incluir sua equipe, as informações a serem preenchidas
são: RGM dos integrantes e respectivos nomes, assim também o nome da equipe.
Permissões do Aluno: Incluir sua equipe e um determinado evento.


Manter Curso
 Nome do Caso de Uso: manter curso
 Finalidade: Cadastrar o nome do curso em uma área de conhecimento.
 Autor: Administrador/coordenador do curso
 Usabilidade: Acessado no cadastro de Curso e alteração/exclusão.
 Pré-condições: área de conhecimento deverá estar cadastrada anteriormente.


Manter Turma
 Nome do Caso de Uso: manter turma
 Finalidade: Cadastrar o nome da turma e a sigla. Atribuir em um curso e
também em um semestre.
 Autor: Administrador/coordenador do curso
 Usabilidade: Acessado no cadastro de turma e alteração/exclusão.
 Pré-condições:
 Curso deverá estar cadastrado anteriormente.
 Semestre deverá estar cadastrado anteriormente.


Manter Matéria
 Nome do Caso de Uso: manter matéria
 Finalidade: Cadastrar o nome da matéria e inserir a carga horária da mesma.
 Autor: Administrador/coordenador do curso
 Usabilidade: Acessado no cadastro de matéria e alteração/exclusão.
 Pré-condições: Não há


Manter Professor
 Nome do Caso de Uso: manter professor
 Finalidade: Cadastrar o nome do professor, E-mail, Cursos, Turmas, CPF e
senha
 Autor: Administrador/coordenador do curso
 Usabilidade: Acessado no cadastro de professor e alteração/exclusão.
 Pré-condições: Cursos e Turmas estarem previamente cadastrados.


Manter Aluno
 Nome do Caso de Uso: manter aluno
 Finalidade: Cadastrar RGM, nome, sobrenome, e-mail. Atribuir o aluno em um
curso e em uma turma.
 Autores:
 Administrador/coordenador do curso
 Aluno
 Usabilidade: Acessado no cadastro de aluno e alteração/exclusão.
 Pré-condições:
 Curso deverá estar cadastrado anteriormente.
 Turma deverá estar cadastrado anteriormente. 


Professor
Manter Evento
 Nome do Caso de Uso: manter evento
 Finalidade: Finalidade: Cadastrar título do evento, data da entrega, hora da
entrega, observação, selecionando o curso, turma e quantidade de membros
 Autores:
 Professor
 Usabilidade: Acessado no cadastro de eventos e alteração/exclusão.
 Pré-condições:
 O curso terá que estar cadastrado anteriormente
 A matéria terá que estar cadastrada anteriormente
 A turma terá que estar cadastrada anteriormente
Controlar Entrega
 Nome do Caso de Uso: controle de entrega
 Finalidade: Finalidade: Atribuir notas a equipes
 Autores:
 Professor
 Usabilidade: Acessado no cadastro de eventos e alteração/exclusão.
 Pré-condições:
 As equipes terão que estar cadastradas anteriormente. 


Aluno
Manter Aluno
 Nome do Caso de Uso: manter aluno
 Finalidade: atualizar dados dos do Aluno
 Autores:
 Aluno
 Usabilidade: Acessado no perfil alteração do aluno.
 Pré-condições:
 O aluno deverá ter feito seu cadastro anteriormente
Entrega Trabalho
 Nome do Caso de Uso: entrega trabalho
 Finalidade: incluir equipe no evento assim como também o anexo
 Autores:
 Aluno
 Usabilidade: Acessado no perfil eventos do aluno.
 Pré-condições:
 O evento deverá ser criado pelo o professor anteriormente
 Todos os membros do grupo deverão ter feito o cadastro no sistema