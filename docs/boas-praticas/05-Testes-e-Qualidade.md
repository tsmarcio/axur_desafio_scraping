# Desafio Axur — Scraping e análise de imagem com IA — Testes e qualidade

## A prova principal: o desafio real

A verificação mais importante deste projeto aconteceu no próprio desafio, em maio de 2025: o script rodou de ponta a ponta contra a plataforma real da avaliadora — extraiu a imagem em Base64 da página, obteve a descrição do modelo de visão e submeteu a resposta, recebendo a confirmação `[✅] Resposta submetida com sucesso!`. **Desafio concluído com sucesso**, segundo o autor e registrado no README do repositório.

A imagem real extraída na ocasião (`image.jpeg`, um trem descarrilando) permanece no repositório como evidência do que o scraping recuperou de dentro do HTML.

## Verificações feitas na vitrine atual

Na reorganização do repositório como vitrine pública (dezembro de 2026), foram conferidos:

- **Sintaxe do código:** `python -m py_compile main.py` compila sem erro, após a sanitização do script (token via variável de ambiente, URL via ambiente e timeouts explícitos).
- **Renderização:** o README publicado no GitHub foi conferido no ar, com a capa, as telas ilustrativas, o diagrama de fluxo, o terminal de sucesso e a imagem real carregando sem corte.
- **Consistência da documentação:** os textos descrevem somente o comportamento real do código — funções, logs, variáveis de ambiente e mensagens de erro foram conferidos contra o `main.py` atual.
- **Ausência de segredos:** nenhum token, chave ou senha consta do código, do README ou destes documentos (ver [Segurança e privacidade](06-Seguranca-e-Privacidade.md)).

## Testes automatizados

Não há suíte de testes automatizados neste repositório — foi uma entrega de avaliação pontual, e o fluxo completo depende de token válido e da plataforma da avaliadora, cujo acesso original já expirou. Isso está declarado em vez de disfarçado: nenhum teste é descrito como existente sem existir.

## Como verificar manualmente

1. **Instalação:** criar o ambiente virtual e rodar `pip install -r requirements.txt` sem erros.
2. **Sintaxe:** `python -m py_compile main.py` sem saída de erro.
3. **Sem token:** executar `python main.py` sem `AXUR_TOKEN` definido — o script deve parar imediatamente com a mensagem de erro de configuração, sem chamadas de rede.
4. **Fluxo completo** (somente com acesso válido emitido pela avaliadora): definir `AXUR_TOKEN` e `AXUR_SCRAPE_URL`, executar e conferir os logs `[INFO]` de cada etapa até a mensagem de sucesso, como no [Manual do usuário](04-Manual-do-Usuario.md).
5. **Caminhos de erro:** com URL inválida, conferir a mensagem de falha de acesso; com token inválido, conferir o erro da API com status e corpo exibidos.

## Critério de qualidade adotado

Cada etapa valida a própria entrada e anuncia o próprio resultado: nenhuma falha é silenciosa, nenhum sucesso é presumido sem a confirmação da plataforma, e a documentação só afirma o que foi efetivamente conferido.
