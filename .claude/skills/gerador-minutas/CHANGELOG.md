# Changelog: gerador-minutas

SemVer. MAJOR muda o formato da entrega, MINOR traz orientação ou arquivo novo, PATCH corrige texto ou base legal. Cada entrada tem data e o porquê.

## [1.1.0] · 2026-11-25

### Adicionado
- Plano B para quando o conector não está ativo ou a gravação falha, com a regra de nunca afirmar que salvou sem o retorno da ferramenta.

### Alterado
- A coleta agora usa primeiro a conversa, o modelo e o cadastro e pergunta o restante em blocos curtos, começando pelos dados que mudam a estrutura, porque o formulário inteiro de uma vez costuma voltar pela metade.
- Exemplo marcado como fictício, com a indicação de copiar a forma e não o conteúdo.

## [1.0.1] · 2026-11-25

### Corrigido
- `name` agora é igual ao nome da pasta. O upload do arquivo .skill no Claude recusa nome com espaço ou acento, e a skill não instalava por ele.

## [1.0.0] · 2026-08-04

### Adicionado
- Versão publicada em chatjuridico.com.br/claude/skills/ antes do versionamento. O histórico anterior a esta data está no git do site.
