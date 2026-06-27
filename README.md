# 🌐 Mini WebView2 Browser

<p align="center">
  <b>Mini navegador desktop local usando PowerShell + WebView2 (Microsoft Edge / Chromium)</b>
</p>

<p align="center">
  ✅ Navegação real &nbsp;&nbsp;
  ✅ Sem navegador externo &nbsp;&nbsp;
  ✅ Execução local &nbsp;&nbsp;
  ✅ Compatível com sites modernos
</p>

---

## 📌 Visão Geral

Este projeto implementa um **mini navegador desktop local**, utilizando **PowerShell + WinForms** como camada de interface e **WebView2 (Chromium/Edge)** como engine de renderização web.

O objetivo é fornecer uma solução leve para navegação local que:

- Não depende do navegador padrão do sistema  
- Permite controle direto da navegação  
- Suporta sites modernos (ex: WhatsApp Web, GOV, dashboards)  
- Pode ser utilizado como ferramenta interna ou automação  

---

## 🧠 Arquitetura

O projeto possui uma estrutura modular composta por três camadas principais:

### 🔹 Interface
- PowerShell  
- WinForms  
- Responsável pela UI (barra de endereço, botões e layout)  

### 🔹 Engine Web
- WebView2 (Microsoft Edge / Chromium)  
- Responsável por:
  - Renderização de páginas  
  - Execução de JavaScript  
  - Compatibilidade com web moderna  

### 🔹 Setup / Distribuição
- Script responsável por baixar o SDK automaticamente  
- Integração com pacote NuGet (`Microsoft.Web.WebView2`)  

---

## 🚀 Funcionalidades

- 🌐 Navegação web real (Chromium)  
- 🔍 Pesquisa integrada na barra de endereço  
- 💬 Acesso direto ao WhatsApp Web  
- ⬅️ ➡️ Navegação entre páginas  
- 🔄 Recarregamento de página  
- 🔐 Persistência de sessão (cookies e login)  
- 💻 Execução local sem depender do navegador padrão  
- 📦 Estrutura portátil (sem instalação formal)  

---

## 📦 Estrutura do Projeto

mini-webview2-browser/
├─ mini-webview2.ps1        # Script principal (app)
├─ run.cmd                  # Execução com duplo clique
├─ setup-webview2-sdk.ps1   # Download automático do SDK
├─ check-runtime.ps1        # Verificação do runtime
├─ README.md
├─ .gitignore
├─ LICENSE
├─ CONTRIBUTING.md
├─ SECURITY.md
├─ .github/
│   └─ workflows/
│       └─ ci.yml
└─ lib/                     # DLLs carregadas dinamicamente

---

## ⚙️ Requisitos

### ✅ Sistema
- Windows 10 ou superior  
- PowerShell 5.1+  

### ✅ Dependência obrigatória
- WebView2 Runtime  

---

## 🔎 Verificar se o runtime está instalado

```powershell
.\check-runtime.ps1

Se não estiver instalado:
➡ Instale o WebView2 Runtime (Microsoft Edge Runtime)

▶️ Execução
🔹 Método simples
run.cmd

🔹 Método manual
powershell -ExecutionPolicy Bypass -File .\mini-webview2.ps1

🔄 Fluxo de execução

Valida presença do WebView2 Runtime
Verifica existência das DLLs
Caso não existam → executa setup
Setup baixa o SDK via NuGet
DLLs são carregadas dinamicamente
Interface é iniciada
WebView2 inicializa
Navegação é liberada

🔐 Persistência de dados
Os dados são armazenados em:
userdata/

Inclui:

cookies
sessão de login
cache

⚠️ Este diretório não deve ser versionado

⚠️ Problemas comuns
❌ WebView não abre
➡ Runtime não instalado

❌ Erro de DLL
Execute:
.\setup-webview2-sdk.ps1

❌ Script bloqueado
Execute:
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

❌ Site não carrega corretamente
➡ Verifique versão do WebView2 Runtime

📈 Roadmap

 Multi-abas
 Sistema de favoritos
 Histórico de navegação
 Download manager
 Controle de popups
 Customização de user-agent

🧩 Possíveis aplicações

Ferramentas internas (empresas)
Browsers controlados (kiosk)
Interfaces web embarcadas
Automação / scraping
Dashboards locais

📜 Licença
MIT License

👨‍💻 Autor
Diego Mauricio Gomes Dias da Silva

⭐ Considerações finais
Este projeto demonstra:

Uso avançado de PowerShell para aplicações desktop
Integração com WebView2 (engine moderna)
Distribuição leve e portátil
Execução independente de navegador externo

 ⭐ Se este projeto foi útil, considere deixar uma estrela
