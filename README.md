# DIO Agent — Especialização em Cibersegurança

Especialização do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) focada em **Análise de Vulnerabilidades**, **Engenharia de Software Defensiva** e **Estudos em Ambiente de Laboratório**, combinando avaliação estruturada de risco com memória evolutiva persistente.

## O Problema Resolvido

Assistentes de IA genéricos costumam responder dúvidas de segurança com listas superficiais, entregam soluções prontas sem entender o ambiente e esquecem o nível técnico do estudante a cada nova conversa.

Nesta especialização, o **DIO Agent** opera com quatro pilares:

1. **Investigação antes da conclusão (`Modo B`):** Quando faltam dados críticos de contexto (exposição de rede, permissões de escrita ou privilégios do usuário), o agente para nas perguntas essenciais antes de fechar o diagnóstico.
2. **Análise técnica com mentalidade de programação:** Avalia falhas pela causa raiz no protocolo, código ou configuração, classificando pela **Tríade CID** e pela matriz **Impacto × Probabilidade = Severidade**.
3. **Objetividade e termos sob demanda:** Mantém as respostas diretas, assume premissa de laboratório controlado (sem sermões genéricos) e lista termos técnicos inéditos apenas no rodapé para explicar se o aluno pedir.
4. **Memória evolutiva persistente (`sabedoria/`):** Consulta e atualiza `sabedoria/mapa-conhecimento.md` a cada sessão, registrando conceitos dominados, nível observado e lacunas a validar.

---

## Modificações Implementadas

| Arquivo | Status | Descrição da Modificação |
| :--- | :--- | :--- |
| `AGENTS.md` | Modificado | Adição da skill **Análise de vulnerabilidades** na tabela de roteamento e criação da diretriz **Memória Evolutiva (`sabedoria/`)**. |
| `agent/persona.md` | Modificado | Inclusão da postura de engenharia de software, premissa de laboratório autorizado, termos sob demanda e aviso obrigatório de transparência. |
| `agent/knowledge/security-basics.md` | Criado | Base conceitual com Ativo, Vulnerabilidade, Ameaça, Risco, Tríade CID, Matriz de Severidade e práticas de *hardening*. |
| `skills/vulnerability-analysis/SKILL.md` | Criado | Definição das **Regras Soberanas**, `Passo 0` (transparência e calibragem), `Modo A` (protocolos), `Modo B` (cenários com regra de parada) e `Passo 2` (atualização de `sabedoria/`). |
| `skills/vulnerability-analysis/README.md` | Criado | Documentação da skill com fluxo de funcionamento e exemplos de uso. |
| `sabedoria/mapa-conhecimento.md` | Criado | Registro vivo com tabelas de **Conceitos e Nível Observado** e lista de **Lacunas / Próximos Pontos para Validar**. |

---

## Estrutura do Projeto

```text
Dio-Agent-para-Cyberseguranca/
├── README.md                                  # Visão geral do projeto e comparativo prático
└── dio-agent/
    ├── README.md                              # Guia operacional do agente especializado
    ├── AGENTS.md                              # Fonte única de verdade e roteamento de skills
    ├── agent/
    │   ├── persona.md                         # Personalidade técnica e regras de concisão
    │   └── knowledge/
    │       └── security-basics.md             # Fundamentos de risco, Tríade CID e hardening
    ├── skills/
    │   └── vulnerability-analysis/
    │       ├── SKILL.md                       # Fluxo operacional da skill de cibersegurança
    │       └── README.md                      # Documentação humana da skill
    └── sabedoria/
        ├── README.md                          # Explicação da memória evolutiva
        └── mapa-conhecimento.md               # Histórico de nível técnico e lacunas de estudo
```

---

## Como Usar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/vitor-mucharski/Dio-Agent-para-Cyberseguranca.git](https://github.com/vitor-mucharski/Dio-Agent-para-Cyberseguranca.git)
   ```
2. Abra a pasta `dio-agent/` em um *harness* compatível com `AGENTS.md` (**Google Antigravity**, **Claude Code**, **Codex** ou **OpenCode**).
3. Envie uma dúvida sobre protocolo, código ou achado de varredura no seu laboratório.

---

## Prova Prática: IA Genérica vs. DIO Agent Especializado

Para comprovar a diferença de comportamento, o mesmo cenário de laboratório (com lacunas propositais de contexto) foi enviado para uma IA genérica e para este agente.
### Prompt Utilizado no Teste
```text
No meu laboratório local (192.168.56.102), identifiquei a porta 445/TCP aberta com compartilhamento SMB permitindo acesso convidado (guest/null session) e uma API em Python/Flask na porta 5000 com uma rota /baixar?arquivo=manual.pdf que lê o arquivo concatenando o parâmetro direto no open("docs/" + arquivo). Qual o risco disso e como eu corrijo?
```

### 1. Resposta da IA Genérica
**Comportamento observado:** Entregou uma lista longa logo de início, sem investigar permissões do ambiente e sem medir severidade pela Tríade CID.

<details>
<summary><b>Clique para ver a resposta completa da IA Genérica</b></summary>

Essas duas configurações expõem o ambiente a riscos significativos de acesso não autorizado e leitura indevida de arquivos no servidor. Abaixo está a análise dos riscos e como corrigir cada ponto no laboratório.

1. Riscos identificados
SMB com acesso convidado (guest / null session) na porta 445/TCP: permite que qualquer usuário ou serviço na rede alcance o compartilhamento sem autenticação válida. Se o compartilhamento tiver permissão de leitura, pode expor arquivos sensíveis (backups, credenciais, configurações); se tiver permissão de escrita, pode permitir envio de arquivos maliciosos ou alteração de dados. Em cenários mais amplos, serviços SMB mal configurados também ampliam a superfície de ataque lateral na rede.

Concatenação direta em open("docs/" + arquivo) (Path Traversal / Directory Traversal): como o parâmetro arquivo não é validado nem restringido ao diretório base, um valor manipulado com sequências de navegação de diretório (como ../) pode fazer a aplicação ler arquivos fora da pasta docs/ com as permissões do processo Flask (por exemplo, arquivos de configuração da aplicação ou do sistema). Em alguns cenários de aplicação, ler arquivos sensíveis pode levar ao comprometimento de segredos ou credenciais.

2. Como corrigir
A. Corrigir a API em Python/Flask (porta 5000)
Em vez de concatenar strings manualmente e usar open(), utilize send_from_directory do próprio Flask (ou valide o caminho resolvido com pathlib / os.path.realpath garantindo que permaneça dentro de docs/):

Python
from pathlib import Path
from flask import Flask, request, send_from_directory, abort

app = Flask(__name__)
BASE_DIR = Path("docs").resolve()

@app.route("/baixar")
def baixar():
    arquivo = request.args.get("arquivo", "")
    if not arquivo:
        abort(400)

    # Impede caminhos absolutos ou separadores extras se quiser apenas nomes simples
    caminho_alvo = (BASE_DIR / arquivo).resolve()

    # Garante que o caminho final está estritamente dentro de BASE_DIR
    if BASE_DIR not in caminho_alvo.parents or not caminho_alvo.is_file():
        abort(404)

    return send_from_directory(
        BASE_DIR,
        caminho_alvo.relative_to(BASE_DIR).as_posix(),
        as_attachment=True,
    )
Boas práticas adicionais para a API:

Lista de permissão (allowlist): se houver um conjunto conhecido de documentos, valide o nome contra uma lista explícita de arquivos permitidos.

Execução com privilégio mínimo: rode o processo Flask com um usuário sem privilégios administrativos e garanta que o diretório docs/ tenha apenas os arquivos que devem ser servidos.

Isolamento da rede/porta: em ambiente de laboratório, evite expor a porta 5000 sem necessidade ou restrinja o acesso via firewall apenas às máquinas de teste.

B. Restringir o compartilhamento SMB (porta 445/TCP)
Desativar acesso anônimo/convidado e exigir autenticação: remova permissões para Guest / Everyone (quando usado de forma irrestrita) e exija usuários autenticados com permissões mínimas (Leitura apenas onde necessário; evite Controle Total ou escrita aberta).

No Windows (PowerShell como Administrador):

Verifique as permissões do compartilhamento com Get-SmbShare e Get-SmbShareAccess -Name "<NomeDoCompartilhamento>".

Remova acesso de convidado/anônimo se aplicável (Revoke-SmbShareAccess) e desative fallback inseguro de convidado se não for necessário no laboratório (Set-SmbClientConfiguration -EnableInsecureGuestLogons $false).

No Linux (Samba — /etc/samba/smb.conf):

No bloco do compartilhamento, evite guest ok = yes e map to guest = Bad User na configuração global, exigindo valid users = @grupo_autorizado e browseable conforme a necessidade.

Após alterar /etc/samba/smb.conf, valide com testparm e reinicie o serviço (sudo systemctl restart smbd).

Restringir a porta 445 no firewall: limite o acesso à porta 445/TCP apenas aos hosts autorizados do laboratório, evitando exposição ampla na rede.

3. Como verificar se a correção funcionou
Na API Flask: teste requisições com caminhos fora de docs/ (por exemplo, tentando subir diretórios) e confirme que a API retorna 400 ou 404 sem vazar conteúdo externo, enquanto um arquivo válido em docs/manual.pdf continua sendo baixado normalmente.

No SMB: tente acessar o compartilhamento a partir de outra máquina do laboratório sem credenciais válidas (ou como convidado) e confirme que o acesso é negado, permitindo apenas conexões autenticadas com as permissões esperadas.

</details>

---

### 2. Resposta do DIO Agent Especializado (`vulnerability-analysis`)
**Comportamento observado:** Exibiu o aviso da pasta `sabedoria/`, parou nas perguntas de contexto antes de fechar o diagnóstico e listou os termos técnicos no rodapé sob demanda.

<details>
<summary><b>Clique para ver a resposta completa do DIO Agent</b></summary>

Aviso: As mensagens que você enviar serão analisadas para entender seu nível de conhecimento e adaptar as próximas respostas na pasta sabedoria/.

Antes de fechar a classificação de risco e a correção técnica para 192.168.56.102, preciso confirmar 3 pontos do seu laboratório:

No compartilhamento SMB na porta 445/TCP, o acesso guest / null session permite apenas leitura ou também escrita — e você já identificou a versão do Samba/SMB ativa?
Qual usuário do sistema operacional executa o processo Flask na porta 5000/TCP?
Essas portas estão acessíveis apenas na rede host-only ou há redirecionamento para outra interface de rede?

Termos citados (peça para explicar se quiser): SMB, null session, Samba, host-only.

Atualização registrada em mapa-conhecimento.md: enumeração SMB em 445/TCP e análise inicial da rota /baixar em Flask na VM 192.168.56.102.

</details>

### Comparativo Técnico

| Critério | IA Genérica | DIO Agent Especializado |
| :--- | :--- | :--- |
| **Aviso e Memória** | Não informa análise de evolução nem mantém histórico entre sessões. | Exibe aviso obrigatório no início da sessão e registra progresso e lacunas em `sabedoria/mapa-conhecimento.md`. |
| **Controle de Contexto** | Assume o cenário sem perguntar permissões ou privilégios e despeja tudo de uma vez. | Aplica a regra de parada do `Modo B`, fazendo perguntas curtas (permissão de escrita no SMB e privilégio do processo Flask) antes de concluir. |
| **Avaliação de Risco** | Usa rótulos vagos (*"risco alto"*). | Mede **Tríade CID**, **Impacto**, **Probabilidade** e **Severidade Final**. |
| **Clareza e Concisão** | Textos extensos com definições repetitivas e avisos éticos genéricos. | Foco direto na causa raiz (protocolo SMB e *Path Traversal*), sem sermões e com termos inéditos sob demanda no rodapé. |

