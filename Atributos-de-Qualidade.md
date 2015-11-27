# Cenário 1
**Fonte:** Ser humano cadastando um novo empréstimo.  
**Estímulo:** Tentativa de cadastro de um novo empréstimo para um aluno que já possui 3 (três) empréstimos.  
**Artefatos:** Métodos de validação do cadastro.  
**Ambiente:** Sistema online em funcionamento normal.  
**Resposta:** Mensagem de crítica bloqueando o cadastro.  
**Medida da resposta:** Surgimento de uma mensagem de crítica informando que o máximo de empréstimos para aquele aluno foi atingido e assim empedindo a realização de um novo.       

## Security Tactics
**Resist Attacks**  
**Identify Actors:** identify the source of any external input to the system.  
**Justificativa:** Garante que o empréstimo, obrigatoriamente, deverá ser realizado apenas para alunos que possuam menos de 3 (três) empréstimos.  

