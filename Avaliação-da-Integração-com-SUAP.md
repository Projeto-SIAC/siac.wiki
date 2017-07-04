Já havíamos documentado [sobre uma integração básica com SUAP](Integração-com-SUAP). Neste novo documento, temos o objetivo de avaliar a [API (v2) do SUAP](https://suap.ifrn.edu.br/api/docs/).

## Autenticação e Autorização :white_check_mark: 

Com o *endpoint* `/api/v2/autenticacao/token/` já é possível realizar a autenticação. Para a autorização temos o *endpoint* `/api/v2/minhas-informacoes/meus-dados/` que informa o tipo do vínculo. **Precisaremos apenas conhecer os tipos de vínculos possíveis**.

## Disciplinas :warning: 

Com os *endpoints* `/api/v2/minhas-informacoes/boletim/{ano_letivo}/{periodo_letivo}/` e `/api/v2/minhas-informacoes/meus-diarios/{ano_letivo}/{periodo_letivo}/` é possível obter as disciplinas dos alunos e dos professores. Porém não há um identificador para cada disciplina, apenas o nome. **Seria interessante um identificador melhor**.

## Turmas :white_check_mark:

Com os *endpoints* citados anteriormente, podemos obter as turmas dos alunos e dos professores.

## Agendamento de Avaliação :no_entry_sign:

Não há *endpoint* para tal. **Está vetado por enquanto a inserção de dados no SUAP**.

## Salas e Locais de Avaliação  :red_circle: 

Não há *endpoint* para tal. Seria necessário **o `nome` e uma  `descrição` sobre a localização**.

## Avaliação de Reposição e Justificação de Falta :red_circle: 

Não há *endpoint* para tal. Seria necessário **uma listagem dos alunos (com `matricula`) que justificaram e estão aptos para realizar a reposição**.

## Resultados de Avaliação :no_entry_sign:

Não há *endpoint* para tal. **Está vetado por enquanto a inserção de dados no SUAP**.

## Envio de Mensagens :no_entry_sign:

Não há *endpoint* para tal. **Está vetado por enquanto a inserção de dados no SUAP**.
