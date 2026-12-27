# 🆕 Mini SK PC 24/12-D (26/12)
- **O .exe agora sai SOZINHO:** mandou o pacote para o repositório, o GitHub já começa a fazer (antes só fazia se você apertasse "Run workflow" em Actions). Baixe em **Releases**: `Mini-SK-Instalar.exe` (instala, com atalho) ou `Mini-SK-sem-instalar.exe`.
- **🪶 IA econômica** (só as últimas 6 mensagens), **🔁 Um por Um 24/12-T** dentro e as ferramentas abrem zip sem internet.
- O que o pacote precisa para virar .exe já está nele: `package.json` (com o electron e o electron-builder), a pasta `electron/` (terminal, ponte, voz) e o `.github/workflows/programa-exe.yml`. Não precisa instalar nada no PC para o GitHub fazer o .exe.

# Mini SK para PC — 10/11-A

O MESMO Mini SK de sempre (mesmo nome, mesmos projetos, projetos na pasta C:\Mini-SK — fora de Documentos, longe do OneDrive), no formato de PC com **Electron**, sem Python:
- `electron/main.cjs` abre a janela; `electron/terminal.cjs` liga o **💻 terminal do computador**; `electron/ponte.cjs` liga a **⇅ ponte / 🔄 pasta viva**; `electron/preload.cjs` avisa o Mini SK que ele está no PC.
- A pasta `app/` é o Mini SK v10/11-A: 🗜 abre .tar/.tar.gz/.tgz/.gz, 🧹 Faxina (lixo, segredos e histórico), 🔬 Caça-Bug, 🧩 Modularizar, 🧭 Mapa de Rotas (plano B).
- Já vem com o conserto da tela preta (sem aceleração de vídeo).

## Como gerar o .exe
1. Mande esta pasta para o repositório do Mini SK PC no GitHub (Mini SK → 🐙 GitHub).
2. GitHub → **Actions** → **Programa .exe para Windows** → **Run workflow**.
3. Verde ✔: **Artifacts** → **Mini-SK-Windows** → **Mini-SK-Instalar.exe** (atualiza o que você já tem).
Se der erro: C:\Mini-SK\registro.txt
