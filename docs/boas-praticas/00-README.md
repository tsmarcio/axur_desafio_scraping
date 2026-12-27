# Desafio Axur — Scraping e análise de imagem com IA — Visão geral

## O que é

Script em Python desenvolvido para um desafio de avaliação técnica da **Axur**, empresa global de cibersegurança externa com operação nos Estados Unidos (o processo seletivo deste desafio foi conduzido a partir de Boston), especializada em proteger marcas na internet contra sites falsos, perfis fraudulentos, vazamentos de dados e outras ameaças digitais.

O desafio, realizado em **maio de 2025**, foi **concluído com sucesso**: o script extrai uma imagem embutida em Base64 dentro de uma página web da plataforma de avaliação, envia a imagem a um modelo de inteligência artificial de visão para gerar uma descrição detalhada e submete a resposta de volta à plataforma pela API oficial do desafio, recebendo a confirmação `[✅] Resposta submetida com sucesso!`.

## Como funciona em resumo

1. **Extrair** — requisição HTTP à página do desafio e parse do HTML com BeautifulSoup para localizar a imagem, que não era um arquivo comum: estava embutida no HTML como texto em Base64 (`data:image/jpeg;base64,...`), sem URL própria. O script valida o formato, remove o prefixo e decodifica o conteúdo para bytes.
2. **Descrever** — a imagem é recodificada em Base64 e enviada ao modelo de visão **microsoft-florence-2-large** em um payload multimodal no formato `chat/completions` (bloco `image_url` + bloco `text` com a instrução `<DETAILED_CAPTION>`), com autenticação Bearer.
3. **Submeter** — o JSON retornado pelo modelo é postado no endpoint de submissão da plataforma, com o mesmo token, e o resultado é confirmado pelo status HTTP e pelos logs de cada etapa (`[INFO]` / `[ERRO]`).

## Estado atual do repositório

Este repositório (**`axur_desafio_scraping`** — [github.com/tsmarcio/axur_desafio_scraping](https://github.com/tsmarcio/axur_desafio_scraping)) é a vitrine pública do desafio, organizada para recrutadores e para estudo:

| Arquivo/pasta | O que é |
|---|---|
| `README.md` | Apresentação completa: a empresa, o desafio, o esforço passo a passo e o resultado |
| `main.py` | O script completo do desafio (scraping → IA → submissão), com token lido de variável de ambiente |
| `image.jpeg` | Imagem real extraída pelo scraping durante o desafio |
| `imagens/` | Prints oficiais do site axur.com/pt-br (`tela-axur-oficial-1/2/3.png`), capa, tela ilustrativa da plataforma do desafio, diagrama de fluxo e terminal de sucesso (SVG) |
| `requirements.txt` | Dependências (`requests`, `beautifulsoup4`) |
| `docs/boas-praticas/` | Esta documentação de boas práticas (9 documentos) |

As telas `tela-axur-oficial-1.png`, `tela-axur-oficial-2.png` e `tela-axur-oficial-3.png` em `imagens/` são **prints reais do site oficial [axur.com/pt-br](https://www.axur.com/pt-br/)**, embutidos no README com legenda. Só a tela da plataforma do desafio (`tela-desafio.svg`) continua sendo uma **recriação ilustrativa** feita para a vitrine, rotulada como tal. A imagem real extraída durante o desafio é a `image.jpeg`.

É um exercício de avaliação pontual, já concluído — não é um sistema em produção nem um serviço em operação contínua.

## Documentos desta pasta

- [Requisitos](01-Requisitos.md)
- [Arquitetura](02-Arquitetura.md)
- [Instalação e configuração](03-Instalacao-e-Configuracao.md)
- [Manual do usuário](04-Manual-do-Usuario.md)
- [Testes e qualidade](05-Testes-e-Qualidade.md)
- [Segurança e privacidade](06-Seguranca-e-Privacidade.md)
- [Changelog](07-Changelog.md)
- [Operação e suporte](08-Operacao-e-Suporte.md)

Cada documento é completo e independente: pode ser lido sozinho, sem depender dos outros.
