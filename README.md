# Bobaloka Acessórios

Site institucional da Bobaloka Acessórios.

- `/` — página principal com os links da marca (conteúdo em `data/links.json`)
- `/links` — redireciona para `/`
- `/links/catalogos` — catálogos Livre e Viva (conteúdo em `data/catalogos.json`)
- `/links/admin` — painel para editar `/links` e `/links/catalogos` (login GitHub, só colaboradores)

## Como ver

```bash
python3 -m http.server 8765
```

- Home (links): [http://127.0.0.1:8765/](http://127.0.0.1:8765/)
- Links: [http://127.0.0.1:8765/links](http://127.0.0.1:8765/links) (redireciona para a home)
- Catálogos: [http://127.0.0.1:8765/links/catalogos](http://127.0.0.1:8765/links/catalogos)
- Admin: [http://127.0.0.1:8765/links/admin](http://127.0.0.1:8765/links/admin)

## Painel admin

O admin grava `data/links.json` no repositório `bobalokaacessorios/site`.

1. Crie um GitHub OAuth App na organização
2. Publique o Worker em `oauth-worker/` (veja o README dessa pasta)
3. Preencha `clientId` e `oauthBaseUrl` em `links/admin/config.js`

Ícones e imagens usam URL (do próprio site ou externa).

## Estrutura

```
index.html              Página principal (links da marca)
links/index.html        Redireciona /links para /
links/catalogos/        Catálogos da marca
links/admin/            Painel de edição
data/links.json         Conteúdo editável de /links
data/catalogos.json     Conteúdo editável de /links/catalogos
oauth-worker/           Proxy OAuth do GitHub
css/                    Estilos
js/                     Scripts
assets/                 Logo, foto da loja, ícones e linhas
```
