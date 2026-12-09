# Workstream

Organize. Execute. Evolve.

Workspace pessoal para gestão operacional de demandas, projetos, ideias e diário de trabalho.

## Executar

Abra `index.html` no navegador ou execute `python -m http.server 8000` na raiz e acesse http://localhost:8000.

## MVP

- Visão geral com prioridades e indicadores
- Kanban de demandas com CRUD, prazo, solicitante e prioridade
- Projetos com progresso calculado pelas demandas vinculadas
- Banco de ideias e diário de trabalho
- Busca, filtros e exportação JSON

## Limitações e segurança

Persistência via localStorage, restrita ao navegador e à origem. Não há login, sincronização, importação de backup nem backend. Não use dados corporativos confidenciais; a aplicação não é homologada para esse fim. O repositório contém somente código genérico. Nenhum deploy foi configurado.

## Próximas etapas

Validar fluxo de uso, adicionar importação de backup e testes automatizados; avaliar armazenamento autenticado somente após aprovação das políticas corporativas.
