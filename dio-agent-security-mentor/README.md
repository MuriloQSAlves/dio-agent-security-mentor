# DIO Agent — Extensão Mentor de Cibersegurança

Este pacote contém os arquivos necessários para estender o repositório base [`digitalinnovationone/dio-agent`](https://github.com/digitalinnovationone/dio-agent) com uma **skill de análise de vulnerabilidades**, conhecimento base de segurança e trechos de configuração.

## Estrutura incluída

```text
dio-agent-security-mentor/
├── README.md
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
├── agent/
│   ├── knowledge/
│   │   └── security-basics.md
│   └── persona-trecho.md
└── AGENTS-linha-tabela.md
```

## Como integrar ao `dio-agent`

1. Copie a pasta `skills/vulnerability-analysis/` para dentro de `skills/` no seu clone do `dio-agent`.
2. Copie `agent/knowledge/security-basics.md` para dentro de `agent/knowledge/`.
3. Adicione o conteúdo de `agent/persona-trecho.md` ao seu arquivo `agent/persona.md`.
4. Adicione a linha de `AGENTS-linha-tabela.md` na tabela de skills do seu `AGENTS.md`.
5. Abra o terminal do VS Code **na raiz da pasta do projeto** e execute o `hermes`.
