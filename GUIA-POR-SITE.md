# Guia por site: o que foi feito e como

Caso real (13/11/2026): pessoa sócia de várias empresas e parte em processos. Cada site tem um caminho próprio. Os formulários mudam: confira antes de usar.
**[você]** = passo que só o titular faz (CPF, documento, captcha, conta, senha, código).

| Site | O que expõe | Como fazer | Observações |
|---|---|---|---|
| **CNPJ Biz** | Sócios de cada empresa | `cnpj.biz/contato` → "Gerenciar meus dados" → CNPJ → "Ocultar minha empresa" → **[você]** Enviar → confirmar no e-mail | Um envio por CNPJ. Só ocultar o nome do sócio não resolveu; ocultar a empresa esconde a página inteira |
| **Casa dos Dados** | Sócios de cada empresa | `casadosdados.com.br/solucao/cnpj/remocao/<CNPJ sem pontos>` → e-mail → **[você]** reCAPTCHA e Enviar → **[você]** clicar "Confirmar" no e-mail | Sem captcha dá "Token do captcha inválido". Sem confirmar, o pedido não vale |
| **Guia do CNPJ** | Página da empresa | `guiadocnpj.com.br/solicitacao` → CNPJ, nome, e-mail, "Remover a página da empresa" | Sem protocolo; resposta por e-mail. Só para empresas em que seu nome aparece |
| **ConsultaSócio** | Página do sócio | Página `/remover/<nome>/` do site → **[você]** captcha e botão | O link "remover" da página principal pode levar a anúncio |
| **EFIRMA** | Página do sócio | Botão de remoção dentro do perfil (não o formulário de contato) | Site: 7 dias; Google: 30 |
| **Infoville** | Sócio | Formulário de remoção do site | Gera protocolo; promete 48 h |
| **Adv Dinâmico** | Sócio | Formulário do site | **[você]** pede CPF e captcha. 48 h úteis |
| **silo.tips** | PDF antigo hospedado | Formulário em `silo.tips/contact` | E-mail é devolvido. Sem protocolo: guarde capturas e confira o link |
| **Escavador** | Processos, diários e página de pessoa | Processos/diários: ferramenta oficial, uma página por vez. Página de pessoa: formulário para titulares de dados | **[você]** CPF, código e assinatura gov.br. Pode recusar pedido feito só por e-mail |
| **BuscaSim** | Sócios | Formulário de bloqueio de dados; sem efeito, e-mail com as URLs | Levou mais de um mês e reiterações; no fim a página respondeu 410 |
| **Econodata** | Páginas de empresa e bases comerciais | E-mail ao DPO (`dpo@econodata.com.br`); o suporte responde pedindo o **link da página**: responda no mesmo chamado | Análise humana, demora |
| **Jusbrasil** | Processos e página de pessoa | **Um único pedido ao DPO** (`privacidade-jusbrasil.zendesk.com`, categoria desidentificação) listando todos os processos e páginas | **[você]** CPF e anexo do documento. O "Reportar" por processo exige foto do documento a cada vez. Não foi preciso ativar a conta. Pode recusar ou mostrar só iniciais |
| **PDF em site de terceiros** (ex.: sindicato) | Nome em relatório | E-mail ao contato do site com o link e o pedido de tarjar o nome; pedir encaminhamento ao responsável | Sem resposta: ligar |

## Não vale pedir
- **Tribunais, diários oficiais e Portal da Transparência:** fonte oficial pública.
- **Google "Remover informações pessoais":** só dados sensíveis. O Google atualiza sozinho depois que o site de origem remove.
- **Homônimos:** confirme que o resultado é seu antes de pedir.

## Acompanhamento
| Quando | O que |
|---|---|
| 48 h | Infoville, Adv Dinâmico e similares |
| ~7 dias | Refazer a busca no Google; conferir cada CNPJ nos agregadores |
| 15 dias | Prazo legal (LGPD art. 19, II). Sem resposta: reiterar |
| 30 dias | Petição de Titular na ANPD (gov.br/anpd), um site por requerimento, com prova original |
| 30 dias | Google termina de tirar dos resultados |

## Dicas
- Confira a página, não o e-mail de "concluído".
- A ANPD pode declarar que não tem competência sobre nome de sócio ligado a empresa.
- Procure confirmações no Gmail com `in:anywhere` (spam e Promoções).
- Clique só nos links de confirmação dos pedidos que acabou de fazer.
- Guarde o protocolo de cada pedido: serve para a ANPD.
- Apague o documento de identidade das suas pastas depois de enviar.
