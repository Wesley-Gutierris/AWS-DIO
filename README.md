# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 22/01/2026
Empresa: BlogFarmaceutica
Responsável: Wesley Gutierris

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa BlogFarmaceutica, realizado por Wesley Gutierris. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- Amazon S3 (Simple Storage Service)
- Foco da ferramenta: Armazenamento de dados e backups em nuvem.
- Descrição de caso de uso: A farmácia deixará de usar HDs externos ou servidores locais caros para guardar cópias de notas fiscais e receitas digitalizadas. O S3 permite pagar apenas pelo que for armazenado, reduzindo custos com manutenção de hardware físico.

Etapa 2: 
- Amazon EC2 (Elastic Compute Cloud)
- Foco da ferramenta: Servidores virtuais para processamento.
- Descrição de caso de uso: Migrar o sistema de vendas (ERP) da farmácia para a nuvem. Com o EC2, podemos escolher instâncias menores e utilizar o "Auto Scaling" para aumentar a capacidade apenas em dias de grande movimento (como promoções), evitando pagar por um servidor potente que fica ocioso na maior parte do tempo.

Etapa 3: 
- AWS Lambda
- Foco da ferramenta: Execução de código sem a necessidade de gerenciar servidores (Serverless).
- Descrição de caso de uso: Utilizar o Lambda para processar os relatórios de fechamento de caixa todas as noites. Como o serviço só cobra pelos segundos em que o código está rodando, a empresa economiza ao não precisar manter um servidor ligado 24 horas apenas para essa tarefa específica.



## Conclusão
A implementação de ferramentas na empresa BlogFarmaceutica tem como esperado a redução de gastos com infraestrutura física, maior segurança dos dados e o pagamento baseado apenas no consumo real, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

Assinatura do ResponsÃ¡vel pelo Projeto:

Wesley Gutierris
