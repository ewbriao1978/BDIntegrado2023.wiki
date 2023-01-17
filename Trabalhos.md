# Trabalho 2

1) (1.0) Implemente o Trabalho 1 no SGBD PostgreSQL usando instruções SQL
2) (1.0) Insira pelo menos 2 registros em cada tabela, atualize 1 registro de cada tabela e remova 1 registro de qualquer tabela.

**Valor:** 2 

**Prazo:** 12/12

***

# Trabalho 1 

* Um Laboratório tem vários equipamentos. Cada Laboratório tem um identificador único, um nome e está localizado em um pavilhão.
* Um Equipamento pertence, exclusivamente, a um laboratório. Cada Equipamento tem um identificador único, uma descrição e é de um tipo. Para cada Tipo temos que armazenar seu identificador único e seu nome;
* Cada Equipamento é de um Tipo. Dentro de um mesmo laboratório há equipamentos de diversos Tipos (monitor, gabinete, mouse e etc).
* Um Equipamento pode sofrer diversos serviços de manutenção mas um serviço de manutenção é exclusivo a somente um único Equipamento.
* Um Técnico é responsável, exclusivamente, por seus Serviços de manutenção. Ao longo do tempo, um Técnico pode ter diversos Serviços. 
* Para cada Serviço precisamos armazenar a descrição do problema, o diagnóstico, a data/hora da criação do serviço (com valor padrão o timestamp atual), a solução realizada e a data/hora da inserção da solução. Além disso, cada Serviço tem um identificador único. Além disos, cada Serviço possui um status. O status pode ser: C (criado),  A (andamento) e F (Finalizado). 
* Cada Técnico tem um identificador único, nome e cpf (também único).

1) (1.0) Construa o DER
2) (1.0) Construa o Modelo Relacional
<!--3) (0.5) Construa o script SQL
4) (0.5) Insira pelo menos 3 tuplas para cada tabela criada
-->

**Valor:** 2 

**Prazo:** 24/10