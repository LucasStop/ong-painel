# Adote um Vira Lata — Painel da equipe: brief

## Objetivo
Painel de gestão em Laravel + MySQL para a equipe da ONG Adote um Vira Lata, incluindo cadastro de animais, fila de interessados, controle de perfis, doações por Pix, script de posts (`scripts/posts` com `claude -p`) e API para o catálogo público (repo irmão `ong-catalogo`).

## Stack
Laravel, MySQL, Pix (doações), script em `scripts/posts` com `claude -p`.

## Escopo do MVP
- Painel da equipe: cadastro de animais, status (disponível, em tratamento, adotado) e fila de interessados
- Doações (Pix): página com QR Code e lista de campanhas ativas com meta e valor arrecadado
- Posts (`scripts/posts` com `claude -p`): gera legenda e texto de adoção a partir da ficha do animal
- Perfis: coordenação, cuidado e saúde, financeiro, ajudante temporário e visitante
- Ajudantes temporários: autocadastro com período do contrato com faculdade/escola, aprovação da coordenação, cadastro em massa por lote, formulário de presença por dia e avaliação no final
- API consumida pelo catálogo público no repo irmão `ong-catalogo`

## Depois (v2)
- Ficha de saúde, histórico de vacinas, termo de adoção em PDF
- Prestação de contas pública por campanha
- Card de imagem pronto para Instagram

## Decisões já tomadas
- Laravel no painel porque já é dominado e há infra Laravel operada; o catálogo em Next.js (`ong-catalogo`) consome a API do painel.
- Dados de adotantes ficam só no painel, nunca no catálogo público.
- A ONG decide o que é público: nada vai ao ar sem a coordenação aprovar o cadastro do animal.
- Acesso por perfis: coordenação, cuidado e saúde, financeiro, ajudante temporário e visitante; o mapa de perfis e fluxos vem antes do modelo de dados.
- Ajudantes temporários se cadastram sozinhos e informam o período do contrato com a faculdade ou escola; a coordenação aprova; prever também cadastro em massa por lote.
- Se um app da ONG precisar de IA, usa chave de API com modelo barato (sem login de IA dentro dos apps); o script de posts usa `claude -p`.

## Marcos
- Semana 3: mapa de perfis e fluxos, modelo de dados e painel de cadastro.
- Semana 7: doações e posts.
- Semana 9: entrega e treinamento da equipe.

## Definição de pronto
- Catálogo público no ar, painel de cadastro e doação por Pix em uso pela ONG.
