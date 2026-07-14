# Operational AI Diagnostic

Skill para Claude que transforma transcrições de entrevistas, reuniões, dailies, plannings e retros em
diagnóstico operacional estruturado: mapa de atividades, achados classificados, análise de capacidade,
oportunidades de IA/automação e quick wins.

Nasceu de um uso real em estudo operacional de área de produto, testado em rodadas de entrevistas com
times de PO, UX, Customer Success, QA e Process Operations.

## O que ela faz

Cole qualquer transcrição, ATA ou anotação de reunião e a skill entrega:

- Resumo executivo
- Tabela de atividades mapeadas (frequência, tempo, volume, ferramentas)
- Achados classificados (gargalo, retrabalho, espera, dependência, risco, quick win...)
- Análise de capacidade com fórmula de esforço semanal
- Oportunidades de IA e automação, com viabilidade, risco e pré-requisitos
- Quick wins separados de recomendações de médio/longo prazo
- Perguntas de aprofundamento quando faltam dados
- Síntese pronta para relatório ou slide executivo

## Como usar

Instale a skill no seu ambiente Claude (Claude Code, Claude Cowork, ou via skills customizadas) e cole o
conteúdo da reunião. Comandos disponíveis:

| Comando | O que faz |
|---|---|
| `"Analise esta entrevista"` | Template completo |
| `"Resumo rápido"` | Resumo + achados + quick wins |
| `"Classifique os achados"` | Só tabela de achados |
| `"Gere oportunidades de IA"` | Só seção de IA/automação |
| `"Consolide as entrevistas"` | Compara múltiplas entrevistas, identifica padrões |
| `"Monte a matriz de esforço"` | Análise de capacidade calculada |
| `"Monte o diagnóstico executivo"` | Narrativa executiva com recomendações priorizadas |
| `"Transforme em slide"` | Estrutura de apresentação |

## Princípios

A skill nunca avalia desempenho individual — foca no sistema de trabalho. Não inventa dados: sinaliza
lacunas e sugere como validar. Separa fato, inferência e recomendação. Toda oportunidade de automação
vem acompanhada de risco e pré-requisitos de governança.

## Autor

Criada por [Victor Lanzaro](https://www.instagram.com/lanzaro.prod) — conteúdo sobre Product Ops, IA
aplicada e operações de produto.

## Licença

MIT
