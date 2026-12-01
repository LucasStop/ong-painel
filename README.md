# Adote um Vira Lata: Painel

Painel de gestão em Laravel + MySQL para a ONG Adote um Vira Lata, com cadastro de animais, perfis, doações por Pix, script de posts e API para o catálogo público.

## Documentação
| Documento | Para quê |
|---|---|
| [docs/PRD.md](docs/PRD.md) | Problema, solução, histórias e critérios de aceite |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Partes do sistema, dados, segurança, deploy |
| [docs/TESTING.md](docs/TESTING.md) | Testes por parte, comandos e definição de pronto |
| [docs/adr/](docs/adr/) | Decisões de arquitetura |
| [DESIGN.md](DESIGN.md) | Design system (tokens, componentes, regras) |
| [design/telas.md](design/telas.md) | Telas, protótipos e status de aprovação |
| [docs/API.md](docs/API.md) | Contrato da API, convenções, erros e versionamento |
| [docs/DATA.md](docs/DATA.md) | Modelo de dados, migrações, retenção e backup |

Perfil: monolito · Stack: Laravel (PHP)

## Requisitos
- <PREENCHER: versões de runtime, ferramentas>

## Começando
```bash
composer install
cp .env.example .env   # preencher valores; nunca commitar .env
php artisan serve
```

## Testes
```bash
php artisan test
./vendor/bin/pint --test && ./vendor/bin/phpstan analyse
```
Detalhes em [docs/TESTING.md](docs/TESTING.md).

## Contribuindo
- Trabalho começa numa issue; branch criada pela issue (`N-slug`).
- PR com `Closes #N`, título em Conventional Commits (`tipo(escopo): resumo`).
- UI: protótipo aprovado em `design/telas.md` antes de implementar.

## Licença
Licença MIT. Veja [LICENSE](LICENSE).
