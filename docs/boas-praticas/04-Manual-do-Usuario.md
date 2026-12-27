# Desafio Axur — Scraping e análise de imagem com IA — Manual do usuário

## Para quem é este manual

Para quem quer executar o script do desafio ou entender, pela saída no terminal, o que ele faz em cada etapa. A instalação e a configuração das variáveis de ambiente estão em [Instalação e configuração](03-Instalacao-e-Configuracao.md).

## Como executar

Com o ambiente virtual ativo, as dependências instaladas e as variáveis `AXUR_TOKEN` e `AXUR_SCRAPE_URL` definidas:

```bash
python main.py
```

Não há menus nem perguntas durante a execução: o script roda de ponta a ponta e conta o que está fazendo pelos logs.

## O que aparece no terminal

Execução completa e bem-sucedida (as mesmas mensagens reais do `main.py`, também recriadas em `imagens/terminal-sucesso.svg` no README):

```
--- Iniciando o desafio de avaliação técnica ---
[INFO] Fazendo scraping da página...
[INFO] URL da imagem encontrada (base64): data:image/jpeg;base64,/9j/4AAQ...
[INFO] Imagem extraída com sucesso.
[INFO] Enviando imagem ao modelo de IA...
[INFO] Resposta do modelo recebida.
[INFO] Submetendo a resposta...
[✅] Resposta submetida com sucesso!
👉 Pressione F5 na plataforma para visualizar.
--- Fim da execução do script ---
```

Foi exatamente esse o desfecho do desafio original, em maio de 2025: **concluído com sucesso**, com a confirmação da própria plataforma após atualizar a página (F5).

## Lendo os logs

- `[INFO]` — progresso normal: cada linha marca o início ou a conclusão de uma etapa (scraping, extração, inferência, submissão).
- `[ERRO]` — a etapa indicada falhou; a mensagem diz o motivo (status HTTP, tag de imagem não encontrada, formato inesperado ou resposta da API).
- `[FALHA CRÍTICA]` — o fluxo foi interrompido; confira a mensagem `[ERRO]` logo acima e se o `AXUR_TOKEN` está definido e válido.

## Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `[ERRO] Defina a variável de ambiente AXUR_TOKEN...` | Token não configurado | Definir `AXUR_TOKEN` conforme a instalação |
| `[ERRO] Falha ao acessar página: 404` (ou outro status) | URL do desafio errada ou expirada | Conferir `AXUR_SCRAPE_URL` com o endereço pessoal emitido pela avaliadora |
| `[ERRO] Tag <img> não encontrada...` | A página mudou de formato | Inspecionar o HTML atual da página e ajustar a busca da imagem |
| `[ERRO] Formato de imagem inesperado...` | A imagem não veio em Base64 JPEG embutido | Verificar o novo formato do `src` e adaptar a decodificação |
| Erro na chamada da API com status e corpo exibidos | Token inválido/expirado ou plataforma indisponível | Conferir o token; se expirado, é preciso novo acesso da avaliadora |
