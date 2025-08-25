# dio-relatorio-caso-de-uso-aws

# Relatório de Ferramentas AWS para Otimização do Sistema da Farmácia Distribuidora

## Introdução
Este relatório apresenta três ferramentas da Amazon Web Services (AWS) que podem ser utilizadas para aprimorar o sistema da Abstergo Industries (empresa fictícia), farmácia distribuidora, que atua como hub logístico para outras farmácias. O objetivo é aumentar a eficiência, a escalabilidade e a segurança dos processos, garantindo que a distribuição de medicamentos ocorra de forma confiável e ágil.

## Descrição do Projeto
A farmácia distribuidora desempenha um papel estratégico na cadeia de suprimentos, concentrando a estocagem de medicamentos e fornecendo-os para farmácias menores. Para sustentar esse modelo, é necessário adotar soluções tecnológicas que permitam:  
- Gerenciar estoques em tempo real;
- Automatizar processos operacionais;
- Garantir a integridade e rastreabilidade dos dados;
- Facilitar a comunicação com farmácias parceiras.

## Etapa 1:
- **Nome da ferramenta:** Amazon RDS  
- **Foco da ferramenta:** Banco de dados relacional gerenciado  
- **Descrição de caso de uso:** Utilizar o Amazon RDS para centralizar e gerenciar os dados de estoque e pedidos de medicamentos de forma segura e escalável. Isso garante que as informações sobre disponibilidade e movimentação de medicamentos estejam sempre atualizadas e acessíveis para diferentes farmácias conectadas ao hub.

## Etapa 2:
- **Nome da ferramenta:** Amazon S3  
- **Foco da ferramenta:** Armazenamento de objetos  
- **Descrição de caso de uso:** Usar o Amazon S3 para armazenar documentos importantes, como notas fiscais eletrônicas, comprovantes de entrega e relatórios regulatórios. Além disso, pode servir como repositório para backups do sistema de gestão da farmácia, garantindo alta durabilidade e segurança.

## Etapa 3:
- **Nome da ferramenta:** AWS Lambda  
- **Foco da ferramenta:** Computação serverless  
- **Descrição de caso de uso:** Implementar funções Lambda para automatizar processos de notificação, como alertar farmácias parceiras quando um pedido for enviado ou quando houver baixa no estoque de medicamentos críticos. Isso reduz a necessidade de servidores dedicados e aumenta a eficiência operacional.

## Conclusão
A adoção de serviços da AWS proporciona à farmácia distribuidora maior confiabilidade, escalabilidade e automação em seus processos. O uso do Amazon RDS, Amazon S3 e AWS Lambda atende às principais necessidades do negócio, desde a gestão de dados críticos até a automação de tarefas operacionais. Dessa forma, a farmácia estará melhor preparada para lidar com o crescimento da demanda, oferecer mais agilidade às farmácias parceiras e garantir a segurança e integridade de suas operações.