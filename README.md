# VS Code + LaTeX + Git 專案配置與工作流

本文件旨在記錄一個現代、高效且跨平台的 LaTeX 寫作環境。該環境以 Visual Studio Code 為主要編輯器，使用 Git 進行版本控制，並透過將編譯產物與源文件分離，實現了乾淨、可靠的本地與雲端協同工作。

## 目录

1.  [環境準備](#1-環境準備)
2.  [VS Code 配置](#2-vs-code-配置-settingsjson)
3.  [專案初始化與 Git 配置](#3-專案初始化與-git-配置)
4.  [本地編譯功能測試](#4-本地編譯功能測試)
5.  [日常工作流](#5-日常工作流)

---

### 1. 環境準備

在開始之前，請確保您的系統（本例為 macOS）已安裝以下軟體：

* **Visual Studio Code**: 程式碼編輯器。
* **LaTeX Workshop**: VS Code 的核心 LaTeX 擴充套件。
* **MacTeX**: macOS 上的主流 TeX 發行版，提供了 `xelatex`, `pdflatex`, `latexmk` 等所有必要的編譯器。
* **Git**: 版本控制系統。

---

### 2. VS Code 配置 (`settings.json`)

此配置是整個工作流的核心，它定義了編譯行為、輸出路徑和使用者體驗。請在 VS Code 中打開您的用戶 `settings.json` 檔案 (`Cmd + Shift + P` -> `Preferences: Open User Settings (JSON)`)，並確保其中包含以下設定：

<details>
<summary>點擊展開/摺疊完整的 settings.json 配置</summary>

```json
{
    // ... 您其他的 VS Code 全域設定 ...

    "latex-workshop.latex.outDir": "%DIR%/build",
    "latex-workshop.latex.recipe.default": "LaTeXmk",
    "latex-workshop.latex.autoBuild.run": "never",
    "latex-workshop.latex.tools": [
        {
            "name": "xelatex",
            "command": "xelatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOCFILE%"
            ]
        },
        {
            "name": "pdflatex",
            "command": "pdflatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOCFILE%"
            ]
        },
        {
            "name": "latexmk",
            "command": "latexmk",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-pdf",
                "%DOCFILE%"
            ]
        },
        {
            "name": "bibtex",
            "command": "bibtex",
            "args": [
                "%OUTDIR%/%DOCFILE_BASE%"
            ]
        }
    ],
    "latex-workshop.latex.recipes": [
        {
            "name": "LaTeXmk",
            "tools": ["latexmk"]
        },
        {
            "name": "xelatex -> bibtex -> xelatex*2",
            "tools": ["xelatex", "bibtex", "xelatex", "xelatex"]
        }
    ],
    "latex-workshop.latex.clean.fileTypes": [
        "*.aux", "*.bbl", "*.blg", "*.idx", "*.ind", "*.lof", "*.lot", "*.out", "*.toc", "*.acn", "*.acr", "*.alg", "*.glg", "*.glo", "*.gls", "*.ist", "*.fls", "*.log", "*.fdb_latexmk"
    ],
    "latex-workshop.latex.autoClean.run": "onFailed",
    "latex-workshop.view.pdf.viewer": "tab",
    "latex-workshop.view.pdf.internal.synctex.keybinding": "double-click",
    "latex-workshop.message.error.show": true,
    "latex-workshop.message.warning.show": false,
    "[latex]": {
        "editor.defaultFormatter": "James-Yu.latex-workshop"
    },
    "latex-workshop.intellisense.package.enabled": true
}