# Arquitetura de API REST com Cache em Memória (TTL) & JWT

> **Simulador de Cache HIT/MISS ao vivo (GitHub Pages):** [https://hsgustavoo.github.io/Desafio-cache/](https://hsgustavoo.github.io/Desafio-cache/)

## Contexto do Projeto
Projeto acadêmico da graduação em **ADS (UNILAVRAS)** demonstrando uma arquitetura backend em camadas (`routes → controllers → services → models`) com autenticação JWT, logging e camada de cache em memória (`node-cache`, TTL de 30 segundos) para reduzir carga no banco MySQL.

## Meu Papel (Arquitetura Funcional & Organização em Camadas)
- **Especificação e regras:** atuei na definição dos fluxos de negócio (Clientes, Produtos e Usuários), critérios de autenticação, política de expiração (30s) e invalidação de cache em operações de escrita.
- **Execução colaborativa:** desenvolvido na graduação em parceria com colegas e apoio de IA, com sintaxe de todos os módulos verificada via `node --check`.

## O que está disponível no GitHub Pages
Em `docs/index.html`, um **simulador interativo de Cache HIT/MISS** demonstra visualmente a diferença entre consulta ao banco (~120ms) e leitura em cache (~2ms) com contagem regressiva de TTL e invalidação em escrita.
