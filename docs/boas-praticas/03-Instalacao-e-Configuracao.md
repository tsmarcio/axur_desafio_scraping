# Desafio Axur — Scraping e análise de imagem com IA — Instalação e configuração

## Pré-requisitos

- **Python 3** instalado.
- Acesso à internet (o script chama a página do desafio e as APIs da plataforma).
- Um **token de autorização válido** da plataforma de avaliação e a **URL pessoal** da página do desafio. O token usado no desafio original, em maio de 2025, já expirou há tempos — para rodar o fluxo completo hoje seria necessário um novo acesso emitido pela avaliadora.

## Instalação

Clone o repositório, crie um ambiente virtual e instale as dependências:

```bash
python -m venv venv
# Windows: .\venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
```

As únicas dependências externas são `requests` e `beautifulsoup4`.

## Configuração (variáveis de ambiente)

O token **nunca** vai no código, no README ou em commit — somente em variável de ambiente da sua máquina:

```bash
# Linux/macOS
export AXUR_TOKEN="seu-token-aqui"
export AXUR_SCRAPE_URL="https://intern.aiaxuropenings.com/scrape/SEU_ID_DO_DESAFIO"

# Windows PowerShell
$env:AXUR_TOKEN="seu-token-aqui"
$env:AXUR_SCRAPE_URL="https://intern.aiaxuropenings.com/scrape/SEU_ID_DO_DESAFIO"
```

| Variável | Obrigatória | Para que serve |
|---|---|---|
| `AXUR_TOKEN` | Sim | Token Bearer das APIs de inferência e de submissão. Sem ela, o script para com a mensagem `[ERRO] Defina a variável de ambiente AXUR_TOKEN antes de executar.` |
| `AXUR_SCRAPE_URL` | Não | URL pessoal da página do desafio. Sem ela, o script usa o endereço de exemplo embutido no código, que não corresponde a um desafio real. |

Se preferir um arquivo `.env` local, mantenha-o fora do Git (o `.gitignore` do projeto já protege arquivos locais desse tipo) e nunca o compartilhe.

## Execução

```bash
python main.py
```

A saída esperada, etapa por etapa, está descrita no [Manual do usuário](04-Manual-do-Usuario.md).

## Conferência rápida sem token

Mesmo sem acesso válido à plataforma, dá para conferir a instalação: com o ambiente virtual ativo e as dependências instaladas, `python -m py_compile main.py` valida a sintaxe do script, e executar sem `AXUR_TOKEN` deve parar imediatamente com a mensagem de erro de configuração acima — sem fazer nenhuma chamada de rede.
