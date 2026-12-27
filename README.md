# Desafio Axur — Scraping e análise de imagem com IA

Script Python desenvolvido para um desafio de avaliação técnica da Axur, focado em visão computacional e integração de APIs: extrai uma imagem de uma página web, envia para um modelo de IA gerar uma legenda detalhada e submete a resposta à plataforma de avaliação.

## 🛠️ Ferramentas
- requests
- BeautifulSoup4
- API de IA de análise de imagem (Florence-2)
- venv/pip

## 💻 Linguagens usadas
- Python
- JSON

## Fluxo
1. **Scraping** — acessa a URL do desafio e extrai a imagem em Base64 (`BeautifulSoup4`).
2. **IA** — envia a imagem à API de inferência (modelo `microsoft-florence-2-large`, instrução `<DETAILED_CAPTION>`).
3. **Submissão** — posta a resposta gerada na plataforma de avaliação.

## Como executar
```bash
python -m venv venv
# Windows: .\venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
```

Configure o token de autorização **por variável de ambiente** (nunca no código):

```bash
# Linux/macOS
export AXUR_TOKEN="seu-token"
# Windows PowerShell
$env:AXUR_TOKEN = "seu-token"
```

```bash
python main.py
```

> ⚠️ Nunca publique token, chave ou senha em código, README ou commit. Use variável de ambiente ou `.env` local fora do Git.

Documentação de boas práticas em `docs/boas-praticas/`.
