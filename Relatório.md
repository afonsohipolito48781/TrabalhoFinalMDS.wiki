# Relatório - The Hotel
### Trabalho realizado por Afonso Hipólito (48781) e Rafaela Abade (52246)

## Introdução

Neste trabalho foi-nos pedido para desenvolver um sistema de backend para gestão de hoteis, nomeadamente no que diz respeito à gestão dos quartos, da manutenção dos quartos e das estadias e reservas dos hóspedes. Para tal foram usados tópicos como Requisitos, Diagramas de Use Cases, Classes, etc.

## Desenvolvimento

Este sistema foi desenvolvido para poder gerir um hotel. Para isso o sistema permite:
- Criar, editar e eliminar quartos, especificando as suas características;
- Gerir as manutenções dos quartos;
- Gerir e efetuar reservas;
- Registar as ocorrências durante as estadias, caso seja necessário;
- Recolher avaliações dos hópedes após o fim das suas estadias;


## Requisitos de Utilizador

[Requisitos de Utilizador](Requisitos-de-Utilizador)

## Requisitos de Sistema

[Requisitos de Sistema](Requisitos-de-Sistema)

## Diagrama de Use Cases

Neste diagrama identificamos os atores principais (Gestor, Funcionário e Hóspede) juntamente com as suas interações com o sistema descritas nos pontos anteriores. Temos também a descrição textual destes Use Cases.

[Use Cases](Use-Cases)


## Diagrama de Classes
Classes Principais:
- Utilizador: Superclasse para os tipos de utilizador (gestor, funcionário e hóspede);
- Quarto: Define os quartos com todas as suas características, se está ocupado ou não e se guarda o ID de utilizador. Além disso, guarda também o ID de manutenção;
- Manutenção: Define o tipo de manutenção e mantém um histórico das manutenções;
- Reserva: Guarda o ID da estadia, do quarto e do utilizador, bem como a data da reserva;
- Estadia: Define a reserva de um hóspede, guardando todos os dados necessários da reserva;



## Diagrama de Sequências

O diagrama de sequências que nós escolhemos serve para descrever o fluxo da operação de eliminar um quarto.

![sequencia](https://github.com/user-attachments/assets/acb5cfcf-ec6f-42ec-bebc-978458654b2b)


## Diagrama de Atividades

A atividade escolhida para o Diagrama de Atividade foi novamente a operação de eliminação de quartos.

![atividade](https://github.com/user-attachments/assets/24cd16d0-cd39-4444-a8c8-ceba6f3e2dd8)

## Conclusão

Em suma, após a realização deste trabalho conseguimos perceber a importância da UC Metodologias e Desenvolvimento de Software, tanto para conseguirmos organizar os pontos necessários que o nosso programa tem que implementar, bem como para tornar um programa bem documentado e mais fácil de perceber, tanto para pessoas de fora, como para desenvolvedores que fariam o debug do programa.

