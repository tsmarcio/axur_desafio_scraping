![Capa — Desafio técnico internacional da Axur, concluído com sucesso](imagens/capa.svg)

# Desafio Axur — Web Scraping + IA de Visão ✅ Concluído com sucesso

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup4-0a1f44?style=for-the-badge)](https://www.crummy.com/software/BeautifulSoup/)
[![Florence-2](https://img.shields.io/badge/IA%20de%20vis%C3%A3o-Florence--2-ffc400?style=for-the-badge&labelColor=0a1f44)](https://huggingface.co/microsoft/Florence-2-large)
[![API REST](https://img.shields.io/badge/API-REST-22c55e?style=for-the-badge&labelColor=0a1f44)](#o-esforço-passo-a-passo)
[![Status](https://img.shields.io/badge/Status-conclu%C3%ADdo%20com%20sucesso-22c55e?style=for-the-badge)](#resultado)

**Desafio de avaliação técnica de uma empresa americana/global de cibersegurança, resolvido de ponta a ponta em Python:** extrair uma imagem escondida em Base64 dentro de uma página web, descrevê-la com um modelo de inteligência artificial de visão e submeter a resposta à API da plataforma — **com sucesso, confirmado pela própria plataforma**.

> 🏆 **Resultado: `[✅] Resposta submetida com sucesso!`** — a mensagem final do script, aceita pela API de submissão do desafio.

**Repositório:** [github.com/tsmarcio/axur_desafio_scraping](https://github.com/tsmarcio/axur_desafio_scraping)

## 🛠️ Ferramentas

- Python · requests · BeautifulSoup4
- Modelo de visão **microsoft-florence-2-large** (instrução `<DETAILED_CAPTION>`)
- API estilo `chat/completions` com payload multimodal (imagem + texto)
- Autenticação **Bearer token** · Base64 · venv/pip · Git/GitHub

## 💻 Linguagens usadas

- Python
- JSON

---

## A empresa: Axur

A **Axur** é uma empresa global de **cibersegurança externa**, com operação nos **Estados Unidos**, especializada em proteger marcas na internet: monitora a web aberta, a deep web e a dark web para detectar sites falsos, perfis fraudulentos, vazamentos de dados e outras ameaças digitais — e derrubar esse conteúdo (takedown) antes que ele prejudique empresas e clientes.

![Print do site oficial da Axur — página inicial, Cibersegurança Externa Avançada](imagens/tela-axur-oficial-1.png)

*Print do site oficial [axur.com/pt-br](https://www.axur.com/pt-br/) — página inicial: "Cibersegurança Externa Avançada", soluções com IA para proteger empresas de ameaças fora do perímetro.*

![Print do site oficial da Axur — soluções, do takedown agêntico à inteligência de ameaças](imagens/tela-axur-oficial-2.png)

*Print do site oficial [axur.com/pt-br](https://www.axur.com/pt-br/) — seção de soluções: "Do takedown agêntico à inteligência avançada de ameaças".*

![Print do site oficial da Axur — Veja em ação, resultados dos clientes](imagens/tela-axur-oficial-3.png)

*Print do site oficial [axur.com/pt-br](https://www.axur.com/pt-br/) — "Veja em ação": 49x de retorno sobre o investimento com takedowns automatizados e 96% dos clientes renovando com a Axur.*

Foi para o processo seletivo dessa empresa que este desafio foi desenvolvido, em **maio de 2025** — um teste prático, com prazo e plataforma própria de avaliação, no padrão de um processo internacional. **O processo seletivo foi conduzido a partir de Boston, nos Estados Unidos, e o desafio foi concluído com sucesso.**

## O desafio

A plataforma de avaliação (`intern.aiaxuropenings.com`) apresentava uma página com uma imagem. A missão era automatizar tudo, sem intervenção manual:

1. **Extrair** a imagem da página por web scraping;
2. **Descrever** a imagem usando um modelo de IA de visão;
3. **Submeter** a resposta gerada de volta à plataforma, pela API oficial do desafio.

![Recriação ilustrativa da plataforma do desafio](imagens/tela-desafio.svg)

*Recriação ilustrativa da plataforma do desafio, feita para esta vitrine (não é um print oficial).*

Parece simples — mas a imagem **não era um arquivo comum**: ela estava embutida no HTML como texto em **Base64** (`data:image/jpeg;base64,...`), sem URL própria para baixar. Era preciso descobrir isso inspecionando a página, decodificar o conteúdo e reconstruir a imagem em bytes antes de qualquer chamada de IA.

## O esforço, passo a passo

![Fluxo da solução em três etapas: extrair, descrever e submeter](imagens/fluxo.svg)

*O fluxo completo da solução: scraping → IA de visão → submissão autenticada.*

### 1. 🔎 Descobrir e extrair a imagem escondida (`get_image_bytes`)

- Requisição HTTP à página do desafio com `requests` e conferência do status da resposta;
- Parse do HTML com **BeautifulSoup** para localizar a tag `<img>`;
- A descoberta-chave: o `src` não era um link, e sim a imagem inteira codificada em **Base64** dentro do HTML;
- Validação do formato (`data:image/jpeg;base64,`), remoção do prefixo e **decodificação para bytes** com `base64.b64decode`;
- Erros tratados com mensagens claras em cada ponto: página fora do ar, tag ausente ou formato inesperado.

### 2. 🤖 Descrever a imagem com IA de visão (`send_image_to_model`)

- Recodificação da imagem em Base64 para montar o payload da API;
- Montagem do **payload multimodal** no formato `chat/completions`: um bloco `image_url` (a imagem) + um bloco `text` com a instrução **`<DETAILED_CAPTION>`**, que pede ao modelo uma descrição detalhada da cena;
- Chamada ao modelo **`microsoft-florence-2-large`** com autenticação **Bearer token**;
- Tratamento de erro exibindo status e corpo da resposta da API, para diagnosticar qualquer falha sem adivinhação.

### 3. 📤 Submeter a resposta (`submit_response`)

- Envio do JSON retornado pelo modelo ao endpoint de submissão da plataforma, com o mesmo token de autenticação;
- Confirmação pelo status HTTP e pela mensagem de sucesso do script;
- Log completo da execução, etapa por etapa (`[INFO]` / `[ERRO]`), para acompanhar exatamente o que aconteceu em cada fase.

## Resultado

![Terminal com a execução do script terminando em sucesso](imagens/terminal-sucesso.svg)

*Recriação do terminal com as mensagens reais de log do `main.py`, terminando em `[✅] Resposta submetida com sucesso!`.*

E esta é a **imagem real extraída pelo scraping durante o desafio** — um trem descarrilando, que o modelo de visão precisou descrever:

![Imagem real extraída pelo scraping durante o desafio: trem descarrilando](image.jpeg)

*Imagem real (`image.jpeg`) recuperada de dentro do HTML da página do desafio, decodificada do Base64 pelo script.*

## Competências demonstradas

| Competência | Onde aparece neste desafio |
|---|---|
| **Web scraping** | Extração de conteúdo embutido no HTML com requests + BeautifulSoup |
| **Manipulação de dados** | Decodificação/recodificação Base64 e reconstrução da imagem em bytes |
| **Integração com IA** | Payload multimodal (imagem + texto) para modelo de visão Florence-2 |
| **APIs REST** | Chamadas autenticadas (Bearer), leitura de status e tratamento de respostas |
| **Robustez** | Validação em cada etapa, logs `[INFO]`/`[ERRO]` e mensagens de falha claras |
| **Segurança** | Token fora do código, lido de variável de ambiente (`AXUR_TOKEN`) |
| **Autonomia** | Desafio internacional, com plataforma e regras próprias, resolvido de ponta a ponta |

## Como executar

```bash
python -m venv venv
# Windows: .\venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
```

Configure o token de autorização **por variável de ambiente** (nunca no código):

```bash
# Linux/macOS
export AXUR_TOKEN="seu-token-da-plataforma"
export AXUR_SCRAPE_URL="https://intern.aiaxuropenings.com/scrape/SEU_ID_DO_DESAFIO"

# Windows PowerShell
$env:AXUR_TOKEN="seu-token-da-plataforma"
$env:AXUR_SCRAPE_URL="https://intern.aiaxuropenings.com/scrape/SEU_ID_DO_DESAFIO"
```

```bash
python main.py
```

> 🔐 Nunca publique token, chave ou senha em código, README ou commit. Use variável de ambiente ou `.env` local fora do Git. (O token usado no desafio original já expirou há tempos; o código publicado aqui lê tudo do ambiente.)

## Estrutura do repositório

| Arquivo/pasta | O que é |
|---|---|
| `main.py` | O script completo do desafio (scraping → IA → submissão) |
| `image.jpeg` | Imagem real extraída da página durante o desafio |
| `imagens/` | Prints do site oficial da Axur, capa, tela ilustrativa do desafio, fluxo e terminal desta vitrine |
| `requirements.txt` | Dependências (`requests`, `beautifulsoup4`) |
| `docs/boas-praticas/` | Documentação de boas práticas do projeto |

📚 Documentação de boas práticas em [`docs/boas-praticas/`](docs/boas-praticas/).

---

**Autor:** Márcio Teles — Analista de Sistemas Sênior (17+ anos; C#/.NET, dados/BI e infraestrutura) · [Portfólio](https://tsmarcio.github.io/powerbi-portfolio/) · [GitHub](https://github.com/tsmarcio)
