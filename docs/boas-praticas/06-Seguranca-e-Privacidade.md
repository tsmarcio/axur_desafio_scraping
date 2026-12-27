# Desafio Axur — Scraping e análise de imagem com IA — Segurança e privacidade

## Estado atual

O repositório público **não expõe nenhum token, chave ou senha**: o `main.py` atual lê o token exclusivamente da variável de ambiente `AXUR_TOKEN`, a URL pessoal do desafio vem de `AXUR_SCRAPE_URL`, e nem o README nem esta documentação contêm qualquer valor de credencial. Os exemplos de configuração usam apenas textos de marcação (`seu-token-aqui`, `SEU_ID_DO_DESAFIO`).

O token usado no desafio original, em maio de 2025, era pessoal e temporário e, segundo o autor, **já expirou há tempos e não é mais válido**. Nenhum valor antigo é reproduzido aqui.

## Regras adotadas neste projeto

- **Credencial fora do código:** token somente em variável de ambiente da máquina de quem executa — nunca escrito em código, README, documento ou commit.
- **Arquivo local protegido:** se um `.env` local for usado, ele fica fora do Git (protegido pelo `.gitignore`) e nunca é compartilhado.
- **Parada segura:** sem `AXUR_TOKEN` definido, o script encerra com mensagem clara antes de qualquer chamada de rede, em vez de tentar executar sem autenticação.
- **Timeouts em todas as chamadas HTTP**, para o script não ficar pendurado nem repetir requisições sem controle.
- **Logs sem segredo:** as mensagens de progresso e de erro mostram etapa, status e corpo de resposta da API quando necessário ao diagnóstico, mas nunca o valor do token.

## Privacidade e escopo da coleta

- O scraping acessa **somente a página do próprio desafio**, indicada pela avaliadora, e extrai apenas a imagem do exercício.
- Nenhum dado pessoal de terceiros é coletado, armazenado ou publicado. A única imagem do repositório, `image.jpeg`, é a imagem do exercício extraída durante o desafio.
- As telas em `imagens/` são recriações ilustrativas feitas para a vitrine, rotuladas como tal — não são prints de sistemas internos da empresa e não contêm dados de clientes, funcionários ou da plataforma.
- A resposta submetida à plataforma é a descrição da imagem gerada pelo modelo de visão, conforme o enunciado do desafio.

## Se o projeto for reutilizado

- Emitir um token novo junto à avaliadora e configurá-lo somente por variável de ambiente; nunca reaproveitar credencial antiga.
- Revisar os termos de uso do site acessado antes de qualquer novo scraping.
- Manter a regra de ouro: se um segredo aparecer em qualquer arquivo, ele deve ser considerado comprometido, removido do arquivo e substituído por um novo — sem nunca republicar o valor.
