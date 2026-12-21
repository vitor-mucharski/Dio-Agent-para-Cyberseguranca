# Mapa de Conhecimento

Registro evolutivo do nível técnico e dos tópicos estudados nas sessões com o DIO Agent.

## Conceitos e Nível Observado

| Data | Tópico | Nível Observado | Observações |
| :--- | :--- | :--- | :--- |
| 2026-12-20 | Reconhecimento em laboratório (VM local) | Intermediário básico / Prático | Identificou IP privado (`192.168.56.101`), portas abertas (`21`, `80`), versão exata de serviço (`vsftpd 2.3.4`) e login `anonymous`. |
| 2026-12-20 | Revisão de código Python + SQL | Em desenvolvimento | Reconheceu o padrão suspeito de concatenação direta de strings em query SQL de login, mas pediu avaliação de risco e correção. |
| 2026-12-20 | Classificação de risco (Tríade CID, Impacto × Probabilidade) | Introduzido | Primeiro contato registrado com matriz de severidade e anatomia defensiva de `vsftpd 2.3.4` (CVE-2011-2523) e SQL Injection. |

## Lacunas / Próximos Pontos para Validar

- Confirmar se entendeu a diferença entre **código SQL** e **dados** em *queries parametrizadas* (`prepared statements`).
- Confirmar permissões e conteúdo real do diretório `anonymous` do FTP na VM alvo (`192.168.56.101`).
- Aprofundar em armazenamento seguro de senhas (*hash* com `bcrypt`/`argon2`) e proteção de tráfego em trânsito (SFTP/FTPS e HTTPS/TLS).
