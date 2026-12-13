# Como instalar esta skill

Esta pasta é uma **skill** para o Claude. Escolha onde você usa o Claude:

## Claude.ai (web e desktop)
1. Em **Configurações → Capacidades**, ative a execução de código (*code execution*).
2. Vá em **Personalizar → Skills** e clique em **+ → Enviar skill**.
3. Envie o arquivo **.zip** desta skill (o mesmo que você baixou).
4. Pronto: é só pedir no chat o que a skill faz. O Claude ativa a skill sozinho quando o pedido combina.

> Skills exigem plano pago do Claude (Pro, Max, Team ou Enterprise).

## Claude Code
**Opção 1 — instalar a pasta**
1. Descompacte o .zip.
2. Copie a pasta da skill para `~/.claude/skills/` (todas as suas sessões) ou para `.claude/skills/` dentro de um projeto (só aquele projeto).
3. Abra uma nova sessão. Use `/nome-da-pasta` ou peça normalmente.

**Opção 2 — marketplace da VVerner (todas as skills, com atualizações)**
```
/plugin marketplace add v-verner/vverner-skills
/plugin install vverner-comercial@vverner-skills
```
Troque `vverner-comercial` pela área desejada: `vverner-wordpress`, `vverner-conteudo-seo`, `vverner-financeiro`, `vverner-atendimento`, `vverner-juridico`, `vverner-processos`.

## API do Claude
Envie a pasta para `POST /v1/skills` e use a ferramenta `code_execution`. Guia oficial: https://platform.claude.com/docs/en/build-with-claude/skills-guide

---
Mais skills grátis: https://vverner.com/skills/
Skills independentes, sem afiliação ou endosso da Anthropic. Claude é marca da Anthropic, PBC.
