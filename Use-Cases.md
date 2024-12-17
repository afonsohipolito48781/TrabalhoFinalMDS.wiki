# DIAGRAMA USE CASES

![usecases](https://github.com/user-attachments/assets/f9e28561-294b-4747-adc9-3af26004a49a)

# DESCRIÇÃO TEXTUAL
## UC 01: CRIAR QUARTO

Ator(es): Gestor

Descrição:
O gestor faz login no sistema, caso ainda não o tenha feito. Após o login, o gestor carrega na aba dos "Quartos", onde aparece uma listagem de todos os quartos do hotel. Para criar um quarto, o gestor carrega no botão "Criar Quarto" onde vai aparecer um forms onde insere todas as características do quarto, tais como:
- Tipo de vista;
- Os equipamentos que possuí;
- Quantos hóspedes pode alojar;
- etc.

Após o gestor ter finalizado as características, aparece uma mensagem a pedir a credêncial de gestor. Após a criação do quarto aparece uma mensagem de confirmação de criação de quarto. A partir daí todos os utilizadores conseguem ver e ter acesso ao quarto no sistema.

Alternativo:
- Caso o gestor não consiga criar um quarto aparece uma mensagem de erro a indicar, o problema que fez com que a criação de quarto não pudesse ter sido concluida. Ex.: O gestor não indicou quantas camas o quarto tem.

<br>

## UC 02: EDITAR QUARTO

Ator(es): Gestor

Descrição:
Na listagem dos quartos existentes, referida no ponto anterior, o gestor clica no quarto que pretende editar e faz as edições pretendidas:
- Tipo de vista;
- Que equipamentos tem;
- Quantos hóspedes pode alojar.

Após o gestor ter finalizado as edições, aparece uma mensagem a pedir a credêncial de gestor. Quando concluir a edição, aparece uma mensagem de confirmação da edição do quarto. A partir daí todos os utilizadores conseguem visualizar o quarto com as mudanças feitas.

Alternativo:
- Caso a confirmação por parte do gestor não seja feita, nenhuma alteração será executada.
- Enquanto o gestor não preencher todos os campos pedidos, não será possível confirmar a edição do quarto.

<br>

## UC 03: REMOVER QUARTO

Ator(es): Gestor

Descrição:
Na listagem dos quartos existentes o gestor seleciona o quarto que pretende remover, o gestor carrega no botão de remover e aparece uma mensagem a pedir a credêncial de gestor. Após a remoção do quarto aparece uma mensagem de confirmação que o quarto selecionado foi removido com sucesso. A partir daí, esse quarto deixa de estar disponível para todos os utilizadores.

Alternativo:
- O gestor tenta remover um quarto que está reservado.
- Aparece uma mensagem de erro a dizer que o quarto não pode ser apagado por ter uma reserva ativa.

<br>

## UC 04: MANUTENÇÃO DOS QUARTOS
    
Ator(es): Gestor e Funcionário

Descrição:
O gestor ou o funcionário querem ver que quartos estão em manutenção e que tipo de manutenção têm.
Na página inicial do sistema, na aba de "Manutenção", aparece a listagem de quartos que estão em manutenção no momento. Existe um botão nesta página que faz aparecer um forms onde é possível registar um novo quarto para manutenção. O ator insere o nº do quarto e o tipo de manutenção que este necessita. Após confirmar o registo do quarto, aparece uma mensagem de confirmação e esse quarto fica disponível na listagem dos quartos que necessitam manutenção. Caso o ator queria ver a manutenção de um quarto mais detalhadamente, seleciona o quarto e aparece as informações do quarto e o tipo de manutenção que ele necessita. Além disso, é mantido um histórico com o registo de todas as manutenções de cada quarto.

Alternativo:
- O ator tenta pôr um quarto na manutenção quando este tem reservas ativas. Aparece uma mensagem de erro a indicar que a ação não pode ser realizada pois o quarto está a ser utilizado.

<br>  
   
## UC 05: REGISTAR MANUTENÇÃO
    
Ator(es): gestor e funcionário

Descrição:
Quando se seleciona um quarto para ver a manutenção mais detalhadamente, existe um botao de "Registar Nova Manutenção" onde vai aparecer o nº do quarto selecionado e todas as manutenções que ele necessita com check boxes. O ator seleciona então quais as manutenções que já foram realizadas e carrega no botão de confirmar. Ao confirmar aparece uma mensagem a pedir a credencial de gestor ou funcionário, e o sistema guarda a data, a hora e quem confirmou a manutenção do quarto. Caso o quarto tenha tido todas as manutenções em falta feitas, o quarto deixa de estar visível na listagem dos quartos que necessitam de manutenção, no entanto, se ainda tiver manutenções pendentes então continua visível na listagem.

Alternativo:
- Quando não há manutenções a fazer, a listagem de quartos que requerem manutenção está vazia e como tal a página informa que está tudo em ordem.

<br>

## UC 06: REGISTAR OCUPAÇÃO DOS QUARTOS
Ator(es): Gestor e Funcionário

Descrição:
Na página inicial do sistema, na aba das reservas, aparece uma listagem de todas as reservas ativas. O ator pode criar novas reservas, editar ou eliminar reservas. Também podem ver quantos quartos estão vagos e ocupados. Sempre que uma reserva é criada, editada ou eliminada o sistema guarda a data, a hora e quem fez. Para criar uma reserva, o ator carrega no botão de "Nova Reserva" e preenche com os dados do Hóspede:
- Nome;
- Email;
- Telemóvel;
- Cartão de Cidadão e outros dados pessoais necessários;
- Método de pagamento e os seus dados;
- Informações sobre o quarto que o hóspede pretende;

Após ter preenchido tudo, o ator liga o hóspede ao quarto pretendido desde que este esteja livre na data pretendida do hóspede. O hóspede fica assim ligado a um nº de reserva, que contem o nº do quarto.
Após estar tudo confirmado aparece uma mensagem a confirmar a criação da reserva.
Também é possível validar reservas feitas pelos hóspedes.

<br>

## UC 07: RESERVAR UM QUARTO 
Ator(es): Hóspede

Descrição:
No lado do hóspede do sistema, é possivel criar reservas de quartos. Para isto o hóspede deve preencher os dados necessários para criar uma reserva, desde dados pessoais a características do quarto e métodos de pagamento. O hóspede só poderá criar reservas em quartos que estão vagos nas datas que o hóspede preencheu. Após a criação da reserva esta ainda terá de ser validada por um funcionário ou gestor.

Alternativo:
- O utilizador não indicou os seus dados corretamente, aparece uma mensagem de erro com o motivo do erro.
- Se o utilizador tentar reservar quartos para uma data inválida, como por exemplo para o passado, o pedido é recusado.

<br>  
   
## UC 08: VISUALIZAR SUGESTÕES DE QUARTOS PARA RESERVAS

Ator(es): Hóspede

Descrição:
Quando um utilizador está na página de reserva de quartos este tem que submeter certos dados como os dias de check-in e check-out e o número de pessoas que pretendem usufruir do quarto, especificando quantos são adultos/crianças. Após submeter os dados, aparece uma lista com todos os quartos disponíveis que cumprem os requisitos pedidos, podendo ser ordenados por preço. Além disso, cada reserva pode ser pesquisada pela tipologia do quarto e/ou pelo número de hóspedes por quarto. Quando um utilizador clica num desses quartos sugeridos, é reencaminhado para a página de reserva de quartos, onde pode ver com mais detalhes o quarto escolhido, e se quiser, fazer a reserva de imediato.

Alternativo:
- Caso nenhum quarto esteja disponível, deve informar o utilizador que de momento o hotel está indisponível, mostrando a data disponível mais próxima.

<br>

## UC 09: REGISTAR OCORRÊNCIA
Ator(es): Todos os Utilizadores

Descrição:
Durante a estadia de um hóspede, o gestor ou funcionário podem registar uma ocorrência como por exemplo comportamentos menos apropriados por parte dos hóspedes. Já os hóspedes podem fazer queixas, por inúmeras razões, registando também uma nova ocorrência. Ambas estas ocorrências ficam registadas no histórico da estadia.

Alternativo:
- Não há alternativa, ou é escrita uma ocorrência, que será guardada no histórico de cada estadia, ou não é escrita nenhuma ocorrência.

<br>

## UC 10: AVALIAR A ESTADIA
Ator(es): Hóspede

Descrição:
Após a estadia, o utilizador pode avaliar a sua estadia, podendo escolher de 1 a 5 o quanto gostou do estabelecimento/hotel, do conforto do quarto e da limpeza, podendo ainda escrever alguma observação se quiser dar uma opinião extra.

Alternativo:
- Caso passem 30 dias desde o último dia da estadia, o utilizador já não consegue avaliar a sua estadia.