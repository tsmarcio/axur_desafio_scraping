# Desafio Axur — Scraping e análise de imagem com IA — Changelog

## Maio de 2025 — O desafio

- Desafio de avaliação técnica da Axur realizado na plataforma da avaliadora e **concluído com sucesso**: scraping da imagem em Base64 embutida na página, descrição gerada pelo modelo de visão microsoft-florence-2-large (`<DETAILED_CAPTION>`) e resposta submetida e aceita pela API da plataforma.
- Repositório criado com o script `main.py`, a imagem real extraída (`image.jpeg`) e o README inicial.

## 27 de dezembro de 2026 — Boas práticas e guias

- Adicionados os 9 documentos de boas práticas em `docs/boas-praticas/`.
- README reescrito sem nenhum valor de token, com instrução de configuração por variável de ambiente.
- Adicionadas as seções **🛠️ Ferramentas** e **💻 Linguagens usadas** no README, padrão adotado em todos os projetos do autor no GitHub.

## 27 de dezembro de 2026 — Vitrine profissional (commit `d0a1bcc`)

- README refeito como vitrine para recrutadores: capa visual, apresentação da empresa, o desafio, o esforço passo a passo, competências demonstradas e o resultado de sucesso em destaque.
- Novas imagens em `imagens/` (SVG): capa, recriação ilustrativa da tela da empresa, recriação ilustrativa da plataforma do desafio, diagrama de fluxo e terminal com as mensagens reais de log do script — todas rotuladas como ilustração quando aplicável, ao lado da imagem real extraída no desafio.
- `main.py` sanitizado: token lido da variável de ambiente `AXUR_TOKEN`, URL do desafio via `AXUR_SCRAPE_URL` e timeouts explícitos em todas as chamadas HTTP, mantendo a lógica original do desafio.
- Renderização do README e das imagens conferida no ar, no GitHub.

## 27 de dezembro de 2026 — Revisão das boas práticas

- Os 9 documentos de `docs/boas-praticas/` revisados e expandidos para refletir o estado real atual: estrutura com `imagens/`, código sanitizado com variáveis de ambiente, resultado concluído com sucesso, verificações efetivamente feitas e o estado de segurança atual (nenhum token exposto; o token original já expirou).
