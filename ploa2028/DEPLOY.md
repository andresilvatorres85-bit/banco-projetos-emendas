# DEPLOY.md — Publicação da edição PLOA 2028

O app do PLOA 2027 continua publicado pelo workflow da raiz deste repositório
e **não é afetado** por esta pasta. Para colocar a edição 2028 no ar há dois
caminhos; o **A** é o recomendado.

## A. Repositório próprio (recomendado)

A pasta `ploa2028/` já tem a estrutura de um repositório completo.

1. Crie um repositório público novo, por exemplo
   `banco-projetos-emendas-2028` (sem README).
2. Envie **o conteúdo** da pasta `ploa2028/` para a raiz dele (incluindo a
   pasta oculta `.github/`):

   ```bash
   cp -r ploa2028 /tmp/emendas-2028 && cd /tmp/emendas-2028
   git init && git add . && git commit -m "Banco de Projetos — PLOA 2028"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/banco-projetos-emendas-2028.git
   git push -u origin main
   ```

3. Em **Settings → Pages → Source**, escolha **GitHub Actions**.
4. Em **Actions → "Build e Deploy (GitHub Pages) — PLOA 2028" → Run workflow**,
   rode o primeiro build. O site fica em
   `https://SEU-USUARIO.github.io/banco-projetos-emendas-2028/`.

O workflow roda diariamente às 06:00 (Brasília), igual ao de 2027, e aceita o
disparo remoto `repository_dispatch: cartilhas-atualizadas` (ver o `DEPLOY.md`
da raiz, seção 5 — troque o nome do repositório na URL).

## B. Subpasta do site atual (`/ploa2028/`)

Se preferir um único endereço, o workflow da raiz pode gerar as duas edições
no mesmo artefato do Pages. Antes do passo "Upload do artefato do Pages" do
`.github/workflows/build-deploy.yml` **da raiz**, acrescente:

```yaml
      - name: Rodar ETL da edição PLOA 2028
        run: |
          python ploa2028/etl/build.py --local-dir /tmp/cartilhas
          rm -rf site/ploa2028 && cp -r ploa2028/site site/ploa2028
```

O app 2028 passa a ficar em `https://SEU-USUARIO.github.io/banco-projetos-emendas/ploa2028/`
(o manifesto usa caminhos relativos, então o PWA instala separado do de 2027).
Nesse modo, se o repositório de dados de 2028 for outro, clone-o em outra
pasta e passe-a em `--local-dir`.

## Antes de publicar como edição oficial

- Atualize `etl/config/app.json`: `repo_dados` (e `REPO_DADOS` no workflow)
  para o repositório das cartilhas do PLOA 2028, e esvazie `aviso_edicao`.
- Revise `etl/config/orgao_gestor.json` e `etl/config/c_mil_a.json` caso as
  ações orçamentárias ou a articulação dos Comandos Militares de Área mudem.
- Confira no log do build o `build_report.json` (ações não mapeadas e avisos).
