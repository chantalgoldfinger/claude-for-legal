# Changelog

## 1.1.0 — 2026-11-23
- Revisão guiada pelo Search Console (foco: CTR). Antes, em 28 dias até 21/11/2026: 85 impressões, 6 cliques, CTR 7,06%, posição média 4,2.
- Snippet reescrito: `seo.title` "Skill de revisão de contrato para Claude: riscos e ajustes" e `seo.description` com a dor, o resultado e "grátis, em português". Nos últimos 90 dias o Search Console só listou as buscas "lgpd skill claude" e "skill gratis" (1 impressão cada, posições 10 e 9), então o snippet segue o padrão de busca "skill de [tema] para claude" da rotina e reforça "grátis".
- Novos casos especiais no SKILL.md: triagem rápida quando o prazo para assinar é curto; contrato em inglês ou de empresa estrangeira (trecho original com tradução livre, lei e foro no exterior, moeda, LGPD); NDA isolado encaminhado à skill `acordo-de-confidencialidade`, se instalada; resposta a "posso assinar?" sem certeza; arquivo ilegível exige versão legível, sem supor cláusulas.
- Linha final obrigatória passou a incluir "Confira a legislação vigente" (regra do CONTRIBUTING para temas jurídicos), também no exemplo.
- Gatilhos novos na `description` ("multa rescisória", "cláusula abusiva", "contrato de prestação de serviços do cliente", contrato em inglês).
- Novos evals 4 (contrato em inglês de plataforma estrangeira com prazo curto) e 5 (foto de contrato com página cortada).
- Simulação dos evals 1 a 3: o fluxo cobria os casos; a lacuna encontrada foi a linha final sem "confira a legislação vigente".
- Fonte conferida: último commit em `small-business/skills/contract-review` em 15/09/2026, antes da versão 1.0.0; nada a incorporar.
- Página: snippet novo, passo sobre contratos em inglês e prazo curto e nova pergunta frequente sobre contratos de plataformas estrangeiras e LGPD.

## 1.0.0 — 2026-11-17
- Primeira versão, adaptada para o Brasil a partir de [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/tree/main/small-business/skills/contract-review).
