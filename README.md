<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=26&duration=3200&pause=900&color=4DB5FF&center=true&vCenter=true&width=600&height=90&lines=Hi%2C+I%27m+Michael+Robert;Fullstack+Developer;AI-assisted+product+builder;Vibecoding+with+engineering" alt="Michael Robert — Full Stack Developer" />

**Desenvolvedor Full Stack** · Jacareí, Brasil

Construo aplicações de ponta a ponta — da ideia ao instalador — com **React**, **TypeScript**, **Node.js**, **Electron** e **Tauri/Rust**, usando IA como alavanca e engenharia na direção.

**Projeto principal:** [PhoenixLiveBypass](https://github.com/michaelrobertt/PhoenixLiveBypass) — Go Live de volta no Discord Phoenix, em Rust, com cerca de 0,1% de CPU.

</div>

---

## 👋 Sobre mim

Sempre fui fascinado por tecnologia e pelo poder que ela tem de gerar inovação e oportunidades na vida das pessoas. Formado em **Desenvolvimento Web Full Stack pela [Trybe](https://www.betrybe.com/)**, hoje levo projetos do zero ao instalador: interface, regras de negócio, persistência, testes e distribuição.

- 🔥 Mantendo o **[PhoenixLiveBypass](https://github.com/michaelrobertt/PhoenixLiveBypass)** como projeto principal: app leve em Rust que devolve o Go Live e a câmera no Discord Phoenix
- 🖥️ Construindo aplicativos **desktop** com Electron, React, TypeScript, Tauri e Rust
- 🤖 Programo com IA todos os dias: **vibecoding com engenharia**, não no piloto automático
- 🧩 Interesse em **arquitetura de software**, análise de dados e ferramentas para criadores de conteúdo
- 🔒 Privacidade por padrão: dados locais, sem contas e sem servidores quando não é necessário
- ✅ Gosto de entregar com **testes automatizados** e documentação de uso
- 💬 Aberto a oportunidades e projetos freelance

---

## 🤖 Vibecoding com engenharia

Programar com IA é hoje a minha forma favorita de trabalhar. Gosto do ciclo: imagino um produto, converso com o agente e vejo a coisa nascer no mesmo dia. Mas vibecoding só vira entrega de verdade quando alguém responde pelo que foi escrito — então trato o agente como um par de programação muito rápido e muito confiante, nunca como piloto automático.

| A IA acelera | Eu respondo por |
| --- | --- |
| Primeira versão, boilerplate e refatorações amplas | Arquitetura, modelagem de dados e decisões de produto |
| Exploração de bibliotecas, APIs e padrões | Leitura e revisão de cada linha que entra no repositório |
| Casos de teste repetitivos e textos de interface | Estratégia de testes, depuração e correção de edge cases |
| Prototipagem de UI e experimentos descartáveis | Segurança, privacidade e o que vai no instalador |

Nada de código que eu não entendo, dependência sem motivo ou release sem teste — e sem esconder que a IA faz parte do processo. Ela acelera a digitação; o julgamento continua sendo meu.

Meu processo, na prática:

1. **Escrevo o problema** e o que conta como "pronto" antes de gerar código.
2. **Desenho o modelo de dados e as fronteiras** — IPC, persistência, permissões.
3. **Itero com o agente em ciclos curtos**, rodando testes a cada passo.
4. **Reviso, refatoro e assumo o código**: se eu não sei explicar uma linha, ela não fica.
5. **Empacoto e documento** até virar um `.exe` que alguém instala sem pedir ajuda.

Foi assim que o **PhoenixLiveBypass** saiu com 41 testes, instalador e consumo medido de cerca de 0,1% de CPU; o **KINDRED** com 65 testes automatizados, base local cifrada e instalador Windows validado; o **Nappy Bets** com 61 testes, migração de schema e backup automático; e o **Nexus Coach** com overlay estável, atalhos globais e click-through validado em jogo real. IA na velocidade, engenharia na direção.

---

## 🚀 Projeto principal

### 🔥 [PhoenixLiveBypass](https://github.com/michaelrobertt/PhoenixLiveBypass)

<a href="https://github.com/michaelrobertt/PhoenixLiveBypass"><img src="https://raw.githubusercontent.com/michaelrobertt/PhoenixLiveBypass/main/docs/prints/destaque.png" alt="PhoenixLiveBypass: cerca de 0,1% de CPU, 7,5 MB de RAM no programa em Rust e 11 MB de executável" width="100%" /></a>

<p>
  <img src="https://img.shields.io/github/v/release/michaelrobertt/PhoenixLiveBypass?style=flat-square&label=release&color=F97316&labelColor=17110E" alt="Versão do PhoenixLiveBypass" />
  <img src="https://img.shields.io/badge/CPU-~0%2C1%25-F97316?style=flat-square&labelColor=17110E" alt="Cerca de 0,1% de CPU" />
  <img src="https://img.shields.io/badge/RAM%20do%20app-7%2C5%20MB-F97316?style=flat-square&labelColor=17110E" alt="7,5 MB de RAM no programa em Rust" />
  <img src="https://img.shields.io/badge/Feito%20em-Rust-F97316?style=flat-square&logo=rust&logoColor=white&labelColor=17110E" alt="Feito em Rust" />
</p>

Devolve o **Go Live e a câmera** no **Discord Phoenix** para quem está no Brasil. Só o Discord passa por um túnel WireGuard; o jogo e o resto do computador continuam na internet normal.

**Por que Rust?** Grande parte de quem usa é gamer, e um app em segundo plano não pode roubar desempenho do jogo:

- ⚡ **Cerca de 0,1% de CPU** com o túnel ligado, somando tudo
- 🧠 **7,5 MB de RAM** no programa em Rust (a janela do Windows e o WireSock somam mais 126 MB)
- 📦 **11 MB** de executável, sem Electron e sem instalador

<sub>Medido em um PC com 24 threads, com a janela na bandeja. [Veja a medição completa](https://github.com/michaelrobertt/PhoenixLiveBypass#leve-para-jogar).</sub>

| Configurações | Como funciona |
| --- | --- |
| <img src="https://raw.githubusercontent.com/michaelrobertt/PhoenixLiveBypass/main/docs/prints/config.png" alt="Janela de configurações do PhoenixLiveBypass" /> | <img src="https://raw.githubusercontent.com/michaelrobertt/PhoenixLiveBypass/main/docs/prints/ajuda.png" alt="Explicação do túnel que vale só para o Discord" /> |

`Rust` `Tauri 2` `WireGuard` `WireSock` `TypeScript` · 41 testes automatizados · instalador testado em Windows limpo · fork do [GoLiveBypass](https://github.com/bezumiya/GoLiveBypass)

[⬇️ Baixar o instalador para Windows](https://github.com/michaelrobertt/PhoenixLiveBypass/releases/latest/download/PhoenixLiveBypass-Instalador.exe) · [Código-fonte](https://github.com/michaelrobertt/PhoenixLiveBypass) · [Como instalar](https://github.com/michaelrobertt/PhoenixLiveBypass#como-instalar)

---

## 🧩 Outros projetos em destaque

### 🎨 [Nexus Coach](https://github.com/michaelrobertt/nexus-coach)

<img src="https://img.shields.io/github/v/release/michaelrobertt/nexus-coach?style=flat-square&label=release&color=4DB5FF&labelColor=1F1F38" alt="Versão do Nexus Coach" />

Overlay de **coaching tático para League of Legends**: uma camada transparente sobre o jogo com desenho em tempo real, click-through, tinta temporária e um mini-quadro tático com Summoner's Rift em alta resolução. Criado a partir da necessidade real do coach [Nappy (@nappybr)](https://www.youtube.com/@nappybr) de explicar estratégias visualmente durante aulas e análises de replay.

São 173 campeões, zonas de alcance, cones, rotas, presets de coaching e atalhos globais — sem injetar código no jogo e sem enviar dados para fora do computador.

`Electron` `JavaScript` `Canvas API` `electron-builder` `Playwright`

[⬇️ Instalador / portátil](https://github.com/michaelrobertt/nexus-coach/releases/latest) · [Código-fonte](https://github.com/michaelrobertt/nexus-coach)

<br />

<img src="https://raw.githubusercontent.com/michaelrobertt/nexus-coach/main/docs/screenshots/mini-quadro.png" alt="Mini-quadro tático do Nexus Coach" width="100%" />

---

### 🎯 [Nappy Bets](https://github.com/michaelrobertt/NappyBets)

<img src="https://img.shields.io/github/v/release/michaelrobertt/NappyBets?style=flat-square&label=release&color=4DB5FF&labelColor=1F1F38" alt="Versão do Nappy Bets" />

Aplicativo desktop para Windows que registra previsões de esports (**League of Legends** e **CS2**) e mede a qualidade das análises com **Brier Score**, taxa de acerto e calibração por faixa de probabilidade. Inclui controle completo de banca — stake, odds, ROI, exposição em aberto e evolução do saldo — com histórico filtrável, backup e exportação.

Tudo roda **100% local**, em SQLite: nenhuma conta, nenhum envio de dados para servidores.

`Electron 45` `React 19` `TypeScript` `Vite` `SQLite` `Vitest` · 61 testes automatizados

[⬇️ Download do instalador](https://github.com/michaelrobertt/NappyBets/releases/latest) · [Código-fonte](https://github.com/michaelrobertt/NappyBets)

<br />

<img src="https://raw.githubusercontent.com/michaelrobertt/NappyBets/main/docs/screenshots/dashboard.png" alt="Tela de visão geral do Nappy Bets" width="100%" />

---

### 🐺 [KINDRED](https://github.com/michaelrobertt/kindred)

<p>
  <img src="https://img.shields.io/github/v/release/michaelrobertt/kindred?style=flat-square&label=release&color=C8FF3D&labelColor=111315" alt="Versão do KINDRED" />
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square&logo=windows11&logoColor=white" alt="Windows 10 e 11 x64" />
  <img src="https://img.shields.io/badge/100%25-local-C8FF3D?style=flat-square&labelColor=111315" alt="100% local" />
</p>

Companheiro local para **League of Legends** no Windows: sessão ao vivo da LCU, contas com login assistido, perfil, campeões, emblemas, amigos e automação de pick/ban por prioridade de rota em uma janela compacta — **sem nuvem, telemetria ou plugins no jogo**.

As contas ficam em uma base local cifrada com **Argon2id + XChaCha20-Poly1305** e modo DPAPI por dispositivo. O app conversa apenas com a LCU, em loopback.

`Tauri 2` `Rust` `JavaScript` `LCU` `NSIS` · 65 testes automatizados

[⬇️ Instalador](https://github.com/michaelrobertt/kindred/releases/latest) · [Código-fonte](https://github.com/michaelrobertt/kindred) · [Documentação](https://github.com/michaelrobertt/kindred#recursos)

---

## 🧪 Outros projetos

| Projeto | Descrição | Stack |
| --- | --- | --- |
| **[RecEITA!](https://github.com/michaelrobertt/RecipesApp)** · [demo](https://receita.surge.sh) | App mobile-first de receitas com login simulado, busca por ingredientes, filtros, favoritos e receitas concluídas | React, Context API, Bootstrap |
| **[codecrafters-shell-python](https://github.com/michaelrobertt/codecrafters-shell-python)** | Shell POSIX em Python: parser de comandos, REPL, builtins e execução de processos externos | Python |
| **[molisayo](https://github.com/michaelrobertt/molisayo)** | SPA inspirada no ayo.so, com foco em responsabilidade sobre informações pessoais e interações | JavaScript |

---

## 🛠️ Linguagens e ferramentas

<div align="center">

<h3>Front-end</h3>

<img src="https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E" alt="JavaScript" />
<img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React" />
<img src="https://img.shields.io/badge/next.js-black?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
<img src="https://img.shields.io/badge/redux-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white" alt="Redux" />
<img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white" alt="React Router" />
<img src="https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
<img src="https://img.shields.io/badge/SASS-hotpink.svg?style=for-the-badge&logo=SASS&logoColor=white" alt="SASS" />

<h3>Back-end e dados</h3>

<img src="https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB" alt="Express" />
<img src="https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens" alt="JWT" />
<img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
<img src="https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
<img src="https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=Sequelize&logoColor=white" alt="Sequelize" />
<img src="https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />

<h3>Desktop</h3>

<img src="https://img.shields.io/badge/electron-%232B2E3A.svg?style=for-the-badge&logo=electron&logoColor=9FEAF9" alt="Electron" />
<img src="https://img.shields.io/badge/electron--builder-%2347848F.svg?style=for-the-badge&logo=electron&logoColor=white" alt="electron-builder" />
<img src="https://img.shields.io/badge/tauri-%2324C8DB.svg?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri" />
<img src="https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />

<h3>IA e produtividade</h3>

<img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude" />
<img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
<img src="https://img.shields.io/badge/GitHub%20Copilot-000000?style=for-the-badge&logo=githubcopilot&logoColor=white" alt="GitHub Copilot" />
<img src="https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white" alt="Cursor" />

<h3>Testes e ferramentas</h3>

<img src="https://img.shields.io/badge/-jest-%23C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Jest" />
<img src="https://img.shields.io/badge/-vitest-%236E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
<img src="https://img.shields.io/badge/-mocha-%238D6748?style=for-the-badge&logo=mocha&logoColor=white" alt="Mocha" />
<img src="https://img.shields.io/badge/chai-A30701?style=for-the-badge&logo=chai&logoColor=white" alt="Chai" />
<img src="https://img.shields.io/badge/-TestingLibrary-%23E33332?style=for-the-badge&logo=testing-library&logoColor=white" alt="Testing Library" />
<img src="https://img.shields.io/badge/-playwright-%232EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright" />
<img src="https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white" alt="Git" />

</div>

---

## 📊 Estatísticas do GitHub

<div align="center">

<img height="165em" src="https://github-readme-stats.vercel.app/api?username=michaelrobertt&show_icons=true&include_all_commits=true&count_private=true&hide_rank=true&title_color=4DB5FF&icon_color=4DB5FF&text_color=FFFFFF&bg_color=1F1F38&border_color=4DB5FF" alt="Estatísticas do GitHub de Michael Robert" />
<img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=michaelrobertt&layout=compact&langs_count=8&title_color=4DB5FF&icon_color=4DB5FF&text_color=FFFFFF&bg_color=1F1F38&border_color=4DB5FF" alt="Linguagens mais usadas" />

</div>

---

## 📫 Contato

<div align="center">

<a href="https://www.linkedin.com/in/michaelrobertdev/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-michaelrobertdev-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:michaelro0913@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-michaelro0913-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
</a>
<a href="https://x.com/nappyzin" target="_blank">
  <img src="https://img.shields.io/badge/X-@nappyzin-000000?style=for-the-badge&logo=x&logoColor=white" alt="X (Twitter)" />
</a>

<br /><br />

Aberto a oportunidades e projetos freelance — vamos conversar!

</div>

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=michaelrobertt&label=Visualiza%C3%A7%C3%B5es&color=4DB5FF&style=flat-square" alt="Visualizações do perfil" />
  <img src="https://img.shields.io/github/followers/michaelrobertt?label=Seguidores&style=flat-square&color=4DB5FF&labelColor=1F1F38" alt="Seguidores" />
</div>
