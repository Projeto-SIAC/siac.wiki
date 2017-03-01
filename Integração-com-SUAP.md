Este documento visa apontar necessidades para ocorrer uma integração básica deste projeto, SIAC, com os dados do SUAP.

São apenas necessário: a autenticação (e autorização) e os dados acadêmicos.

#### 1. Autenticação e Autorização

É necessário realizar a autenticação com o SUAP para cada tipo de usuário.

> Ex.: professores possuem acesso a mais funcionalidades do que alunos.

Com a matrícula e senha, deve ser possível identificar o tipo de usuário e seus dados básicos como nome e foto.

#### 2. Dados Acadêmicos

Com a matrícula do aluno, deve ser possível acessar suas turmas/disciplinas, bem como seu curso e sua diretoria.

Com a matrícula do professor, deve ser possível acessar suas turmas (e alunos) e disciplinas que ele pode lecionar.

***

Com esses dois requerimentos, podemos oferecer:

- Cadastro e gerenciamento de questões por disciplinas
- Realização de autoavaliações
- Realização de avaliações acadêmicas [1]
- Realização de avaliação de certificação [2]

***

[1] Para oferecer o cadastramento da nota diretamente no SUAP, é preciso ter essa funcionalidade disponibilizada na API do SUAP

[2] Professores podem montar avaliações para certificar alunos e outros usuários, como servidores administrativos