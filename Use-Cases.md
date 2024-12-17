# USE CASES

## UC01: CRIAR QUARTO

### Ator(es): Gestor
Descrição:
O gestor faz login no sistema, caso ainda não o tenha feito. Após o login, o gestor carrega no botão de "Quartos", onde aparece uma listagem de todos os quartos do hotel. Para criar um quarto, o gestor carrega no botão "Criar Quarto" onde vai aparecer um forms onde insere todas as características do quarto, tais como:

    - Tipo de vista;
    - Que equipamentos tem;
    - Quantos hóspedes pode alojar.

Após o gestor ter finalizado as características, aparece uma mensagem a pedir a credêncial de gestor. Após a criação do quarto aparece uma mensagem de confirmação de criação de quarto. A partir daí todos os utilizadores conseguem ver e ter acesso ao quarto no sistema.

Alternativo:
- Caso o gestor não consiga criar um quarto aparece uma mensagem de erro a indicar, o problema que fez com que a criação de quarto não pudesse ter sido concluida. Ex.: O gestor não indicou quantas camas o quarto tem.

## UC02: EDITAR QUARTO

### Ator(res): Gestor
Descrição:
Na listagem dos quartos existentes, referida no ponto anterior, o gestor clica no quarto que pretende editar e faz as edições pretendidas:
    - Tipo de vista;
    - Que equipamentos tem;
    - Quantos hóspedes pode alojar.
Após o gestor ter finalizado as edições, aparece uma mensagem a pedir a credêncial de gestor. Quando concluir a edição, aparece uma mensagem de confirmação da edição do quarto. A partir daí todos os utilizadores conseguem visualizar o quarto com as mudanças feitas.

Alternativo:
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


        
## Visualizar sugestões de quartos para reservas

ator: gestor, funcionário e utilizador
principal:
- quando um utilizador está na página de reserva de quartos este tem que submeter certos dados, como a localização do hotel, os dias de check-in e check-out, e o número de pessoas que pretendem usufruir do quarto, especificando quantos são adultos/crianças.
- depois de submeter os dados, aparece uma lista com todos os quartos disponíveis que cumprem os requisitos pedidos, podendo ser ordenados por preço e/ou proximidade da localização submetida.
- além disso, cada reserva pode ser pesquisada pela tipologia do quarto, por número total de quartos e/ou pelo número de hóspedes por quarto.
- quando um utilizador clica num desses quartos sugeridos, é reencaminhado para a página de reserva de quartos, onde pode ver com mais detalhes o quarto escolhido, e se quiser, fazer a reserva de imediato.

alternativo:
- caso nenhum quarto esteja disponível, deve informar o utilizador que de momento o hotel está indisponível, mostrando a data disponível mais próxima.
        


## Reservar quarto
### ator: gestor, funcionário e utilizador
principal:
- para uma reserva ser feita o(s) hóspede(s) deve(m) estar registado(s) no sistema
- após escolher o quarto, o utilizador pode fazer a reserva
- após fazer a reserva o utilizador deve esperar a confirmação do gestor ou funcionário

alternativo:
- caso ainda não esteja registado no sistema, o hóspede deve preencher um formulário online com os seus dados pessoais ou fazer o registo no balcão do hotel, com a ajuda de um funcionário ou gestor.
- a reserva pode ser feita diretamente pelo gestor ou funcionário, não precisando de uma segunda confirmação 


## Registar hóspede
### ator: gestor, funcionário e utilizador
principal:
- o utilizador deve preencher um formulário online com os seus dados pessoais

alternativo:
- o gestor ou o funcionário podem fazer o registo pelo utilizador


## Avaliar estadia
### ator: utilizador
principal:
- após a estadia, o utilizador pode avaliar a sua estadia, podendo escolher de 1 a 5 o quanto gostou do estabelecimento/hotel, do conforto do quarto e da limpeza, podendo ainda escrever alguma observação se quiser dar uma opinião extra.

alternativo:
- caso passem 30 dias desde o último dia da estadia, o utilizador já não consegue avaliar a sua estadia.