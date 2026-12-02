\# Verificação dos artefatos



\## Verificações da prática de configuração



1\. Conferir se o README foi obtido pela clonagem do repositório.

2\. Conferir se o Git identifica a alteração do README e os dois arquivos novos.

3\. Revisar o conteúdo dos três documentos antes de prepará-los para o commit.

4\. Conferir se o commit contém somente os três artefatos previstos.

5\. Publicar o commit no GitHub.

6\. Abrir os arquivos no GitHub e comparar seu conteúdo com a versão local.

7\. Comparar o identificador do último commit local com o apresentado no GitHub.

8\. Conferir a situação do repositório após o envio.



Os resultados dessas verificações serão registrados no relatório com as evidências da execução.



\## Testes planejados para o aplicativo



\### Caso 1 — Observação preenchida



Entrada: cadastro da inspeção do Talhão 3, com data 16/11/2026, responsável fictício João, situação Pendente e observação “A chuva interrompeu o acesso ao talhão”.



Procedimento planejado: preencher os campos, salvar e abrir novamente o registro.



Resultado esperado: a observação e os demais dados permanecem iguais aos informados.



Resultado observado: não disponível; teste não executado. O aplicativo não foi implementado nesta prática.



\### Caso 2 — Observação vazia



Entrada: cadastro da inspeção do Talhão 3, com data 16/11/2026, responsável fictício João, situação Pendente e observação em branco.



Procedimento planejado: preencher os campos obrigatórios, salvar e abrir novamente o registro.



Resultado esperado: o cadastro é aceito, os campos obrigatórios são preservados e a observação permanece vazia.



Resultado observado: não disponível; teste não executado. O aplicativo não foi implementado nesta prática.



\### Caso 3 — Talhão ausente



Entrada: atividade Inspeção, data 16/11/2026, responsável fictício João e situação Pendente, deixando o talhão vazio.



Procedimento planejado: tentar salvar sem preencher o talhão.



Resultado esperado: o sistema informa a obrigatoriedade do talhão e não salva o registro.



Resultado observado: não disponível; teste não executado. O aplicativo não foi implementado nesta prática.



\### Caso 4 — Consulta por situação



Entrada: uma inspeção do Talhão 3 como Pendente e uma conferência do Talhão 5 como Concluída, ambas com data e responsável preenchidos.



Procedimento planejado: consultar a situação Pendente e depois a situação Concluída.



Resultado esperado: o filtro Pendente apresenta somente a inspeção do Talhão 3; o filtro Concluída apresenta somente a conferência do Talhão 5. Os dados exibidos correspondem aos registros.



Resultado observado: não disponível; teste não executado. O aplicativo não foi implementado nesta prática.



\## Colaboração e controle das mudanças



Se uma pessoa definir a observação como obrigatória e outra mantê-la como opcional, os documentos e a implementação poderão ficar incompatíveis.



Para reduzir esse risco, a equipe deve consultar a versão compartilhada, discutir a regra e revisar os arquivos afetados antes de publicar a alteração. A mensagem do commit deve indicar o que mudou, e o histórico deve permitir localizar essa versão.



\## Limite do controle de versão



O Git registra as versões dos arquivos, mas não confirma se uma regra de negócio está correta. O envio ao GitHub precisa ser acompanhado de revisão e, quando houver código executável, dos testes correspondentes.

