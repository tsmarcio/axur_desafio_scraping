# Desafio Axur — Scraping e análise de imagem com IA — Requisitos

## Contexto

Desafio de avaliação técnica da Axur (empresa global de cibersegurança externa, com operação nos Estados Unidos), realizado em maio de 2025 em plataforma própria de avaliação (`intern.aiaxuropenings.com`), com prazo e regras definidos pela avaliadora. **Resultado: concluído com sucesso**, com a resposta aceita pela API de submissão da plataforma.

## O que o desafio pedia

Automatizar, sem intervenção manual, o caminho completo entre a página do desafio e a plataforma de avaliação:

1. **Extrair a imagem** apresentada na página do desafio, por web scraping.
2. **Descrever a imagem** usando um modelo de IA de visão, gerando uma legenda detalhada da cena.
3. **Submeter a resposta** gerada de volta à plataforma, pela API oficial do desafio, com autenticação.

## Requisitos funcionais atendidos

- Acessar a página pessoal do desafio e localizar a imagem no HTML.
- Lidar com o formato real da imagem: embutida no HTML como texto em Base64 (`data:image/jpeg;base64,...`), sem URL própria para baixar — exigindo validação do formato, remoção do prefixo e decodificação para bytes.
- Enviar a imagem ao modelo **microsoft-florence-2-large** com a instrução `<DETAILED_CAPTION>`, em payload multimodal (imagem + texto) no formato `chat/completions`.
- Autenticar as chamadas de inferência e de submissão com token Bearer fornecido pela avaliadora.
- Submeter o JSON retornado pelo modelo ao endpoint de submissão e confirmar o aceite.
- Mostrar progresso e erros no console, etapa por etapa, para acompanhar exatamente o que aconteceu em cada fase.

## Requisitos não funcionais

- **Robustez:** validação em cada ponto de falha (página fora do ar, tag de imagem ausente, formato inesperado, erro da API) com mensagens claras, em vez de falha silenciosa.
- **Diagnóstico:** em erro de API, exibir status HTTP e corpo da resposta, para diagnosticar sem adivinhação.
- **Segurança:** nenhum token, chave ou senha dentro do código ou da documentação; credenciais somente por variável de ambiente (ver [Segurança e privacidade](06-Seguranca-e-Privacidade.md)).
- **Simplicidade:** um único script executável no terminal, com dependências mínimas e declaradas em `requirements.txt`.

## Fora do escopo

- Interface gráfica, serviço contínuo ou agendamento: foi uma entrega de avaliação pontual.
- Treinamento ou hospedagem de modelo próprio: a inferência é feita pela API da plataforma.
- Coleta de qualquer dado além da imagem do próprio desafio, na página indicada pela avaliadora.
