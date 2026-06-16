# Claude Code — Exemplos e Demonstrações

Repositório de exemplos práticos e demonstrações de uso do **Claude Code**, a CLI oficial da Anthropic para interação com o modelo Claude diretamente no terminal e em IDEs.

## O que é o Claude Code?

Claude Code é uma ferramenta de linha de comando que permite usar o Claude como um assistente de engenharia de software diretamente no seu ambiente de desenvolvimento. Ele pode ler, escrever e modificar arquivos, executar comandos, gerenciar repositórios git e muito mais.

## Funcionalidades Demonstradas

- Geração e refatoração de código
- Automação de tarefas com comandos de terminal
- Integração com repositórios git (commit, push, PR)
- Criação de arquivos e estrutura de projetos
- Uso de agentes especializados
- Integração com MCP (Model Context Protocol)

## Pré-requisitos

- [Node.js](https://nodejs.org/) 18+
- Conta na [Anthropic](https://console.anthropic.com/) com chave de API
- Claude Code instalado:

```bash
npm install -g @anthropic-ai/claude-code
```

## Como Usar

1. Clone este repositório:

```bash
git clone https://github.com/marcosbarretogit/claude_code.git
cd claude_code
```

2. Configure sua chave de API:

```bash
export ANTHROPIC_API_KEY="sua-chave-aqui"
```

3. Inicie o Claude Code:

```bash
claude
```

## Estrutura do Projeto

```
claude_code/
├── README.md          # Este arquivo
└── exemplos/          # (em breve) Exemplos organizados por categoria
```

## Recursos Úteis

- [Documentação oficial do Claude Code](https://docs.anthropic.com/claude-code)
- [Repositório oficial](https://github.com/anthropics/claude-code)
- [Anthropic Console](https://console.anthropic.com/)

## Licença

MIT
