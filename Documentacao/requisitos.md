## Requisitos Funcionais (RF)

| ID | Tipo | Descrição do Requisito |
| :--- | :--- | :--- |
| **RF-01** | Cliente | O sistema deve permitir que o cliente realize o autocadastro informando e-mail, nome, telefone e uma senha. |
| **RF-02** | Autenticação | O sistema deve permitir o login e o logout seguro de usuários (Clientes e Administradores). |
| **RF-03** | Autenticação | O sistema deve oferecer um fluxo de redefinição de senha através do envio de um link por e-mail ou código via SMS. |
| **RF-04** | Cliente | O sistema deve exibir a listagem completa de serviços ativos, contendo nome, descrição, duração e preço. |
| **RF-05** | Cliente | O sistema deve exibir os dias e horários disponíveis na agenda de forma dinâmica e atualizada em tempo real. |
| **RF-06** | Cliente | O sistema deve permitir que o cliente visualize e edite suas informações de cadastro (como o número de telefone). |
| **RF-07** | Cliente | O sistema deve exibir os dados de contato do prestador de serviço na tela de detalhes do agendamento do cliente. |
| **RF-08** | Cliente | O sistema deve permitir que o cliente cancele um agendamento futuro respeitando as regras de antecedência. |
| **RF-09** | Administradora | O sistema deve apresentar painéis com métricas de agendamentos realizados, cancelados, faturamento e novos clientes. |
| **RF-10** | Administradora | O sistema deve armazenar e listar todos os agendamentos passados para consulta e auditoria da administradora. |
| **RF-11** | Administradora | O sistema deve permitir à administradora visualizar a lista de clientes cadastrados e acessar suas fichas individuais. |
| **RF-12** | Administradora | O sistema deve permitir que a administradora bloqueie horários específicos ou libere novas datas na grade de atendimento. |
| **RF-13** | Administradora | O sistema deve fornecer uma funcionalidade para marcar um agendamento como "Concluído", registrando a entrada financeira. |
| **RF-14** | Administradora | O sistema deve disponibilizar um botão que redirecione a administradora diretamente para o chat do WhatsApp com o cliente. |
| **RF-15** | Administradora | O sistema deve permitir que a administradora crie, leia, atualize e desative (exclua logicamente) os tipos de serviços e preços. |
| **RF-16** | Administradora | O sistema deve disparar um aviso ou notificação (Push/WhatsApp) para a administradora assim que um cliente agendar. |

## 🛡️ Requisitos Não-Funcionais (RNF)

| ID | Categoria | Descrição do Requisito Técnico / Qualidade |
| :--- | :--- | :--- |
| **RNF-01** | Segurança | Todas as senhas dos usuários devem ser criptografadas no banco de dados utilizando algoritmos seguros (como bcrypt). |
| **RNF-02** | Segurança | Todo o tráfego de dados entre o aplicativo e o servidor deve utilizar criptografia de transporte via protocolo HTTPS. |
| **RNF-03** | Desempenho | As consultas de horários disponíveis e catálogo de serviços devem responder em menos de 2 segundos. |
| **RNF-04** | Compatibilidade | O sistema deve ser responsivo ou possuir versões nativas estáveis para os sistemas operacionais Android e iOS. |
| **RNF-05** | Disponibilidade | O sistema deve estar disponível e operacional (uptime) durante pelo menos 99,5% do tempo. |
| **RNF-06** | Privacidade | O sistema deve estar em conformidade com as leis de proteção de dados (LGPD), permitindo a exclusão de conta pelo usuário. |
| **RNF-07** | Usabilidade | A interface deve ser simples e intuitiva, permitindo que um cliente realize um agendamento completo em no máximo 4 cliques. |
