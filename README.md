# Resumo-lab-azure
### Este repositório contém o resumo das lições aprendidas durante o desenvolvimento do lab na DIO

Serviços da Microsoft Azure são organizados por categorias lógicas com base na sua função principal.
Exemplos:

## Máquinas Virtuais
A criação de Máquinas Virtuais no Azure representa o modelo puro de IaaS (Infraestrutura como Serviço). Ao criar uma Máquina Virtual, é fornecido um hardware virtualizado, mas o utilizador detém o controle total sobre o sistema operativo, atualizações, segurança interna e aplicações instaladas.

## Armazenamento
O armazenamento é projetado para ser altamente seguro, escalável e disponível. O principal serviço desta categoria é a Azure Storage Account, que serve como um contentor lógico que agrupa quatro serviços de armazenamento distintos, cada um otimizado para um tipo de dado específico.

## Identidade e Segurança
Está baseado no princípio do Zero Trust: nunca confiar, verificar sempre. 
A Microsoft divide este ecossistema em ferramentas de controle de acessos (neste caso a identidade) e ferramentas de proteção de infraestrutura (a segurança).
#### Pilhas de Identidade:
Autenticação Multi-Fator - Exige duas ou mais formas de verificação
Acesso Condicional - Avalia sinais em tempo real (quem é o utilizador, onde está localizado, que dispositivo usa) para decidir: Permitir acesso, Bloquear acesso ou Exigir MFA.
#### Pilhas de Segurança:
Microsoft Defender Cloud
Azure Key Vault
Microsoft Sentinel
Azure DDoS Protection

## Migração de Dados
Um processo estruturado que envolve transferir bases de dados, ficheiros, máquinas virtuais e aplicações de um ambiente local ou de outra nuvem para a infraestrutura da Microsoft.
Possui três fases: Avaliação, Migração e Otimização.

