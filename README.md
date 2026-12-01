# Painel de votos · Fortaleza

Painel com os votos em Fortaleza dos vereadores eleitos deputados em 2026, dos suplentes que assumiram (ou vão assumir) na Câmara Municipal e de deputados acompanhados. Mostra a eleição de vereador de 2024 e a de deputado de 2026, da cidade inteira à seção eleitoral, com uma aba por candidato e outra de comparativo.

**Acesso restrito.** O `index.html` abre numa tela de login. O conteúdo do painel está criptografado (AES-256, chave derivada da senha com PBKDF2-SHA256) e só é decifrado no navegador de quem entra com e-mail e senha autorizados. Os acessos são os mesmos do painel do Ceará.

Endereço: https://mongeazul.github.io/painel-votos-fortaleza/

## Atualização

O modelo, os dados e a lista de acessos ficam fora deste repositório, no computador do responsável. Para publicar uma versão nova:

1. Rode `.\fortaleza\build.ps1` na pasta do projeto. Ele gera um novo `fortaleza\github\index.html` já criptografado.
2. Aqui no GitHub, clique em **Add file › Upload files**, envie o `index.html` e clique em **Commit changes**.
3. O GitHub Pages atualiza em 1 a 2 minutos. Cada versão nova pede login de novo a todos.
