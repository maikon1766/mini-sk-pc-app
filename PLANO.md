# Plano do projeto: mini-sk-pc

_Gerado pelo Mini SK em 26/12/2026, 21:23:44_

## Resumo

- Arquivos: **227** (9.0 MB)
- Tipo: projeto Node com 1 package.json
- Arquivos por tipo: JavaScript 123, PNG 45, HTML 35, SVG 6, Markdown 5, JSON 4, ICO 3, YAML 1, Git 1, CSS 1, Python 1, Texto 1, NSH 1
- Dependências diferentes: **4** (2 obrigatórias, 2 só para montar)
- Restos da Replit: **3 arquivo(s)**

## 📦 mini-sk-pc — `package.json`

- Arquivo principal: `electron/main.cjs`

**Comandos (scripts):**

| Comando | O que faz | Executa |
|---|---|---|
| `programa` | — | `electron .` |
| `exe` | — | `electron-builder --win nsis portable --x64 --publish never` |

**Dependências (o app precisa) — 2:**

| Pacote | Versão | Pra que serve | Tipo |
|---|---|---|---|
| `ws` | ^8.18.0 | Conexão em tempo real (WebSocket) | 🗄 Servidor |
| `msedge-tts` | >=1.3.4 | (sem descrição — toque no nome para ver no npm) | ❔ |

**Dependências de montagem (dev) — 2:**

| Pacote | Versão | Pra que serve | Tipo |
|---|---|---|---|
| `electron` | 33.2.1 | Executável de computador (janela própria) | 💻 EXE |
| `electron-builder` | 25.1.8 | Gera o .exe do Electron | 💻 EXE |

## ⛔ Restos da Replit (tirar ou trocar)

- app/js/96c-preparar.js — 2 menção(ões)
- app/js/97-analise.js — 6 menção(ões)
- app/js/lib/plano-core.js — 2 menção(ões)

## Arquivos importantes (6) — mandar estes para a IA

- `.github/workflows/programa-exe.yml`
- `app/manifest.json`
- `electron/main.cjs`
- `electron/preload.cjs`
- `manifest.json`
- `package.json`

## Estrutura completa (227 arquivos)

```
├── .github/
│   └── workflows/
│       └── programa-exe.yml
├── .sk/
│   └── hub.json
├── app/
│   ├── css/
│   │   └── app.css
│   ├── ferramentas/
│   │   ├── cloud/
│   │   │   ├── analisador-v2.html
│   │   │   ├── analisador.html
│   │   │   ├── caca-sql.html
│   │   │   ├── cofre-config.html
│   │   │   ├── colecionador-codigo.html
│   │   │   ├── comandos-termux.html
│   │   │   ├── conversor-imagem.html
│   │   │   ├── desmontador-backup.html
│   │   │   ├── destravar-html.html
│   │   │   ├── detector-api.html
│   │   │   ├── divisor-html.html
│   │   │   ├── juntador-plus.html
│   │   │   ├── juntador.html
│   │   │   ├── leitor-universal.html
│   │   │   ├── monica-guia.html
│   │   │   ├── monica-passo.html
│   │   │   ├── monta-projeto.html
│   │   │   ├── montador-modulos.html
│   │   │   ├── oficina-processo.html
│   │   │   ├── procurar-substituir.html
│   │   │   ├── raio-x-pasta.html
│   │   │   ├── receitas-prontas.html
│   │   │   ├── sem-chiclete.html
│   │   │   └── tsx-para-html.html
│   │   ├── icons/
│   │   │   ├── apple-touch-icon.png
│   │   │   ├── icon-128.png
│   │   │   ├── icon-144.png
│   │   │   ├── icon-152.png
│   │   │   ├── icon-16.png
│   │   │   ├── icon-180.png
│   │   │   ├── icon-192.png
│   │   │   ├── icon-32.png
│   │   │   ├── icon-384.png
│   │   │   ├── icon-48.png
│   │   │   ├── icon-512.png
│   │   │   ├── icon-72.png
│   │   │   ├── icon-96.png
│   │   │   ├── icon.svg
│   │   │   ├── maskable-192.png
│   │   │   ├── maskable-512.png
│   │   │   └── maskable.svg
│   │   ├── banco-neon.html
│   │   ├── dissecador.html
│   │   ├── dividir-juntar.html
│   │   ├── favicon.ico
│   │   ├── laboratorio-visual.html
│   │   ├── mapeador.html
│   │   ├── meu-projeto.html
│   │   ├── montar.py
│   │   ├── passo-a-passo-neon.html
│   │   └── um-por-um.html
│   ├── icons/
│   │   ├── apple-touch-icon.png
│   │   ├── icon-128.png
│   │   ├── icon-144.png
│   │   ├── icon-152.png
│   │   ├── icon-16.png
│   │   ├── icon-180.png
│   │   ├── icon-192.png
│   │   ├── icon-32.png
│   │   ├── icon-384.png
│   │   ├── icon-48.png
│   │   ├── icon-512.png
│   │   ├── icon-72.png
│   │   ├── icon-96.png
│   │   ├── icon.svg
│   │   ├── maskable-192.png
│   │   ├── maskable-512.png
│   │   └── maskable.svg
│   ├── js/
│   │   ├── lib/
│   │   │   ├── lab/
│   │   │   │   ├── 30-analise.js
│   │   │   │   └── 50-comparar.js
│   │   │   ├── picotador/
│   │   │   │   ├── 00-base.js
│   │   │   │   ├── 10-ler.js
│   │   │   │   ├── 20-projetos.js
│   │   │   │   └── 30-mensagens.js
│   │   │   ├── suas/
│   │   │   │   ├── comparador.js
│   │   │   │   ├── corretor.js
│   │   │   │   ├── faxina.js
│   │   │   │   ├── laboratorio.js
│   │   │   │   ├── lista.js
│   │   │   │   └── organizador.js
│   │   │   ├── acorn.min.js
│   │   │   ├── banco-kit.js
│   │   │   ├── cofre-arquivo.js
│   │   │   ├── expo-core.js
│   │   │   ├── ferr-embutidas.js
│   │   │   ├── guia-maikon.js
│   │   │   ├── jszip.min.js
│   │   │   ├── junto-app-src.js
│   │   │   ├── nacl-fast.min.js
│   │   │   ├── nome-por-dentro.js
│   │   │   ├── oficina-motor.js
│   │   │   ├── plano-core.js
│   │   │   ├── ponte-termux.cjs.txt
│   │   │   ├── receita-core.js
│   │   │   ├── receitas-guardar.js
│   │   │   ├── receitas-leitor.js
│   │   │   ├── receitas-prontas.js
│   │   │   ├── saldo-comum.js
│   │   │   ├── selar.js
│   │   │   ├── sk-backup.js
│   │   │   ├── sk-banco-src.js
│   │   │   ├── sk-banco.js
│   │   │   ├── tabelas-apps-sql.js
│   │   │   └── voz-conversa.js
│   │   ├── 00-core.js
│   │   ├── 00c-ferr-dentro.js
│   │   ├── 04-conta.js
│   │   ├── 10-fs.js
│   │   ├── 20-zip.js
│   │   ├── 30-highlight.js
│   │   ├── 40-editor.js
│   │   ├── 50-tree.js
│   │   ├── 60-preview.js
│   │   ├── 61-tsx.js
│   │   ├── 70-search.js
│   │   ├── 80-ai.js
│   │   ├── 80b-web.js
│   │   ├── 81-gasto.js
│   │   ├── 81b-pronto.js
│   │   ├── 81c-saldo-voz.js
│   │   ├── 83-voz.js
│   │   ├── 84-ponte.js
│   │   ├── 85-checkpoints.js
│   │   ├── 86-terminal.js
│   │   ├── 86b-node.js
│   │   ├── 86c-termux.js
│   │   ├── 86d-kits.js
│   │   ├── 86e-atalhos.js
│   │   ├── 86f-pasta-viva.js
│   │   ├── 86g-largura.js
│   │   ├── 86g-saude-pc.js
│   │   ├── 86h-navegador.js
│   │   ├── 86h-node-extra.js
│   │   ├── 86i-comandos-cb.js
│   │   ├── 86i-node-rodar.js
│   │   ├── 87-banco.js
│   │   ├── 87-links.js
│   │   ├── 87b-esquema.js
│   │   ├── 87c-ferramentas.js
│   │   ├── 87d-ferr-projeto.js
│   │   ├── 87e-ligar.js
│   │   ├── 87f-cofre-gh.js
│   │   ├── 88-inventario.js
│   │   ├── 89-config.js
│   │   ├── 89b-cacador.js
│   │   ├── 90-github.js
│   │   ├── 91-acoes.js
│   │   ├── 91b-publicar.js
│   │   ├── 91c-projetos-gh.js
│   │   ├── 92-playground.js
│   │   ├── 92c-importar.js
│   │   ├── 93-conversa.js
│   │   ├── 94-fatiador.js
│   │   ├── 95-pwa.js
│   │   ├── 96-apk.js
│   │   ├── 96b-eas.js
│   │   ├── 96c-preparar.js
│   │   ├── 96d-exe-minisk.js
│   │   ├── 96e-exe-python.js
│   │   ├── 97-analise.js
│   │   ├── 97b-cacabug.js
│   │   ├── 97c-modularizar.js
│   │   ├── 97d-faxina.js
│   │   ├── 97f-faxina-pc.js
│   │   ├── 98-api.js
│   │   ├── 98b-rotas.js
│   │   ├── 98c-montar.js
│   │   ├── 98d-montar-painel.js
│   │   ├── 98e-tocar-mudar.js
│   │   ├── 98f-simular.js
│   │   ├── 98g-tudo.js
│   │   ├── 98h-suas.js
│   │   ├── 98i-oficina.js
│   │   ├── 98j-banco-playground.js
│   │   ├── 98k-versao-pronta.js
│   │   ├── 98l-juntar.js
│   │   ├── 99-app.js
│   │   ├── 99b-ia-flutuante.js
│   │   ├── 99c-criar-com-ia.js
│   │   └── tema.js
│   ├── lib/
│   │   └── jszip.min.js
│   ├── favicon.ico
│   ├── index.html
│   ├── LEIA-ME.md
│   ├── manifest.json
│   ├── README.md
│   ├── service-worker.js
│   └── sw.js
├── electron/
│   ├── faxina.cjs
│   ├── instalar.nsh
│   ├── main.cjs
│   ├── navegador.html
│   ├── ponte.cjs
│   ├── preload-nav.cjs
│   ├── preload.cjs
│   ├── saude.cjs
│   ├── terminal.cjs
│   └── voz.cjs
├── icons/
│   ├── apple-touch-icon.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-16.png
│   ├── icon-180.png
│   ├── icon-192.png
│   ├── icon-32.png
│   ├── icon-384.png
│   ├── icon-48.png
│   ├── icon-512.png
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon.svg
│   ├── maskable-192.png
│   ├── maskable-512.png
│   └── maskable.svg
├── .gitignore
├── favicon.ico
├── index.html
├── LEIA-ME.md
├── manifest.json
├── package.json
├── PLANO.md
├── RECEITA.md
└── service-worker.js
```
