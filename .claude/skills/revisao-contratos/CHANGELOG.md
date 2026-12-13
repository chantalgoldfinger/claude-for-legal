# Changelog: revisao-contratos

SemVer. MAJOR muda o formato da entrega, MINOR traz orientação ou arquivo novo, PATCH corrige texto ou base legal. Cada entrada tem data e o porquê.

## [1.1.0] · 2026-11-25

### Adicionado
- Plano B para quando falta o contrato, o anexo ou o conector, porque analisar a partir de resumo do usuário esconde o risco que mora na redação exata.
- Regra de não afirmar que salvou o relatório sem o retorno da ferramenta, para o advogado não contar com um arquivo que não existe.

### Alterado
- O fluxo agora tira partes, regime e posição do próprio contrato e da conversa e pergunta só o que falta, uma pergunta por vez, para não repetir ao usuário o que o texto já responde.
- Exemplo marcado como fictício, com a indicação de copiar a forma e não o conteúdo.

### Corrigido
- A condição puramente potestativa passou a citar o art. 122 do CC. O art. 476 trata só da exceção do contrato não cumprido.

## [1.0.1] · 2026-11-25

### Corrigido
- `name` agora é igual ao nome da pasta. O upload do arquivo .skill no Claude recusa nome com espaço ou acento, e a skill não instalava por ele.

## [1.0.0] · 2026-08-04

### Adicionado
- Versão publicada em chatjuridico.com.br/claude/skills/ antes do versionamento. O histórico anterior a esta data está no git do site.
