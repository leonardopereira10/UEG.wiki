> Neste primeiro momento, vamos utilizar esta seção Wiki para planejamento.\
> Podemos fazer aqui o que foi acordado na reunião terça.

# Definir o tipo de dado de cada atributo na classe.
_**Regra:**_ Colocar na mesma ordem em que estão no banco de dados\
_**Observação**_: Classes ficam no singular\
_**Convenção**_: Todas as classes de persistência seguirão o seguinte padrão para nomes: persist<nome>

1.  **Pessoa**\
    QString cpf;\
    QString nome;\
    QDate dtNascimento;\
    QString endereco;\
    QString setor;\
    int cidade;\
    int estado;\
    QString telefone;\
    QString email;

2. **Aluno**\
    int matricula;\
    QDate ano;\
    int curso;

3. **Professor**\
   QString graduacao;\
   QString titulacao;


4. **Curso**\
     int idCurso;\
     QString curso;\
     float duracao;

5. **Matricula**\
    (ID presente apenas no BD)\
    int CodDisciplina;\
    int CodAluno;//Matricula do aluno no curso\
    float nota1;\
    float nota2;\
    float media;\
    int ano;\
    int semestre;