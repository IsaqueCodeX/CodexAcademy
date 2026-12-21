<div align="center">
  <img src="./favicon.svg" alt="Codex Academy Logo" width="112" height="112" />
  <h1>Personal APP • Codex Academy</h1>
  <p>
    Aplicativo web progressivo (PWA) para gestão de treinos de musculação, recuperação muscular, cardio, prancha e evolução física — <strong>100% offline-first</strong> e com interface moderna em glassmorphism.
  </p>
</div>

---

## ✨ Principais Funcionalidades

### 🏋️ Treino
- Seletor de sessões e dias da semana com barra de progresso em tempo real.
- Adição, edição e organização personalizada de exercícios.
- Botão para resetar o dia ou concluir o treino (atualizando automaticamente a recuperação muscular).
- **Timer de Descanso Flutuante** com atalhos rápidos (`60s`, `90s`, `120s`), pausa/retomada e alerta sonoro via Web Audio API.

### 🧬 Recuperação Muscular
- Cálculo fisiológico automático por perfil ao concluir séries ou treinos.
- Indicadores visuais claros por status (**Pronto**, **Recuperação** e **Fadiga**) e média geral.
- Ajuste manual rápido e opção de restaurar tudo para `100%`.

### ⏱️ Cardio & Prancha
- Protocolos configuráveis de cardio (tempos total, ativo e pausa) e atalhos rápidos (`15`, `20` e `30 min`).
- Cronômetro circular com indicação de fase e rounds.
- **Modo Prancha** com presets (`45s`, `60s`, `90s`, `120s`, `Livre`), alvo customizado, preparação de 3s e registro de recorde (PR).

### 📈 Evolução & Backup
- Resumo semanal com treinos concluídos, total de séries e PR de prancha.
- **Recordes Principais (PRs)** editáveis para acompanhar a progressão de força.
- **Rastreador de Peso** com meta personalizada, barra de progresso, histórico e gráfico de evolução.
- **Backup Offline Completo**: exportação e importação em JSON, reset semanal ou restauração do perfil.

### 🎨 Perfis & Temas Dinâmicos
- Alternância rápida entre dois perfis independentes, cada um com identidade visual própria:
  - **Masculino**: tema escuro com destaque em ciano (`#00E5FF`).
  - **Feminino**: tema escuro com destaque em roxo (`#A855F7`).
- Fundo hexagonal animado em **Canvas 2D** e cartões em estilo *glassmorphism*.
- Controle rápido de som (ligado/mudo) no topo da interface.

---

## 📱 PWA & Modo Offline

- Instalável diretamente no celular ou desktop (`manifest.json` + ícones `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png` e `icon-512.png`).
- Service Worker (`sw.js`) com estratégia *network-first* e fallback para cache offline.
- Persistência local automática via `localStorage`.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5**, **CSS3** & **JavaScript (Vanilla)**
- **Tailwind CSS** (via CDN)
- **Canvas 2D** (plano de fundo hexagonal animado)
- **Web Audio API** (feedback sonoro de timers)
- **Google Fonts** (`Poppins` & `JetBrains Mono`)
- **PWA** (`manifest.json` + Service Worker)
- **GitHub Actions** (deploy automático via `.github/workflows/static.yml`)

---

## 💻 Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/IsaqueCodeX/CodexAcademy.git
   ```
2. Abra o arquivo `index.html` no navegador ou sirva a pasta com um servidor estático local (recomendado para ativar o Service Worker e a instalação PWA).

Para deploy, o repositório já conta com workflow de publicação estática no GitHub Pages (`.github/workflows/static.yml`), e também funciona diretamente na Vercel ou Netlify.

---

## 👨‍💻 Autor

Desenvolvido por **Isaque Santos** ([@IsaqueCodeX](https://github.com/IsaqueCodeX)).
