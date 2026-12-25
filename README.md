# Site do Rol

Página de apresentação do **Rol**, programa gratuito de secretaria para igrejas presbiterianas: <https://rol-app.github.io/>

O programa, as versões e a documentação ficam em [brunomaciel-arch/Rol](https://github.com/brunomaciel-arch/Rol).

## Como mudar o site

- **Textos:** `site/index.html`. **Aparência:** `site/estilo.css`. **Imagens:** `site/img/`.
- Cada envio à `main` publica o site em cerca de um minuto (*Actions → Site*).
- Em **Settings → Pages**, o campo **Source** precisa ficar em **GitHub Actions**. No modo *Deploy from a branch*, o GitHub publica este README no lugar do site.
- Os textos entre chaves duplas (`{{VERSAO}}`, `{{URL_INSTALADOR}}`…) são preenchidos na publicação. Não os apague.

## Links de download

Apontam para a versão mais recente do Rol: são regravados uma vez por dia, e a página confere a versão no GitHub ao abrir. Para atualizar na hora, use **Actions → Site → Run workflow**.

O GitHub pausa a atualização diária de repositórios sem nenhuma mudança por 60 dias e avisa por e-mail. Se isso acontecer, reative em **Actions → Site → Enable workflow**.

## Oferta por Pix

A chave está em `site/index.html` e o código QR em `site/img/pix.svg`. Se a chave mudar, troque os dois: o QR leva a chave dentro dele.

## Ver no computador

Com o Node.js 22 ou mais novo: `npm run site` monta a página em `_site/`.

© 2026 Rev. Bruno Maciel. Todos os direitos reservados. Veja [LICENSE](LICENSE).
