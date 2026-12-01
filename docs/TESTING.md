# Estratégia de testes — Adote um Vira Lata: Painel

Decisão de quais testes valem para cada parte do projeto. Catálogo de tipos e matriz default: `~/.claude/TESTES.md`. Partes definidas em [ARCHITECTURE.md](ARCHITECTURE.md). Estratégia aprovada pelo Lucas antes da implementação.

Status: <PREENCHER: rascunho | aprovada em AAAA-MM-DD>

## 1. Formato da suíte
- Formato: Troféu
- Por quê: Uma aplicação só com regra, dados e telas: regra de negócio com unitários, integração (banco real de teste) como foco, E2E só nas jornadas críticas pela UI.

## 2. Testes por parte

Preencher uma linha por parte listada em ARCHITECTURE.md. Tipos: estático, unitário, componente, integração, API, contrato, E2E, aceitação, visual, desempenho, segurança, acessibilidade, migração.

| Parte | Risco principal | Tipos aplicados | Ferramenta | Roda em | Fora de escopo e motivo |
|---|---|---|---|---|---|
| Domínio / regras de negócio | Cálculo ou regra errada | estático, unitário, aceitação | Pest (unit) | local, PR | Mutação só no núcleo crítico (custo) |
| Persistência / migrations | Perda de dado, migração irreversível | integração, migração | Pest feature tests com banco de teste; migrate:fresh e migrate:rollback no CI | PR | |
| Autenticação e permissões | Acesso indevido a dado de outro usuário | unitário, integração por papel, segurança | Pest feature tests com banco de teste; composer audit + gitleaks + Larastan | PR | |
| Camada web / API / endpoints | Contrato quebrado, status ou erro errado | API, integração, contrato | Pest feature tests (HTTP); OpenAPI + Spectral/Schemathesis | PR | |
| Componentes de UI | Estado ou variante quebrada | componente, visual, acessibilidade | Pest com testes de componente Blade/Livewire; Playwright screenshots; axe (via Playwright/Dusk) + passada manual de teclado | local, PR | |
| Telas e fluxos | Jornada quebrada, divergência do protótipo aprovado | E2E, visual, acessibilidade | Laravel Dusk ou Playwright; Playwright screenshots | PR (smoke), nightly | E2E só nas jornadas críticas |
| Integrações externas | Indisponibilidade ou mudança de contrato do terceiro | integração com fake, contrato, resiliência | Pest feature tests com banco de teste | PR | Chamada real ao terceiro nunca roda no PR |
| Jobs, filas, agendamentos | Execução duplicada ou perdida | unitário, integração | Pest feature tests com banco de teste | PR | |
| Infra / deploy | Deploy quebrado | estático, smoke pós-deploy | health check | deploy | |

"Roda em": local (pré-commit ou sob demanda), PR (CI bloqueante), deploy (smoke pós-deploy), nightly (agendado).

## 3. Testes do projeto inteiro
- Estático: Pint + Larastan (PHPStan) + gitleaks, no `lefthook.yml` e no CI.
- Smoke: <PREENCHER: o que checa e quando roda (primeiro job do CI e depois do deploy)>.
- Regressão: a suíte completa roda em todo PR. Bug corrigido entra com teste que falha antes da correção, no mesmo PR.
- Aceitação: cada história do `PRD.md` tem ao menos um teste (ou checagem manual descrita) ligado ao critério de aceite. Mapa em [Rastreabilidade](#5-rastreabilidade).
- Exploratório: <PREENCHER: antes de cada release, charter de 30-60 min>.
- Não funcionais: desempenho (k6 (~/.claude/templates/k6-load-test.js); meta <PREENCHER>), segurança (composer audit + gitleaks + Larastan), acessibilidade (axe (via Playwright/Dusk) + passada manual de teclado), compatibilidade (matriz <PREENCHER>).

## 4. Regras
- Cada teste no nível mais baixo que pega o defeito; sem repetir caso de borda entre níveis.
- Teste de regra de negócio nasce antes ou junto do código (TDD, `/tdd`).
- Dependência externa nunca é real nos testes automatizados de PR: usar fake, stub ou servidor de teste. Produção nunca.
- Dados de teste: <PREENCHER: fixtures | factories | seed>, sem dado pessoal real.
- Flaky: corrigir ou quarentenar com issue em até <PREENCHER: 1 semana>; nunca reexecutar até passar.
- Cobertura: gate de <PREENCHER: %> sobre <PREENCHER: domínio/regra de negócio>. Cobertura é alarme, não meta.
- Teste visual/E2E de tela referencia o protótipo aprovado em `design/telas.md`.

## 5. Rastreabilidade

| História (PRD) | Critério de aceite | Teste(s) | Nível |
|---|---|---|---|
| US-01 | <PREENCHER> | <caminho do teste> | <unitário/E2E/manual> |

## 6. Comandos

```bash
php artisan test    # unitário + componente + integração
php artisan dusk     # E2E
./vendor/bin/pint --test && ./vendor/bin/phpstan analyse    # estático
```

## 7. Pronto (Definition of Done) para PR
- [ ] Testes novos ou alterados cobrem a mudança no nível certo
- [ ] Suíte completa verde no CI
- [ ] Bug corrigido tem teste de regressão
- [ ] Tela nova ou alterada tem protótipo aprovado e teste (E2E/visual/a11y) conforme a tabela da seção 2
- [ ] Este arquivo atualizado se a estratégia mudou
