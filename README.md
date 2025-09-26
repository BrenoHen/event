### Ao iniciar o projeto Springboot, para acessar o Banco de Dados em memória acesse:
``http://localhost:8080/h2-console``

> as infos para conectar no BD estão no 
``src/main/resources/application-test.properties``

> sugestao de consulta no banco:
```
SELECT
    pa.participante_id,
    p.id,
    p.nome,
    p.email,
    pa.atividade_id,
    a.id,
    a.nome,
    a.preco,
    c.id,
    c.descricao,
    b.id,
    b.inicio,
    b.fim
FROM
    tb_participante_atividade AS pa
INNER JOIN
    tb_participante AS p ON pa.participante_id = p.id
INNER JOIN
    tb_atividade AS a ON a.id = pa.atividade_id
INNER JOIN
    tb_categoria AS c ON a.categoria_id = c.id
INNER JOIN
    tb_bloco AS b ON a.id = b.atividade_id;
```