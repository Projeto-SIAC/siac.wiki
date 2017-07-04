Este documento visa apontar necessidades para ocorrer uma integração básica deste projeto, SIAC, com os dados do SUAP.

> Veja [a avaliação da API (v2) do SUAP](Avaliação-da-Integração-com-SUAP).

## Autenticação e Autorização

O SIAC deve ser acessado utilizando as credenciais do SUAP. O SUAP deve ainda informar, de acordo com a matrícula, a categoria do usuário: se aluno, professor ou servidor. A partir disso o SUAP deve oferecer o perfil do usuário com nome, foto, matricula, se professor ou aluno: turmas, período letivo atual; e se aluno: curso e diretoria.

## Disciplinas

O SUAP deve oferecer as disciplinas lecionadas pelo professor autenticado. As disciplinas serão utilizadas para garantir autorização ao professor para cadastrar questões para cada disciplina.

## Turmas

O SUAP deve oferecer as turmas lecionadas pelo professor autenticado e as turmas vinculadas ao aluno autenticado. Todas referentes ao período vigente do aluno e do professor. As turmas serão utilizadas para garantir a relação professor-aluno nos agendamento de avaliação.

## Agendamento de Avaliação

O SUAP deve oferecer uma interface/serviço para agendar avaliações a partir do SIAC, de forma que seja possível agendar uma avaliação com os dados do professor que agendou, a disciplina da avaliação, a data e hora, o local de realização (geralmente um laboratório de informática) e a turma relacionada.

## Salas e Locais de Avaliação

O SUAP deve oferecer as salas e locais de provas disponíveis para o professor, no SIAC, marcar a prova. Geralmente os laboratórios de informática serão os mais procurados para serem realizadas as avaliações.

## Avaliação de Reposição e Justificação de Falta

O SUAP deve oferecer os alunos que faltaram à avaliação acadêmica e são aptos (perante a justificação) a realizar a avaliação de reposição.

## Resultados de Avaliação

O SUAP deve oferecer uma interface/serviço para o SIAC enviar os resultados das avaliações acadêmicas, permitindo que seja inserido um bimestre referente à avaliação, um peso para avaliação e a nota de cada aluno que realizou a mesma.

## Envio de Mensagens

O SUAP deve oferecer uma interface/serviço para o SIAC notificar os alunos a partir de mensagens (similares às enviadas pelos professores) sobre agendamento de provas, resultados e outras notificações.
