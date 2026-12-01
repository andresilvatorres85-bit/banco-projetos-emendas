# Banco de Projetos — Emendas Parlamentares ao PLOA 2028

Nova edição do aplicativo **Banco de Projetos de Emendas Parlamentares do
Exército Brasileiro**, preparada para o ciclo de emendas ao **PLOA 2028**.

Esta pasta é **independente** do app do PLOA 2027 (raiz do repositório), que
continua no ar sem alterações. Ela repete a mesma estrutura de um repositório
completo — `etl/`, `site/`, `.github/workflows/` — para que possa ser publicada
sozinha (ver [`DEPLOY.md`](DEPLOY.md)).

## O que muda em relação ao app de 2027

**Mantido (mesma estrutura e funcionamento):**

- ETL idêntico: lista os PDFs das cartilhas, extrai 1 projeto por página,
  classifica C Mil A e Órgão Gestor pelas mesmas tabelas editáveis
  (`etl/config/*.json`) e gera os PDFs e as pré-visualizações de página única.
- Mesmo formato de dados (`site/data/projects.json`), os mesmos 6 filtros
  facetados (OM → Cidade → Estado → Ação → C Mil A → Órgão Gestor), a mesma
  ordenação, filtros refletidos na URL, link direto para o projeto
  (`#projeto=<id>`), visor interno do PDF, download no modo app instalado,
  modo embutido (`?embed=1`) e selo "⚠ a confirmar".

**Novo layout e design:**

- Identidade visual própria: base clara "papel", verde-floresta institucional
  e as cores do brasão (verde, amarelo-ouro e azul) como acentos; tema escuro
  automático conforme o sistema do usuário.
- Cabeçalho com selo **PLOA 2028** e faixa de aviso de edição configurável.
- **Painel de indicadores** que acompanha os filtros: nº de projetos, valor
  total, custeio (GND3) e investimento (GND4).
- **Filtros em coluna lateral fixa** no computador e em **folha inferior**
  (bottom sheet) no celular; filtros ativos aparecem como *chips* removíveis.
- Cartões redesenhados com barra proporcional custeio × investimento.
- Detalhe do projeto em **gaveta lateral** (tela cheia no celular), com o
  valor em destaque e a divisão GND3/GND4.
- Ícones novos do app (PWA "Emendas EB 2028"), instalável separadamente do
  app de 2027.

## Parâmetros da edição

`etl/config/app.json`:

| Campo | Uso |
|---|---|
| `exercicio` | Ano do PLOA exibido no selo e no rodapé (gravado no `projects.json`). |
| `repo_dados` | Repositório (dono/nome) com as cartilhas em PDF. |
| `aviso_edicao` | Texto da faixa de aviso no topo; `""` oculta a faixa. |

> Enquanto as cartilhas do PLOA 2028 não forem publicadas, `repo_dados`
> aponta para o repositório atual (`andresilvatorres85-bit/cartilhas`) e a
> faixa de aviso informa que os projetos exibidos são a base de referência.
> Quando houver um repositório próprio para 2028, troque `repo_dados` aqui e
> `REPO_DADOS` em `.github/workflows/build-deploy.yml`.

## Estrutura

```
ploa2028/
├── etl/
│   ├── build.py                 # mesmo pipeline do app 2027 (+ leitura de app.json)
│   ├── requirements.txt
│   └── config/
│       ├── app.json             # exercício, repositório de dados, aviso de edição
│       ├── orgao_gestor.json    # tabela Ação → Órgão Gestor (editável)
│       └── c_mil_a.json         # tabela UF → C Mil A + regra de MG (editável)
├── site/
│   ├── index.html               # aplicativo (HTML+CSS+JS em arquivo único) — novo layout
│   ├── manifest.webmanifest     # PWA "Emendas EB 2028"
│   ├── icon-*.png               # ícones da edição 2028
│   ├── assets/brasao.png
│   ├── data/                    # gerado pelo ETL
│   ├── pdfs/ e previews/        # gerados pelo ETL
├── .github/workflows/build-deploy.yml   # ativo quando a pasta vira um repositório próprio
├── DEPLOY.md
└── README.md
```

## Desenvolvimento local

```bash
cd ploa2028
pip install -r etl/requirements.txt   # requer também poppler-utils (pdftotext/pdftoppm)
python3 etl/build.py                  # ou --local-dir <pasta-com-pdfs>
cd site && python3 -m http.server 8000
```
