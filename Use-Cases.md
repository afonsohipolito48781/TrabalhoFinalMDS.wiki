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

        
        
#############################################################

## MANUTENÇÃO DOS QUARTOS

### atores: gestor e funcionário
principal:
- o gestor ou o funcionário querem ver que quartos estão em manutenção e que tipo de manutenção
######
- na aba de manutenção aparecem duas listagens, uma com a listagem de todos os quartos em manutenção no momento e outra listagem com quartos que necessitem de manutenção 
#######
- caso queiram ver a manutenção de um quarto mais detalhadamente, selecionam no quarto onde vai aparecer as informações do quarto e o tipo de manutenção que ele necessita

## REGISTAR MANUTENÇÃO

### atores: gestor e funcionário
principal:
- no inicio da listagem referida anterior, há um botao de "Registar nova manutenção" onde depois vai aparecer uma página de registo de manutenção onde o ator preenche com o nr do quarto e indica o tipo de manutenção que o quarto necessita
-após estar tudo preenchido, o ator carrega no botão de confirmar aparece uma mensagem de confirmação de registo  
- a partir daí o quarto em manutenção fica visivel para os gestores e os funcionários


## REGISTAR OCUPAÇÃO DE QUARTO