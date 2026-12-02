\# Requisitos do registro de atividades



\## Finalidade



Permitir que a equipe de operações identifique qual serviço ficou pendente, em qual talhão ele será realizado e quem é o responsável.



\## Campos obrigatórios



\- Talhão.

\- Atividade.

\- Data.

\- Responsável.

\- Situação: Pendente ou Concluída.



\## Campo opcional



Observação: informação complementar para explicar uma pendência.



\## Exemplo fictício



Talhão: 3.

Atividade: inspeção.

Data: 16/11/2026.

Responsável: João.

Situação: Pendente.

Observação: A chuva interrompeu o acesso ao talhão.



\## Critérios de aceitação



1\. O cadastro completo deve preservar os dados informados.

2\. A ausência de um campo obrigatório deve impedir a gravação e apresentar um aviso.

3\. A observação preenchida deve ser preservada.

4\. A observação vazia não deve impedir a gravação quando os campos obrigatórios estiverem preenchidos.

5\. A consulta de pendências deve mostrar as atividades pendentes e excluir as concluídas.



\## Impacto da alteração



A inclusão da observação afeta o formulário, o armazenamento e a preparação dos testes. Essas partes precisam usar a mesma definição: o campo é opcional.



Na rotina da fazenda, a observação pode explicar por que uma inspeção não terminou. Isso ajuda a equipe a planejar a retomada do serviço, embora a informação ainda dependa de um preenchimento claro e atualizado.



\## Limite desta documentação



Este arquivo registra os requisitos planejados. Sua criação não comprova a implementação ou a execução dos testes do aplicativo.

