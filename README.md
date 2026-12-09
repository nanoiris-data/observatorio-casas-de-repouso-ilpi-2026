Página canônica do estudo: https://casasderepousodobrasil.com.br/observatorio

# Observatório das casas de repouso e ILPIs no Brasil 2026 — dados agregados

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25017687.svg)](https://doi.org/10.5281/zenodo.25017687)

Dados agregados do «Observatório das casas de repouso e ILPIs no Brasil 2026», estudo da NanoIris para Casas de Repouso do Brasil (casasderepousodobrasil.com.br). Contém só tabelas agregadas já publicadas no observatório: nenhum nome de instituição, nenhum CNPJ, nenhum dado de pessoas. Não é conteúdo médico nem avaliação de instituições.

- **Autoria:** NanoIris (https://nanoiris.com)
- **Data:** 2026-12-09 (dados e publicação)
- **Licença:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Atribuição: «NanoIris para Casas de Repouso do Brasil, sobre dados públicos da Receita Federal, IBGE (Censo 2022) e MDS (Censo SUAS 2024) (CC BY 4.0)» e link para https://casasderepousodobrasil.com.br/observatorio.
- **DOI:** https://doi.org/10.5281/zenodo.25017687

## Arquivos

### `data/observatorio-ilpi-2026-estados.csv`

Instituições de longa permanência para idosos (ILPIs) com CNPJ ativo por estado, comparadas com a população de 60 anos ou mais do Censo 2022. 27 linhas, uma por UF (é o CSV público da página do observatório).

| Colunas | |
|---|---|
| Estado | unidade da federação |
| ILPIs com CNPJ ativo | estabelecimentos ativos com atividade principal 8711-5/02 (Receita Federal, base de 03/2026) |
| Participação % | participação no total do Brasil |
| Pessoas com 60 anos ou mais (Censo 2022) | IBGE, tabela 9514 |
| 60+ na população % | peso das pessoas de 60 anos ou mais na população do estado |
| ILPIs por 100 mil pessoas 60+ | densidade |
| Pessoas 60+ por ILPI | inverso da densidade |
| fonte; licenca; atualizado | repetidos em cada linha |

### `data/censo-suas-2024-acolhimento-pessoas-idosas-uf.csv`

Rede de acolhimento para pessoas idosas no SUAS por UF: unidades governamentais e não governamentais, vagas, pessoas acolhidas e pessoas acolhidas por grau de dependência declarado (Censo SUAS 2024). 27 UFs e o total Brasil.

| Colunas | |
|---|---|
| UF | unidade da federação (última linha = Brasil) |
| Unidades para pessoas idosas; Governamentais; Não governamentais | unidades de acolhimento para pessoas idosas e natureza |
| Vagas; Pessoas acolhidas | capacidade e pessoas acolhidas declaradas pelas unidades |
| Acolhidos grau de dependência I/II/III | pessoas acolhidas por grau de dependência (classificação da RDC ANVISA 502/2021), como declarado pelas unidades; a soma pode ser menor que o total de acolhidos |
| fonte; licenca; atualizado | repetidos em cada linha |

### `data/observatorio-ilpi-2026-municipios-8-ou-mais.csv`

Os 202 municípios com pelo menos 8 ILPIs com CNPJ ativo (7.000 dos 11.193 estabelecimentos), com a população de 60 anos ou mais e a densidade por 10 mil idosos.

| Colunas | |
|---|---|
| Município; UF | município e unidade da federação |
| ILPIs com CNPJ ativo | estabelecimentos ativos com atividade principal 8711-5/02 |
| Pessoas com 60 anos ou mais (Censo 2022) | IBGE, tabela 9514 |
| ILPIs por 10 mil pessoas 60+ | densidade |
| fonte; licenca; atualizado | repetidos em cada linha |

Formato: CSV com separador «;», UTF-8 com BOM, vírgula decimal.

## Método

- Estabelecimentos: dados abertos do CNPJ da Receita Federal (base de 03/2026), estabelecimentos ativos com atividade principal 8711-5/02 (instituições de longa permanência para idosos): 11.193 em 2.379 municípios.
- População idosa: IBGE, Censo Demográfico 2022, tabela 9514 (população residente por idade).
- Rede de acolhimento: MDS, Censo SUAS 2024, microdados das Unidades de Acolhimento, só as unidades para pessoas idosas (1.982).
- Nenhuma densidade com menos de 8 estabelecimentos; o arquivo de municípios traz só os que têm pelo menos 8.

## Limites

- A Receita conta CNPJs que se declaram ILPI, não instituições licenciadas; casas com outro CNAE principal ficam de fora.
- O Censo SUAS não cobre as casas privadas fora da assistência social.
- Os dados do diretório (sites lidos, transparência, avaliações) e as notícias do estudo NÃO estão nestes arquivos.
- Não é conteúdo médico nem avaliação de instituições: nenhuma instituição é nomeada, classificada ou avaliada.

## Fontes

- Receita Federal, dados abertos do CNPJ — https://www.gov.br/receitafederal/pt-br/assuntos/orientacao-tributaria/cadastros/consultas/dados-publicos-cnpj
- IBGE, Censo 2022, SIDRA tabela 9514 — https://sidra.ibge.gov.br/tabela/9514
- MDS, Censo SUAS 2024 — https://github.com/sagicad-mds/censo-suas-2024

## Como citar

```
NanoIris (2026). Observatório das casas de repouso e ILPIs no Brasil 2026 — dados agregados (versão 2026.12) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25017687. Estudo: https://casasderepousodobrasil.com.br/observatorio
```

O relatório completo (36 páginas, PDF), com todos os capítulos, figuras e os dados em Excel e CSV, é gratuito em https://casasderepousodobrasil.com.br/observatorio.

Próxima atualização: edição 2027. Dúvidas e dados sob medida: intelligence@nanoiris.com

## English

Aggregated tables from the 2026 Observatory of nursing homes and long-term care facilities for older people (ILPIs) in Brazil by NanoIris for Casas de Repouso do Brasil: 11,193 establishments with an active CNPJ registered as long-term care facilities for older people, by state and by municipality (municipalities with at least 8), compared with the population aged 60+ from the 2022 IBGE Census, and the social-assistance care network for older people from the SUAS Census 2024 (units, places, residents). No institution or personal names, no CNPJ. Not medical content nor an assessment of institutions. Data in Portuguese; licence CC BY 4.0.

Canonical page: https://casasderepousodobrasil.com.br/observatorio · DOI: https://doi.org/10.5281/zenodo.25017687 · Cite as: NanoIris (2026), Observatory of nursing homes and long-term care facilities for older people (ILPIs) in Brazil 2026 — aggregated data, Zenodo, https://doi.org/10.5281/zenodo.25017687
