# Adote um Vira Lata: Painel

Contexto do projeto para a CLI de IA. Regras globais em `~/.claude/CLAUDE.md` valem; aqui só o específico do repo. `CLAUDE.md` e `GEMINI.md` são symlinks para este arquivo.

## O que é
Painel da equipe da ONG Adote um Vira Lata em Laravel + MySQL (inclui Doações por Pix, `scripts/posts` com `claude -p` e API para o repo irmão `ong-catalogo`).
Perfil: monolito · Stack: Laravel (PHP) (ver `.projeto.yml`)

## Documentação (ler antes de mexer)
- [docs/PRD.md](docs/PRD.md): problema, histórias e critérios de aceite
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): partes do sistema e decisões (ADR em docs/adr/)
- [docs/TESTING.md](docs/TESTING.md): quais testes valem para cada parte e como rodar
- [DESIGN.md](DESIGN.md): design system
- [design/telas.md](design/telas.md): inventário de telas e aprovação
- [docs/API.md](docs/API.md): contrato da API (OpenAPI), convenções de erro e versionamento
- [docs/DATA.md](docs/DATA.md): entidades, migrações, retenção e backup

## Regras de fluxo
- Mudança de comportamento atualiza PRD/ARCHITECTURE/TESTING no mesmo PR.
- Teste no nível certo conforme `docs/TESTING.md`; bug corrigido ganha teste de regressão.
- Estratégia de testes e arquitetura precisam de "aprovado em AAAA-MM-DD" (Lucas) antes da implementação.
- Perfil monólito: tela só é implementada com protótipo `aprovada` em `design/telas.md`. Sem aprovação, parar e pedir.
- Componente ou token novo entra no `DESIGN.md` antes ou junto da tela.
- Contrato e dados: endpoints em `docs/API.md` (mesmo que só a própria UI consuma), migrações reversíveis e `docs/DATA.md` atualizado.
- Mantenha fronteiras por módulo (domínio, persistência, web) mesmo no mesmo deploy; regra de negócio não mora em controller nem em componente.

## Comandos
- Instalar: `composer install`
- Dev: `php artisan serve` (painel na porta 3000, site na 3001)
- Build: `yarn build  # só se houver front (Vite)`
- Testes: `php artisan test` · E2E: `php artisan dusk`
- Lint/typecheck: `./vendor/bin/pint --test && ./vendor/bin/phpstan analyse`

## Convenções
- Laravel <PREENCHER: versão> + PHP <PREENCHER: versão>; banco <PREENCHER: MySQL | PostgreSQL | SQLite>; testes com Pest; formatação com Laravel Pint.
- Controller fino; regra de negócio em Actions/Services. Validação sempre em Form Request, nunca solta no controller.
- Eloquent com relacionamentos tipados; evitar N+1 (`with()`). Migrations sempre reversíveis (`down()`).
- Endpoint novo: teste de feature primeiro (`/tdd`).
- Estrutura: `app/Actions`, `app/Http/{Controllers,Requests,Resources}`, `app/Models`, `database/{migrations,factories,seeders}`, `tests/{Unit,Feature}`.
- Deploy: <PREENCHER: passos/servidor>. Filas, jobs e integrações: <PREENCHER>.
- <PREENCHER: convenções específicas deste projeto>

## Notas do projeto
- Brief do projeto: [docs/brief.md](docs/brief.md).
- Decisões registradas: [docs/decisoes.md](docs/decisoes.md).
- Dados de adotantes só no painel, nunca no catálogo público.
- Nada vai ao ar sem a coordenação aprovar o cadastro do animal.
- Perfis: coordenação, cuidado e saúde, financeiro, ajudante temporário, visitante.
- Catálogo público fica no repo irmão `ong-catalogo`, que consome a API deste painel.
