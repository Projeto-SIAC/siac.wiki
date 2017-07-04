# Avaliação da Integração com SUAP

Já havíamos documentado [sobre uma integração básica com SUAP](Integração-com-SUAP). Neste novo documento, temos o objetivo de avaliar a [API (v2) do SUAP](https://suap.ifrn.edu.br/api/docs/).

## Autenticação e Autorização :white_check_mark: 

Com o *endpoint* `/api/v2/autenticacao/token/` já é possível realizar a autenticação. Para a autorização temos o *endpoint* `/api/v2/minhas-informacoes/meus-dados/` que informa o tipo do vínculo. **Precisaremos apenas conhecer os tipos de vínculos possíveis**.

## Disciplinas :warning: 

Com os *endpoints* `/api/v2/minhas-informacoes/boletim/{ano_letivo}/{periodo_letivo}/` e `/api/v2/minhas-informacoes/meus-diarios/{ano_letivo}/{periodo_letivo}/` é possível obter as disciplinas dos alunos e dos professores. Porém não há um identificador para cada disciplina, apenas o nome. **Seria interessante um identificador melhor**.

## Turmas :white_check_mark:

Com os *endpoints* citados anteriormente, podemos obter as turmas dos alunos e dos professores.

## Agendamento de Avaliação :red_circle:

Não há *endpoint* para tal. 

## Salas e Locais de Avaliação  :red_circle: 

Não há *endpoint* para tal. 

## Avaliação de Reposição e Justificação de Falta :red_circle: 

Não há *endpoint* para tal.

## Resultados de Avaliação :red_circle: 

Não há *endpoint* para tal.

## Envio de Mensagens :red_circle:

Não há *endpoint* para tal.
