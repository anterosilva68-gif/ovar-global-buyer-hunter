# OVAR GLOBAL BUYER HUNTER

Agente inicial para pesquisa, qualificação e priorização de potenciais compradores internacionais para um terreno industrial em Ovar, Portugal.

## Estado da V1
- Perfil oficial do ativo
- Motor de geração de pesquisas
- Base de leads e controlo de empresas processadas
- Qualificação e Buyer Score
- Geração de relatórios
- Execução automática diária via GitHub Actions

## Importante
Esta versão gera e organiza pesquisas; não executa pesquisa web comercial por si só sem configurar uma fonte/API de pesquisa. Não inventa leads.

## Execução local
```bash
python src/search_expansion.py
python src/generate_report.py
```

## GitHub
Depois de descarregar e extrair o ZIP:
1. Criar um repositório chamado `ovar-global-buyer-hunter`.
2. Carregar todos os ficheiros.
3. Fazer commit.
4. Em Actions, ativar o workflow.
