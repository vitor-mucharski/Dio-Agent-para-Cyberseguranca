# DIO Agent — Edição Cibersegurança

> **Créditos e Projeto Original:** Este diretório contém uma **adaptação focada em Cibersegurança** construída sobre o projeto oficial da **DIO**: [https://github.com/digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent).

Manual operacional do agente customizado para **Análise de Vulnerabilidades**, **Engenharia de Software Defensiva** e **Estudos em Ambiente de Laboratório**.

## Como Abrir no Harness

1. Abra esta pasta (onde está localizado o arquivo `AGENTS.md`) no seu *harness* de preferência:
   - **Google Antigravity**
   - **Claude Code** (lê automaticamente via `CLAUDE.md` -> `AGENTS.md`)
   - **Codex** ou **OpenCode**
2. Inicie uma conversa descrevendo um protocolo, trecho de código ou serviço encontrado no seu laboratório.

---

## Fluxo de Execução do Agente

Sempre que uma dúvida de segurança ou código é enviada, o agente segue cinco etapas:

1. **Transparência (`Passo 0`):** Exibe o aviso obrigatório no topo da primeira mensagem informando que a sessão será analisada para calibrar o aprendizado.
2. **Leitura de Contexto (`sabedoria/`):** Consulta `sabedoria/mapa-conhecimento.md` para verificar o nível técnico já observado e as lacunas em aberto.
3. **Investigação antes da Conclusão (`Modo A` vs. `Modo B`):**
   - **Pergunta direta sobre protocolo/serviço (`Modo A`):** lista as falhas principais pela causa raiz, Tríade CID, severidade típica e mitigação real.
   - **Cenário ou código de laboratório (`Modo B`):** aplica a **regra de parada** e faz de 2 a 3 perguntas curtas (permissões, privilégio de usuário ou exposição de rede) antes de fechar o diagnóstico.
4. **Avaliação de Risco e Termos sob Demanda:** Classifica a falha com base em `agent/knowledge/security-basics.md` (**Impacto × Probabilidade = Severidade**) e lista apenas termos técnicos inéditos no rodapé para explicar se forem solicitados.
5. **Atualização Evolutiva (`Passo 2`):** Registra novos conceitos observados e próximos pontos de validação em `sabedoria/mapa-conhecimento.md`.

---

## Prompts Prontos para Operação

### 1. Mapeamento Técnico de Protocolo (`Modo A`)
```text
Quais falhas podem ser encontradas no FTP e quais diretivas corrigem cada uma?
```

### 2. Análise Contextual de Laboratório (`Modo B`)
```text
No meu laboratório (192.168.56.102), identifiquei a porta 445/TCP aberta com compartilhamento SMB permitindo acesso convidado (guest/null session) e uma API em Python/Flask na porta 5000 com uma rota /baixar?arquivo=manual.pdf concatenando o parâmetro direto no open("docs/" + arquivo). Qual o risco disso e como eu corrijo?
```

### 3. Explicação de Termos sob Demanda
```text
Explica os termos Path Traversal e Null Session citados no rodapé.
```

---

## Skills Configuradas

| Skill | Quando o agente ativa | Arquivo |
| :--- | :--- | :--- |
| **Análise de vulnerabilidades** | Avaliar falhas em protocolos, códigos ou serviços de lab, medir risco (CID + Severidade) e atualizar `sabedoria/` | `skills/vulnerability-analysis/SKILL.md` |
| Plano de estudos | Organizar o que estudar, em que ordem e em quanto tempo | `skills/study-plan/SKILL.md` |
| Destravar desafio | Conduzir até a solução de um desafio sem entregar a resposta pronta | `skills/unblock-challenge/SKILL.md` |
| Explicar conceito | Explicar conceitos ou tecnologias com exemplos práticos | `skills/explain-concept/SKILL.md` |
| Pesquisa na web | Consultar versões, CVEs recentes ou informações verificáveis | `skills/web-search/SKILL.md` |
| Revisão de portfólio | Avaliar portfólio e GitHub antes de processos seletivos | `skills/portfolio-review/SKILL.md` |
| Caminho AI Builder | Escolher próximos passos na Carreira AI Builder | `skills/ai-builder-path/SKILL.md` |

---

## Estrutura Interna

```text
.
├── README.md                              # Este manual operacional
├── AGENTS.md                              # Fonte única de verdade, roteamento de skills e diretriz sabedoria/
├── CLAUDE.md                              # Atalho de leitura para Claude Code
├── agent/
│   ├── persona.md                         # Mentalidade de programação, premissa de lab e concisão
│   └── knowledge/
│       ├── security-basics.md             # Tríade CID, matriz Impacto × Probabilidade e hardening
│       ├── dio-platform.md                # Base de conhecimento da plataforma DIO
│       └── learning-experiences.md        # Base de experiências educacionais da DIO
├── skills/
│   ├── vulnerability-analysis/
│   │   ├── SKILL.md                       # Regras soberanas, Modo A, Modo B e atualização de memória
│   │   └── README.md                      # Documentação da skill de cibersegurança
│   └── ...                                # Demais skills nativas do DIO Agent
└── sabedoria/
    ├── README.md                          # Funcionamento da memória persistente
    └── mapa-conhecimento.md               # Tabela de nível observado e lacunas a validar
```
