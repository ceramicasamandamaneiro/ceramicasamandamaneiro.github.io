# Cerâmicas Amanda Maneiro: site e painel de administração

O site é uma página estática hospedada de graça no **GitHub Pages**.
Ele lê três arquivos de dados, todos editados pelo painel **Pages CMS** (https://app.pagescms.org):

- `dados/pecas.json`: as peças (nome, foto, categoria, preço, medidas, descrição e filtros)
- `dados/loja.json`: WhatsApp, Instagram, aviso do topo e coleção de Natal
- `dados/paginas.json`: textos da capa, Sobre, Entrega, Pagamento, Trocas, Cuidados e Perguntas frequentes

Toda alteração salva no painel atualiza o site sozinha, em cerca de 1 a 2 minutos.

## Quem pode editar o site

- Só quem tem acesso ao repositório no GitHub (a dona da conta) ou foi convidado no Pages CMS.
- Quem abre o site público só consegue ver e comprar. Copiar o link ou colar em outro Claude
  não dá acesso a editar: no máximo a pessoa faz uma cópia própria, que não muda o site da loja.
- Não compartilhe a senha do GitHub. Para dar acesso a alguém, use o convite por e-mail do painel.

## Configuração inicial (uma vez só)

1. Repositório: https://github.com/eduardopmaneiro-dotcom/ceramicas-amanda-maneiro (público).
2. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   escolha `main` e a pasta `/ (root)` e salve. Em 1 ou 2 minutos o site estará em
   https://eduardopmaneiro-dotcom.github.io/ceramicas-amanda-maneiro/
3. Abra https://app.pagescms.org, clique em **Sign in with GitHub** e instale o app do Pages CMS
   no repositório `ceramicas-amanda-maneiro`.
4. Para a Amanda usar o painel sem conta no GitHub: no painel, abra o projeto, vá em
   **Collaborators → Invite collaborator** e digite o e-mail dela. Ela entra sempre com esse e-mail.

## Uso no dia a dia (Amanda)

Entre em https://app.pagescms.org e abra o projeto da loja.

**Peças**
- **Adicionar:** clique em **Add an entry**, preencha nome, foto, categoria, preço e descrição.
  Marque também cores, estampa, acabamento e estilo: são esses campos que alimentam os filtros da loja.
- **Esgotou:** abra a peça e marque **Esgotada**. Ela continua no site com a etiqueta "Esgotado"
  e o botão "Encomendar uma parecida", mas não pode mais ir para o carrinho.
- **Destaque / Novidade:** marque para a peça aparecer na página inicial.
- **Natal:** marque **Faz parte da coleção de Natal**. Para esconder a coleção, desmarque
  **Mostrar a coleção de Natal** em **Dados da loja**.
- **Nota para revisão:** dúvidas a confirmar. Não aparece no site. Apague quando resolver.

**Textos do site** (Sobre, Entrega, Pagamento, Trocas, Cuidados, Perguntas frequentes):
enquanto um texto estiver vazio, a página mostra "informações em atualização" com o link do WhatsApp.
Escreva só o que for confirmado (prazos, formas de pagamento, política de troca, uso em micro-ondas etc.).
Separe os parágrafos com uma linha em branco. Perguntas sem resposta não aparecem.

**Fotos:** fotos quadradas, com a peça centralizada e luz natural, ficam melhores. Arquivos leves
(até cerca de 1 MB) carregam mais rápido; no celular, exporte em tamanho "médio".

## Como a compra funciona

1. O cliente filtra as peças, abre a página de cada uma e adiciona ao carrinho.
2. Em **Finalizar pedido** ele preenche nome e endereço (o CEP completa rua, bairro e cidade).
   Só há envio; não há retirada.
3. O botão **Enviar pedido pelo WhatsApp** abre uma mensagem pronta com as peças, o subtotal e o
   endereço. Frete e pagamento são combinados no atendimento.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O site inteiro (visual, loja, filtros, páginas, carrinho e envio pelo WhatsApp) |
| `dados/*.json` | Conteúdo editado pelo painel |
| `fotos/` | Fotos das peças (as novas, enviadas pelo painel, também vão para cá) |
| `fotos/mini/` | Versões menores das fotos originais, usadas nas listas. Peças novas usam a foto normal. |
| `img/capa.svg` | Ilustração da capa |
| `.pages.yml` | Configuração do painel Pages CMS |
