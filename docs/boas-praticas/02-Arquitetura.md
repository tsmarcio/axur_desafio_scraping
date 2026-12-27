# Desafio Axur — Scraping e análise de imagem com IA — Arquitetura

## Visão da solução

Um único script, `main.py` (Python 3), organizado em três funções que espelham as três etapas do desafio, mais o bloco principal que as executa em sequência com tratamento de erro:

| Função | Responsabilidade |
|---|---|
| `get_image_bytes()` | Faz o scraping da página do desafio, localiza a tag `<img>` com BeautifulSoup, valida o formato Base64 embutido e devolve a imagem decodificada em bytes |
| `send_image_to_model(image_bytes)` | Recodifica a imagem em Base64, monta o payload multimodal e chama a API de inferência do modelo de visão |
| `submit_response(response_json)` | Posta o JSON retornado pelo modelo no endpoint de submissão e confirma o aceite |

## Fluxo de dados

```
Página do desafio (HTML com imagem em Base64 embutida)
        │  requests + BeautifulSoup
        ▼
Imagem em bytes  ──►  payload multimodal (image_url + <DETAILED_CAPTION>)
        │  API chat/completions · microsoft-florence-2-large · Bearer
        ▼
JSON com a descrição gerada pela IA
        │  API de submissão · Bearer
        ▼
[✅] Resposta submetida com sucesso!
```

O diagrama visual deste fluxo está em `imagens/fluxo.svg` e é exibido no README do repositório.

## Componentes e dependências

- **Python 3** — linguagem do script.
- **requests** — chamadas HTTP (scraping, inferência e submissão).
- **BeautifulSoup4** — parse do HTML da página do desafio.
- **base64 / json / os** — módulos da biblioteca padrão: decodificação e recodificação da imagem, manipulação do JSON e leitura das variáveis de ambiente.
- **Modelo microsoft-florence-2-large** — acessado pela API de inferência da plataforma, sem instalação local.

Dependências externas declaradas em `requirements.txt`: apenas `requests` e `beautifulsoup4`.

## Configuração

Nenhuma credencial fica no código. A configuração vem de variáveis de ambiente:

- `AXUR_TOKEN` — token Bearer da plataforma de avaliação (obrigatório; sem ele o script para com mensagem clara antes de qualquer chamada).
- `AXUR_SCRAPE_URL` — URL pessoal da página do desafio (opcional; o padrão no código é um endereço de exemplo com `SEU_ID_DO_DESAFIO`).

Os endpoints de inferência (`/v1/chat/completions`) e de submissão (`/api/submit-response`) são constantes no topo do script.

## Robustez

- **Timeouts explícitos** em todas as chamadas HTTP: 30 s no scraping, 120 s na inferência (modelo de visão pode demorar) e 30 s na submissão — o script nunca fica pendurado esperando para sempre.
- **Validação por etapa:** status HTTP conferido em cada chamada; presença da tag `<img>` e do atributo `src` verificada; formato `data:image/jpeg;base64,` validado antes da decodificação.
- **Logs por etapa:** mensagens `[INFO]` de progresso e `[ERRO]` com a causa, incluindo status e corpo da resposta da API em caso de falha.

## Estrutura do repositório

| Arquivo/pasta | Papel |
|---|---|
| `main.py` | O script completo do desafio |
| `requirements.txt` | Dependências externas |
| `image.jpeg` | Imagem real extraída durante o desafio (evidência do resultado) |
| `imagens/` | Capa, telas ilustrativas, fluxo e terminal da vitrine (SVG) |
| `README.md` | Apresentação do desafio, do esforço e do resultado |
| `docs/boas-praticas/` | Esta documentação (9 documentos) |
| `launch.json` | Configuração de depuração do editor |
| `server.js` | Rascunho auxiliar em Node, fora do fluxo do desafio |
