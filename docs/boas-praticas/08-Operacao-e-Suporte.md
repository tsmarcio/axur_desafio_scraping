# Desafio Axur — Scraping e análise de imagem com IA — Operação e suporte

## Natureza do projeto

Este repositório registra um **desafio de avaliação técnica já concluído com sucesso** (maio de 2025). Não há operação contínua, usuários atendidos, agendamento nem serviço no ar: nada aqui roda sozinho, e nenhuma manutenção periódica é necessária para manter o registro válido.

O papel atual do repositório é o de **vitrine e registro de estudo**: mostrar, para recrutadores e para consulta futura, o problema, o esforço de solução, as competências demonstradas e a evidência do resultado (logs, imagem real extraída e documentação).

## O que pode parar de funcionar — e por quê

- **Token expirado:** o token do desafio original já expirou há tempos, segundo o autor. Sem um novo acesso emitido pela avaliadora, o fluxo completo não roda — e isso é o comportamento esperado, não um defeito.
- **Plataforma do desafio:** a página pessoal e os endpoints pertencem à avaliadora e podem sair do ar ou mudar de formato a qualquer momento.
- **Modelo e API:** o modelo microsoft-florence-2-large é acessado pela API da plataforma; mudanças de modelo, de payload ou de autenticação exigiriam ajuste do script.

Nesses casos, o script falha com mensagens claras por etapa (`[ERRO]` com status e causa), sem travar e sem submeter nada pela metade.

## Se for reutilizar ou adaptar

1. Obter novo token e nova URL junto à avaliadora (ou adaptar os endpoints ao novo contexto).
2. Configurar tudo por variável de ambiente (`AXUR_TOKEN`, `AXUR_SCRAPE_URL`), nunca no código.
3. Revisar os termos de uso do site que será acessado antes de qualquer scraping.
4. Conferir o formato atual da página (a imagem pode não estar mais em Base64 embutido) e ajustar `get_image_bytes()` se necessário.
5. Rodar as verificações manuais descritas em [Testes e qualidade](05-Testes-e-Qualidade.md) antes de considerar a adaptação pronta.

## Suporte

Não há canal de suporte para este exercício. Dúvidas sobre o desafio, o código ou a documentação podem ser dirigidas ao autor pelos canais públicos indicados no README do repositório e no portfólio nele referenciado. Nenhum dado pessoal além do já público no perfil do autor consta desta documentação.
