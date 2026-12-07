# Manual do Sistema Acolhedor — Complemento

Repositório contendo o material complementar do **Manual do Sistema Acolhedor**, estruturado em arquivos-fonte originais e versão editorial diagramada em **Quarto (HTML/PDF)** no padrão visual do ecossistema SUAS / Dataprev / Funape-UnB.

## Estrutura do Repositório

```text
manual-acolhedor/
├── README.md                            # Documentação do repositório
├── arquivos base/                       # Material original de referência
│   ├── Manual_Acolhedor_Complemento.docx
│   ├── Manual_Acolhedor_Complemento.md
│   └── Manual_Acolhedor_Complemento.pdf
└── manual-markdown-quarto/              # Pipeline editorial Quarto (HTML e PDF)
    ├── manual-acolhedor.md              # Fonte Markdown/Quarto paginado (capa, sumário, conteúdo e contracapa)
    ├── manual-acolhedor.html            # Saída HTML gerada pelo Quarto
    ├── manual-acolhedor.pdf             # Saída PDF em A4 paisagem (59 páginas)
    ├── _quarto.yml                      # Configuração de projeto Quarto e post-render
    ├── generate-pdf.ts                  # Script Deno/Chrome headless para geração do PDF
    ├── _base.css                        # Estilos principais (fonte Raleway, grid de 2 colunas e A4 paisagem)
    ├── _sanitize.css                    # Normalização CSS
    ├── _before-body.html                # Wrapper HTML de abertura (.manual-paginas)
    ├── _after-body.html                 # Wrapper HTML de fechamento
    ├── _header-login.md                 # Cabeçalho da seção Login no sistema
    ├── _header-imigrante.md             # Cabeçalho da seção Imigrante
    ├── _header-processos.md             # Cabeçalho da seção Processos
    ├── _header-usuarios.md              # Cabeçalho da seção Usuários do Sistema
    ├── img/                             # 46 imagens extraídas (acolhedor_01.png a acolhedor_46.png) + logos.png
    └── svg/                             # Elementos vetoriais de capa, sumário, títulos e contracapa
```

## Conteúdo do Manual

O documento [manual-acolhedor.md](manual-markdown-quarto/manual-acolhedor.md) está organizado em quatro módulos principais:

1. **Login no sistema** — acesso com login de rede MDS e login `gov.br`.
2. **Imigrante** — lista e consulta de imigrantes, registro inicial/complementar, informações adicionais (profissão, necessidades especiais, escolaridade, vacinas, qualificação, experiência profissional, observações, alterações e benefício social), fotos e linha do tempo.
3. **Processos** — dados do processo de interiorização, participantes e upload de documentos, observações, histórico, pendências, tramitação, consulta e indicadores.
4. **Usuários do Sistema** — listagem de usuários e grupos, cadastro, edição de cadastro e solicitação de acesso (*Cadastre-se no Acolhedor*).

## Como Compilar (HTML e PDF)

### Pré-requisitos

- **Quarto** instalado no `PATH` (validado com Quarto `1.10.19`).
- **Google Chrome** ou **Microsoft Edge** instalado para geração do PDF via `generate-pdf.ts`.

### Comandos (PowerShell)

Entre no diretório `manual-markdown-quarto/` e execute a renderização:

```powershell
cd manual-markdown-quarto
quarto render manual-acolhedor.md
```

Caso o navegador já esteja aberto em sessão no Windows e o `post-render` não grave o PDF no diretório local, gere o PDF informando um perfil temporário isolado:

```powershell
$dir = (Get-Location).Path
$tmp = "$env:TEMP\chrome-quarto-pdf"
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless `
  --user-data-dir="$tmp" `
  --disable-gpu `
  --no-pdf-header-footer `
  --print-to-pdf="$dir\manual-acolhedor.pdf" `
  "file:///$($dir -replace '\\','/')/manual-acolhedor.html"
```

> **Nota:** Não edite manualmente `manual-acolhedor.html` nem `manual-acolhedor.pdf`. Sempre altere `manual-acolhedor.md` (ou os arquivos CSS/SVG auxiliares) e recompile pelo pipeline Quarto.
