# Fundamentos de Segurança da Informação

Base conceitual utilizada pela skill `vulnerability-analysis` para classificar cenários e orientar correções.

## 1. Conceitos Centrais

- **Ativo:** Qualquer recurso com valor para o sistema ou organização (credenciais, banco de dados, servidor, código-fonte, disponibilidade de um serviço).
- **Vulnerabilidade:** Fraqueza ou falha de projeto, implementação ou configuração que pode ser explorada (ex.: serviço FTP transmitindo credenciais em texto claro).
- **Ameaça:** Agente, evento ou técnica capaz de explorar uma vulnerabilidade (ex.: interceptação de tráfego na rede local via *sniffing*).
- **Risco:** Probabilidade de uma ameaça explorar uma vulnerabilidade combinada ao impacto técnico e operacional resultante.

## 2. Tríade CID (CIA Triad)

- **Confidencialidade:** Garante que apenas entidades autorizadas acessem a informação. Quebras comuns: vazamento de credenciais, exposição de arquivos sensíveis, ausência de criptografia em trânsito ou repouso.
- **Integridade:** Garante que dados e configurações não sejam alterados ou corrompidos sem autorização. Quebras comuns: *upload* arbitrário de arquivos, injeção de comandos/SQL, adulteração de pacotes.
- **Disponibilidade:** Garante que sistemas e dados estejam acessíveis quando necessários. Quebras comuns: exaustão de recursos (DoS), travamento de serviços por entradas malformadas, exclusão não autorizada.

## 3. Matriz de Avaliação: Impacto × Probabilidade = Severidade

| Critério | Baixo | Médio | Alto / Crítico |
| :--- | :--- | :--- | :--- |
| **Probabilidade** | Exige acesso físico, privilégio alto prévio ou condição rara | Exige acesso à rede local ou autenticação comum | Explorável remotamente sem autenticação com ferramentas públicas |
| **Impacto** | Exposição de metadados sem comprometimento direto | Acesso parcial a dados ou degradação limitada | Execução remota de código (RCE), acesso administrativo total ou vazamento massivo |

**Regra de Severidade:**
- **Crítica / Alta:** Alta probabilidade + Alto impacto (correção imediata).
- **Média:** Alta probabilidade + Baixo impacto, ou Baixa probabilidade + Alto impacto (correção planejada no curto prazo).
- **Baixa / Informativa:** Baixa probabilidade + Baixo impacto (endurecimento preventivo / *hardening*).

## 4. Boas Práticas de Correção (*Hardening*)

1. **Menor privilégio:** Serviços e usuários devem operar apenas com as permissões estritamente necessárias.
2. **Criptografia em trânsito e repouso:** Substituir protocolos em texto claro (FTP, Telnet, HTTP) por alternativas cifradas (SFTP/FTPS, SSH, HTTPS).
3. **Validação e sanitização de entrada:** Nunca confiar em dados vindos do cliente ou da rede sem checar tipo, tamanho e formato.
4. **Superfície mínima de ataque:** Desativar contas anônimas, portas ociosas e banners que revelam versões exatas de software.
5. **Gestão de atualizações:** Manter *daemons*, bibliotecas e sistemas operacionais atualizados contra CVEs conhecidas.

