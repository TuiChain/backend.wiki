**As principais diferenças entre os tokens DRF e JWT:**

## DRF token
* Um token para todas as sessões
* Não tem duração pré-definida, não expira enquanto autenticado

## JWT token
* Um token por sessão
* Cada token possui um tempo par expirar

**Maneira como autenticam utilizador**

## DRF token
1. Acesso à base de dados para ter acesso ao utilizador associado ao token
2. O estado do utilizador é verificado
3. Autenticar o utilizador

## JWT token
1. Descodificar o token (obter o payload)
2. Verificar se o token já expirou
3. Acesso à base de dados para ter acesso ao utilizador associado ao id contido no payload
4. Verificar o estado do utilizador
5. Autenticar o utilizador

# Pros
## DRF token
* Permite forçar o logout substituindo o token do utilizador na base de dados (p.e. mudança de password)
## JWT token
* Token tem um tempo de vida
* Não há correspondência na base de dados se o token não for válido

# Cons
## DRF token
* Há correspondência em todos os requests 
* Um token para todas as sessões
## JWT token
* Não permite saber sobre tokens anteriores a não ser que sejam guardados numa base de dados
* Uma vez que o token seja validado, qualquer um que o tenha pode fazer requests
* Especificações são abertas a interpretação, não há consenso em como fazer refresh

Através de alguma pesquisa sobre estes dois tipos de realização da autenticação do utilizador, estarão presentes algumas conclusões sobre a diferença entre eles.

* DRF token aparenta ser mais lento que o JWT uma vez que, em todos os requests que um utilizador faça, irá sempre haver correspondência na base de dados.

* JWT não permite saber os tokens que foram utilizados anteriormente a não ser que seja registado numa base de dados. 

* (JWT) Num caso hipotético em que um utilizador 1 obtiver um token que um utilizador 2 estiver a utilizar, esse utilizador 1 pode fazer requests fazendo-se passar pelo utilizador 2. No entanto, ao contrário do DRF token, JWT é regido por sessões o que significa que a partir de um certo tempo, o token deixa de estar ativo e é necessário renovar esse mesmo token, melhorando assim a forma de autenticação. 

* O DRF token é mais fácil e mais lógico de programar e também deixa menos espaço a interpretações e a erros de programação