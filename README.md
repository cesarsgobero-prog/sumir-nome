# sumir-nome

Skill do Claude Code para remover ou ocultar o próprio nome da internet no Brasil, usando a LGPD (art. 18, IV e VI, e §2º; art. 19, II).

Cobre agregadores de CNPJ e de sócios (CNPJ Biz, Casa dos Dados, Guia do CNPJ, ConsultaSócio, EFIRMA, Infoville, Econodata), sites de processos (Jusbrasil) e PDFs antigos, com o canal de cada site, as armadilhas encontradas e os prazos de acompanhamento.

Testado de 13/11 a 23/12/2026. Os formulários dos sites mudam: confira antes de usar.

## Guia por site

O que foi feito em cada site e como: veja [GUIA-POR-SITE.md](GUIA-POR-SITE.md).

## Instalar

Copie a pasta `remover-nome-internet-lgpd` para `~/.claude/skills/` (no Windows, `C:\Users\<você>\.claude\skills\`).

## Regras embutidas

O agente não digita CPF/RG/CNH, não anexa documentos, não resolve captcha, não cria nem ativa conta e não grava dados sensíveis em arquivos. Esses passos ficam com o usuário.

## Aviso

Nome de sócio e processos judiciais são públicos por lei. A remoção costuma ser parcial. Isto não é aconselhamento jurídico.

## Licença

MIT. Veja o arquivo `LICENSE`.
