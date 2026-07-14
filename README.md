# MNS — Miserável Nerd Statistics

**Every Frame Matters.**

Site oficial da versão pública beta do MNS.

## Publicar no GitHub Pages

1. Crie um repositório público no GitHub.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Abra **Settings > Pages**.
4. Em **Build and deployment**, selecione:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
5. Clique em **Save**.

O endereço ficará parecido com:

`https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`

## Ajustes obrigatórios

No arquivo `index.html`, procure por:

`https://github.com/SEU-USUARIO/SEU-REPOSITORIO/releases/latest`

Troque pelo endereço real da página de Releases do MNS.

Também confirme a versão exibida na seção de download.

## Arquivos

- `index.html`: página principal.
- `assets/style.css`: identidade visual e responsividade.
- `assets/script.js`: ano automático no rodapé.
- `.nojekyll`: evita processamento desnecessário do GitHub Pages.

## Próximos itens recomendados

- Inserir screenshots reais do MNS.
- Criar uma Release com o instalador.
- Adicionar política de privacidade e licença.
- Configurar domínio próprio futuramente.
