# AWS-CODEGIRLS-2025

## Gerenciamento Instâncias EC2 na AWS

### Introdução

Como parte do bootcamp, realizei nessa etapa a criação de uma arquitetura simples simulando um sistema de upload e processamento de imagens baseada em **Amazon EC2**, **Amazon S3** e **AWS Lambda**.
Este projeto prático contribuiu para consolidar o aprendizado em armazenamento na nuvem, instancias EC2 e funções Serveless.

---
### Descrição

Este diagrama usa a EC2 para simular o upload da imagem original para o S3.
O S3 atua como um gatilho, que instataneamente dispara a função Lambda.
A Lambda faz o processamento da imagem e salva o resultado final no segundo bucked S3, completando o processo de forma eficiente.

---

### Arquitetura Criada

![Diagrama Upload imagem](https://github.com/user-attachments/assets/15105046-0eb9-43d6-93ba-50ceaf9fed0a)


- **Usuário** faz upload da imagem;
- **EC2** envia a imagem par o S3;
- **S3** é como uma "caixa de etrada", local onde a imagem é armazenada primeiro e emite um evento trigger;
- **AWS Lambda** é a peça de automação, sendo ele uma função serveless que recebe o alerta do S3, utiliza o codigo (python) para redmensionar a imagem, criar uma miniatura e salvar no **Bucked S3**;
- **Bucked  S3** é a "caixa de saída", onde a imagem ja foi porcessada, armazenada e esta pronta para uso;

---

## Conceitos Importantes na Arquitetura


- **Serveless Computing**
É um modelo de execução em nuvem onde a AWS gerencia a infraestrutura do servidor.
Um exemplo é o Lambda que é executado quando o S3 a chama, e a AWS gerencia automaticamente a escalabilidade para lidar com qualquer volume de uploads.


- **Amazon S3 Bucked e Trigger**
O Bucked é o serviço de armazenamento de objetos da AWS, sendo ele conhecido pela durabilidade e escabilidade ilimitada.
O Trigger é uma configuração dentro do Bucked S3 que dispara uma ação especifica (neste caso chamar a Lambda).




  
