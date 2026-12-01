# Decisões

- 2026-11-30: Laravel + MySQL no painel; o catálogo público em Next.js (repo irmão `ong-catalogo`) consome a API do painel.
- 2026-11-30: Dados de adotantes ficam só no painel, nunca no catálogo público.
- 2026-11-30: A ONG decide o que é público: nada vai ao ar sem a coordenação aprovar o cadastro do animal.
- 2026-11-30: Perfis aprovados: coordenação, cuidado e saúde, financeiro, ajudante temporário e visitante; o mapa de perfis e fluxos vem antes do modelo de dados.
- 2026-11-30: Ajudantes temporários se cadastram sozinhos informando o período do contrato com faculdade/escola e aguardam aprovação da coordenação, com suporte a cadastro em massa por lote, presença diária e avaliação final.
- 2026-11-30: App da ONG que precisar de IA usa chave de API com modelo barato (sem login de IA dentro dos apps); o script de posts (`scripts/posts`) usa `claude -p`.
