# LojaNuvem: arquitetura de e-commerce na AWS

Projeto final da disciplina de **Computação em Nuvem** (*Arquitetura de Software e Computação em Nuvem*). Proposta de arquitetura em nuvem baseada nos serviços da Amazon Web Services (AWS) para uma loja virtual com cadastro de produtos, clientes, carrinho de compras e pedidos.

> **Nota:** Este projeto é de planejamento e modelagem. Não há implementação da aplicação nem uso da plataforma AWS.

---

## 1. Descrição do problema

Uma loja virtual precisa estar disponível 24 horas por dia e enfrenta três desafios principais:

1. **Picos de demanda:** Promoções e datas como a Black Friday multiplicam o tráfego em poucas horas. Servidores dimensionados para o pico ficam ociosos no resto do ano[cite: 1].
2. **Dados sensíveis:** Cadastros de clientes e pedidos exigem controle de acesso, criptografia e atenção à LGPD.
3. **Disponibilidade:** Cada minuto fora do ar significa vendas perdidas[cite: 1]. Uma falha de hardware não pode derrubar a loja.

---

## 2. Solução proposta

Uma arquitetura elástica, distribuída em duas zonas de disponibilidade, com segurança em camadas e monitoramento contínuo.

| Módulo da loja | Onde roda ou é guardado | Motivo |
| :--- | :--- | :--- |
| **Catálogo de produtos** | RDS (dados) e S3 (imagens) | Dados relacionais; arquivos grandes e baratos no S3 |
| **Clientes** | RDS, com acesso controlado por IAM | Integridade e proteção de dados pessoais |
| **Carrinho de compras** | DynamoDB | Acesso por chave com latência de milissegundos e carga muito variável |
| **Pedidos** | RDS | Precisa de transações consistentes |

---

## 3. Diagrama de arquitetura

![Diagrama da arquitetura AWS](diagrama-arquitetura.png)

### Fluxo de comunicação

1. O navegador resolve o domínio da loja no **Route 53**.
2. A requisição chega ao **CloudFront**, com o

## 4. Integrantes da Equipe e Matriculas

- Maria Eduarda Silva de Oliveira - 01831554
- Maria Eduarda da Conceição Souza - 01810116
- Paulo Rafael Brandão Santos - 01810185
- Hercilio de Sena Sales - 01817900
- Maria Fernanda da Silva Costa - 01744866
- Kauê Pimentel dos Santos Costa - 01775988
- Kelly Ferreira da Silva - 01832940
