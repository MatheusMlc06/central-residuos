# ♻️ Central de Resíduos

Demo de um sistema de **fichas de descarte de resíduos industriais e ativos**, com fluxo de aprovação por assinaturas digitais e ficha pronta para impressão/PDF.

> Recriação de portfólio, feita do zero com dados fictícios. A versão que desenvolvi em produção rodava em **ColdFusion + Oracle**, com envio da ficha assinada para o **SharePoint** e controle de refugo de peças e baixa de patrimônio.

## Fluxo de assinaturas

Solicitante → Supervisor do setor → Meio Ambiente → Patrimônio / Financeiro

Qualquer etapa pode **rejeitar** a ficha com motivo, que fica registrado.

## Funcionalidades

- **Abertura de ficha**: tipo (refugo, ativo, embalagem, sucata), setor, código/patrimônio, quantidade, peso e destino
- **Assinatura por etapa**: só quem é da vez consegue assinar (troque o usuário no topo para testar)
- **Progresso visual** das assinaturas em cada ficha
- **Ficha formatada** para impressão ou PDF, com nome e data de cada assinatura
- **Indicadores**: fichas abertas, aguardando você, concluídas no mês e peso total descartado
- **Filtro** por status e busca

## Como rodar

Abra o index.html no navegador. Não precisa de servidor nem banco; os dados ficam no localStorage.

## Tecnologias

HTML · CSS · JavaScript · localStorage
*(original: ColdFusion 2023 · Oracle · SharePoint)*

---
Feito por [Matheus Lima](https://github.com/MatheusMlc06)
