# Cerâmicas Amanda Maneiro: site e painel de administração

O site é uma página estática hospedada de graça no **GitHub Pages**.
Ele lê as peças de `dados/pecas.json` e os dados da loja de `dados/loja.json`.
Esses arquivos são editados pelo painel **Pages CMS** (https://app.pagescms.org).
Toda alteração salva no painel atualiza o site sozinha, em cerca de 1 a 2 minutos.

## Quem pode editar o site

- Só quem tem acesso ao repositório no GitHub (a dona da conta) ou foi convidado no Pages CMS.
- Quem abre o site público só consegue ver e comprar. Copiar o link ou colar em outro Claude
  não dá acesso a editar: no máximo a pessoa faz uma cópia própria, que não muda o site da loja.
- Não compartilhe a senha do GitHub. Para dar acesso a alguém, use o convite por e-mail do painel.

## Configuração inicial (uma vez só)

1. Crie uma conta gratuita em https://github.com (pode ser no e-mail da loja).
2. Crie um repositório **público** chamado `ceramicas-amanda-maneiro` (botão "New repository").
   Deixe-o vazio, sem README.
3. Envie esta pasta para o repositório (o Claude pode fazer isso por você com `git push`).
4. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   escolha `main` e a pasta `/ (root)` e salve. Em 1 ou 2 minutos o site estará em
   `https://SEU-USUARIO.github.io/ceramicas-amanda-maneiro/`.
5. Abra https://app.pagescms.org, clique em **Sign in with GitHub** e instale o app do Pages CMS
   no repositório `ceramicas-amanda-maneiro`.
6. Para a Amanda usar o painel sem conta no GitHub: no painel, abra o projeto, vá em
   **Collaborators → Invite collaborator** e digite o e-mail dela. Ela entra sempre com esse e-mail.

## Uso no dia a dia (Amanda)

Entre em https://app.pagescms.org e abra o projeto da loja.

- **Adicionar uma peça:** em **Peças**, clique em **Add an entry**, preencha nome, foto,
  estilo e preço e clique em **Save**.
- **Marcar como vendida:** abra a peça, marque **Vendida** e salve. Ela sai do catálogo e aparece
  em "Já encontraram um lar", com o botão "Encomendar parecida".
- **Mudar preço, nome ou foto:** abra a peça, altere e salve.
- **Peça de Natal:** marque **Aparece na coleção de Natal**.
- **Remover de vez:** apague a entrada da lista e salve.
- **Aviso no topo** (por exemplo, "Encomendas de Natal até 18/12"), **WhatsApp** e **Instagram**:
  ficam em **Dados da loja**.

Dicas para as fotos: fotos quadradas ficam melhores e arquivos leves (até cerca de 1 MB)
carregam mais rápido. No WhatsApp ou no celular, exporte a foto em tamanho "médio".

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O site (visual, carrinho e envio pelo WhatsApp) |
| `dados/pecas.json` | Lista de peças, editada pelo painel |
| `dados/loja.json` | WhatsApp, Instagram, aviso e Natal, editados pelo painel |
| `fotos/` | Fotos das peças |
| `.pages.yml` | Configuração do painel Pages CMS |

As três fotos grandes do topo do site (`fotos/p131.jpg`, `fotos/p000.jpg`, `fotos/p049.jpg`)
são fixas. Não apague esses arquivos.
