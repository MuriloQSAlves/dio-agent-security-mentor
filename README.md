# dio-agent-security-mentor
dio-agent-security-mentor

DIO Agent — Mentor de Cibersegurança

Extensão do repositório base digitalinnovationone/dio-agent que transforma o agente em um mentor de cibersegurança focado em AppSec, infraestrutura e análise defensiva de vulnerabilidades.

📌 Sobre o Projeto

Este projeto foi desenvolvido como desafio prático com o objetivo de especializar o DIO Agent (executado via Hermes no terminal do VS Code) sem treinar novos modelos: todo o comportamento é guiado por arquivos Markdown de skill, base de conhecimento e persona.

Em vez de entregar respostas diretas ou comandos sem contexto, o agente passa a:

Coletar contexto mínimo do ambiente (exposição à rede, autenticação, privilégios e criticidade dos dados);

Avaliar riscos de forma estruturada (Impacto, Probabilidade e Severidade);

Mapear referências defensivas (como OWASP Top 10 e MITRE ATT&CK);

Orientar correções seguras e critérios de validação.

📂 O que foi adicionado

.
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md       # Roteiro defensivo seguido pelo agente
│       └── README.md      # Explicação da skill para leitura humana
├── agent/
│   ├── knowledge/
│   │   └── security-basics.md  # Conceitos base (CID, risco, ameaça, vulnerabilidade)
│   └── persona.md         # Trecho de postura de mentor em cibersegurança
└── AGENTS.md              # Linha de roteamento na tabela de skills


🚀 Como Usar

Clone o repositório base ou este repositório no seu computador:

git clone https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
cd SEU_REPOSITORIO


Certifique-se de que os arquivos de extensão estejam nas pastas skills/vulnerability-analysis/ e agent/knowledge/, e que agent/persona.md e AGENTS.md contenham os trechos da extensão.

Abra o terminal do VS Code na raiz da pasta do projeto.

Execute o Hermes conforme a documentação do repositório base.

🧪 Exemplos de Testes Realizados

Código vulnerável (app.py com SQL Injection): análise de concatenação direta de SQL, identificação do risco, referência MITRE ATT&CK e validação após correção com consulta parametrizada.

Cenário de infraestrutura: descrição de um servidor Ubuntu de laboratório exposto na internet, verificando se o agente solicita contexto (portas, serviços, autenticação e firewall) antes de sugerir comandos.

📚 Conceitos Abordados

Vulnerabilidade, Ameaça e Risco

Tríade CID (Confidencialidade, Integridade e Disponibilidade)

Boas práticas de segurança (menor privilégio, validação de entradas, consultas parametrizadas, logs e DevSecOps)

Triagem e comunicação consistente de severidade

⚖️ Aviso Ético

Todo o conteúdo deste repositório tem finalidade estritamente educacional e defensiva, devendo ser utilizado apenas em ambientes autorizados e de laboratório.
