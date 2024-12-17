# USE CASES

## CRIAR QUARTO

### ator: gestor
principal:
- O gestor faz login utilizando a sua credencial de gestor, caso ainda não o tenha feito
- Após o login o gestor deve poder criar um quarto onde insere todas as características do quarto, tais como:
    - tipo de vista 
    - que equipamentos tem
    - quantos hóspedes pode alojar
- apos o gestor ter finalizado as características, aparece uma mensagem a pedir a credêncial de gestor
- após a criação do quarto aparece uma mensagem de confirmação de criação de quarto
- a partir daí todos os utilizadores conseguem ver o quarto 

alternativo:
- caso o gestor não consiga criar um quarto aparece uma mensagem de erro a indicar, ou não, o problema que fez com que a criação de quarto não pudesse ter sido concluida

## EDITAR QUARTO

### ator: gestor
principal:
- O gestor faz login utilizando a sua credencial de gestor, caso ainda não o tenha feito
- na listagem dos quartos existentes o gestor clica no quarto que pretende editar e faz as edições pretendidas
    - tipo de vista 
    - que equipamentos tem
    - quantos hóspedes pode alojar
- apos o gestor ter finalizado as edições, aparece uma mensagem a pedir a credêncial de gestor
- quando concluir a edição, aparece uma mensagem de confirmação da edição do quarto
- a partir daí todos os utilizadores conseguem visualizar o quarto com as mudanças feitas

alternativo:
- 

## REMOVER QUARTO

### ator: gestor
principal:
- O gestor faz login utilizando a sua credencial de gestor caso ainda não o tenha feito
- na listagem dos quartos existentes o gestor clica no quarto que pretende remover
- apos o gestor ter carregado no botão de remover, aparece uma mensagem a pedir a credêncial de gestor
- após a remoção do quarto aparece uma mensagem de confirmação que o quarto x foi removido com sucesso
- a partir daí esse quarto deixa de estar disponível para todos os utilizadores

alternativo:
- o gestor tenta remover um quarto que está reservado
- aparece uma mensagem de erro a dizer que o quarto não pode ser apagado por ter uma reserva ativa

//////////
        
# Visualizar sugestões de quartos para reservas

ator: gestor, funcionário e utilizador
principal:
- quando um utilizador está na página de reserva de quartos este tem que submeter certos dados, como a localização do hotel, os dias de check-in e check-out, e o número de pessoas que pretendem usufruir do quarto, especificando quantos são adultos/crianças.
- depois de submeter os dados, aparece uma lista com todos os quartos disponíveis que cumprem os requisitos pedidos, podendo ser ordenados por preço e/ou proximidade da localização submetida.
- quando um utilizador clica num desses quartos sugeridos, é reencaminhado para a página de reserva de quartos, onde pode ver com mais detalhes o quarto escolhido, e se quiser, fazer a reserva.
-

alternativo:
- caso nenhum quarto esteja disponível, deve informar o utilizador que de momento o hotel está indisponível, mostrando a data disponível mais próxima.
        


# 