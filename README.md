# CareerOS — busca e organização de candidaturas

**Aplicação web em Python/FastAPI com autenticação e dados por usuário.** Reúne oportunidades, perfil, currículos e acompanhamento de candidaturas, mantendo a revisão e o envio sob controle da pessoa usuária.

[**Experimentar o aplicativo**](https://careeros-v1.onrender.com/) · [Fontes e filtros](docs/BUSCA_DE_VAGAS.md) · [Documentação](docs/README.md)

![Interface do CareerOS com dados fictícios e autenticação/API simuladas](docs/assets/portfolio-overview.png)

A captura mostra a interface real com serviços simulados; não comprova o funcionamento do ambiente publicado. [Procedimento de captura](docs/PORTFOLIO_CAPTURES.md).

## Avalie a jornada

1. Crie uma conta e siga as instruções de confirmação exibidas na tela.
2. Revise o perfil e busque vagas por termo, local, modalidade e nível.
3. Salve uma oportunidade e altere o status da candidatura.
4. Importe um currículo fictício e revise os campos antes de salvar.
5. Compare currículo/vaga e experimente a exportação dos dados da conta.

O plano gratuito pode levar algum tempo para iniciar. A busca combina catálogos públicos e integrações opcionais; a disponibilidade depende das fontes e da configuração.

## O que demonstra tecnicamente

| Decisão | Código e evidências |
| --- | --- |
| Validar entradas e trabalhar com sessão e dados por usuário | [API](app/cloud/main.py), [testes](tests/test_cloud_api.py) |
| Distinguir sessão recusada de falha temporária do provedor | [Autenticação](app/cloud/auth.py), [testes de resiliência](tests/test_cloud_auth_resilience.py) |
| Coletar fontes com concorrência, cache e filtros geográficos | [Motor](app/cloud/discovery.py), [testes regionais](tests/test_regional_search.py) |
| Descobrir fontes regionais com limites de rede | [Descoberta](app/cloud/source_discovery.py), [testes](tests/test_source_discovery.py) |
| Isolar dados no banco | [Migração RLS](supabase/migrations/202611030001_cloud.sql), [teste SQL](supabase/tests/cloud_rls.sql) |

**Stack:** Python, FastAPI, Pydantic, HTTPX, Supabase Auth/PostgreSQL/Storage, HTML/CSS/JavaScript e React no módulo de autenticação. Extensões e aplicação Windows têm ciclos independentes.

## Evidência da busca

Existe uma [medição histórica de 09/11/2026](docs/SEARCH_ENGINE_2026-11-09.md), com [dados agregados e método](docs/SEARCH_BENCHMARK_2026-11-09.json): 32 catálogos responderam naquela coleta, em 10,14 s no ambiente local. Isso não é SLA do site nem prova de precisão, vagas ativas ou adequação ao nível júnior.

Para repetir a medição atual dos catálogos públicos, após preparar as dependências: `python scripts/measure_search_catalog.py`. A coleta atualiza o cache local e os resultados mudam com as fontes. Ainda falta uma avaliação de relevância com consultas fixas e revisão humana.

## Executar e verificar

Requer Python 3.12. Na raiz:

```bash
python -m venv .venv
# Ative o ambiente virtual conforme seu sistema.
python -m pip install -r requirements-cloud.txt pytest
python -m uvicorn app.cloud.main:app --reload --host 127.0.0.1 --port 8000
```

Abra `http://127.0.0.1:8000`. Para autenticar e persistir dados, siga a configuração de Supabase no [guia web](docs/WEB_MVP.md). Sem ela, as rotas privadas recusam acesso.

```bash
python -m pytest -q tests/test_cloud*.py tests/test_regional_search.py tests/test_source_discovery.py
node scripts/test_cloud_loading.cjs
node scripts/test_profile_import.cjs
```

O [workflow cloud](.github/workflows/cloud-ci.yml) já inclui os testes regionais e de descoberta. Testes simulados não substituem homologação real de OAuth, RLS e Storage.

## Estado e limites

MVP web em evolução, versão cloud `1.1.1`. Vídeo, avaliação de relevância e consolidação das validações cloud reais continuam pendentes. O score é heurístico e não representa chance de contratação. Capturar uma página de LinkedIn/Indeed pela extensão não significa ter API de busca desses portais. IA usa provedores configuráveis; não há treinamento de modelo próprio.

[Guia técnico e funcionalidades detalhadas](README_TECHNICAL.md) · [Índice e histórico](docs/README.md)
