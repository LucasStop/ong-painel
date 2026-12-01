# PRD — Adote um Vira Lata: Painel

Painel de gestão em Laravel + MySQL para a ONG Adote um Vira Lata, com cadastro de animais, perfis, doações por Pix, script de posts e API para o catálogo público.

## Problem Statement
Cadastro de animais, fila de adoção, voluntários e doações da ONG ficam espalhados em planilhas e conversas soltas.

## Solution
Painel da equipe em Laravel + MySQL com controle por perfis, aprovação de animais pela coordenação, doações por Pix, script de posts (`scripts/posts` com `claude -p`) e API para o repo irmão `ong-catalogo`.

## User Stories
Cada história tem critério de aceite, que vira teste (ver [TESTING.md](TESTING.md), seção Rastreabilidade).
Se a história envolve tela, ela aparece em [../design/telas.md](../design/telas.md).

| ID | História | Critério de aceite (dado / quando / então) |
|---|---|---|
| US-01 | Como <papel>, quero <ação>, para <benefício> | Dado <contexto>, quando <ação>, então <resultado> |

## Implementation Decisions
- Plataforma e stack: Laravel, PHP, MySQL, Pix, `scripts/posts` (`claude -p`)
- Partes do sistema: ver [ARCHITECTURE.md](ARCHITECTURE.md).
- Decisões técnicas e de produto: ver [decisoes.md](decisoes.md).

## Design Decisions
- Design system: [../DESIGN.md](../DESIGN.md). Telas e aprovação: [../design/telas.md](../design/telas.md).
- <PREENCHER: decisões de experiência: plataforma, tema claro/escuro, idiomas>

## Testing Decisions
- Estratégia e matriz por parte: [TESTING.md](TESTING.md).
- <PREENCHER: o que torna um bom teste aqui, módulos que merecem teste mais pesado>

## Out of Scope
- Ficha de saúde, histórico de vacinas e termo de adoção em PDF (v2); prestação de contas pública por campanha (v2); card de imagem pronto para Instagram (v2); site público do catálogo (repo irmão `ong-catalogo`).

## Further Notes
- Marcos: Semana 3 (mapa de perfis e fluxos, modelo de dados e painel de cadastro), Semana 7 (doações e posts), Semana 9 (entrega e treinamento da equipe). Pronto quando: catálogo público no ar, painel de cadastro e doação por Pix em uso pela ONG.
