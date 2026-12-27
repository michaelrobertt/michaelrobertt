<div align="center">

# Michael Robert

**Desenvolvedor Full Stack** · Jacareí, Brasil

Crio aplicações web e desktop de ponta a ponta, da primeira tela ao instalador.<br />
**React · TypeScript · Node.js · Rust · C#**

<a href="https://www.linkedin.com/in/michaelrobertdev/"><img src="https://img.shields.io/badge/LinkedIn-michaelrobertdev-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="#contato"><img src="https://img.shields.io/badge/Contato-vamos_conversar-1F1F38?style=for-the-badge" alt="Ir para a seção de contato" /></a>

**Aberto a vagas e projetos freelance**

</div>

---

## Sobre mim

Sou formado em Desenvolvimento Web Full Stack pela [Trybe](https://www.betrybe.com/). Gosto de levar um produto até o fim: entender o problema, desenhar a interface, modelar os dados, testar e entregar algo que outra pessoa instala e usa sem pedir ajuda.

- **Produto completo:** interface, regras de negócio, persistência, instalador e documentação
- **Qualidade:** testes automatizados e números medidos, não estimados
- **Privacidade:** dados locais por padrão, sem conta nem servidor quando não são necessários
- **Desempenho:** aplicativos leves, que não disputam recursos com o que você está usando

---

## Projetos principais

### 1. [PhoenixLiveBypass](https://github.com/michaelrobertt/PhoenixLiveBypass)

<a href="https://github.com/michaelrobertt/PhoenixLiveBypass"><img src="https://raw.githubusercontent.com/michaelrobertt/PhoenixLiveBypass/main/docs/prints/destaque.png" alt="PhoenixLiveBypass: cerca de 0,1% de CPU, 7,5 MB de RAM no programa em Rust e 11 MB de executável" width="100%" /></a>

Devolve o Go Live e a câmera ao Discord Phoenix no Brasil. Só o Discord passa por um túnel WireGuard; o jogo e o resto do computador seguem na internet normal.

- **Cerca de 0,1% de CPU** com o túnel ligado e 7,5 MB de RAM no programa em Rust ([medição completa](https://github.com/michaelrobertt/PhoenixLiveBypass#leve-para-jogar))
- **41 testes automatizados** e instalador testado em Windows limpo
- Fork do [GoLiveBypass](https://github.com/bezumiya/GoLiveBypass)

`Rust` `Tauri 2` `TypeScript` `WireGuard`

[Baixar](https://github.com/michaelrobertt/PhoenixLiveBypass/releases/latest) · [Código](https://github.com/michaelrobertt/PhoenixLiveBypass)

<br />

### 2. [Vanguard Performance Fix](https://github.com/michaelrobertt/vanguard-performance-fix)

<a href="https://github.com/michaelrobertt/vanguard-performance-fix"><img src="https://raw.githubusercontent.com/michaelrobertt/vanguard-performance-fix/main/docs/ativo.png" alt="Janela do Vanguard Performance Fix com a escolha de modo e o status do ajuste" width="100%" /></a>

Utilitário para Windows que controla em qual núcleo da CPU o serviço do Riot Vanguard roda e com que prioridade. Configura uma vez, volta a cada inicialização e desfaz tudo ao remover.

- **Um executável de menos de 100 KB**, sem instalador nem dependências
- **Instalação real testada no CI:** tarefa agendada como SYSTEM, troca de modos e remoção limpa
- Só pede administrador ao ativar ou desativar

`C#` `.NET Framework` `WPF` `Win32` `GitHub Actions`

[Baixar](https://github.com/michaelrobertt/vanguard-performance-fix/releases/latest) · [Código](https://github.com/michaelrobertt/vanguard-performance-fix)

---

## Outros projetos em destaque

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/michaelrobertt/nexus-coach"><img src="https://raw.githubusercontent.com/michaelrobertt/nexus-coach/main/docs/screenshots/mini-quadro.png" alt="Mini-quadro tático do Nexus Coach" width="100%" /></a>
<h3><a href="https://github.com/michaelrobertt/nexus-coach">Nexus Coach</a></h3>
Overlay de coaching para League of Legends: desenho sobre o jogo, 173 campeões e quadro tático. Nasceu da necessidade real de um coach, o <a href="https://www.youtube.com/@nappybr">@nappybr</a>.
<br /><br />
<code>Electron</code> <code>JavaScript</code> <code>Canvas</code> <code>Playwright</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/michaelrobertt/NappyBets"><img src="https://raw.githubusercontent.com/michaelrobertt/NappyBets/main/docs/screenshots/dashboard.png" alt="Visão geral do Nappy Bets" width="100%" /></a>
<h3><a href="https://github.com/michaelrobertt/NappyBets">Nappy Bets</a></h3>
Registra previsões de esports e mede a qualidade delas com Brier Score e calibração. Dados em SQLite local e 61 testes automatizados.
<br /><br />
<code>React 19</code> <code>TypeScript</code> <code>Electron</code> <code>SQLite</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/michaelrobertt/kindred"><img src="https://raw.githubusercontent.com/michaelrobertt/kindred/main/docs/screenshot-automation.png" alt="Prioridades de pick e ban no KINDRED" width="100%" /></a>
<h3><a href="https://github.com/michaelrobertt/kindred">KINDRED</a></h3>
Companheiro local para League of Legends, com contas cifradas em Argon2id e XChaCha20-Poly1305. 65 testes automatizados.
<br /><br />
<code>Rust</code> <code>Tauri 2</code> <code>JavaScript</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/michaelrobertt/PremiumPremiere"><img src="https://raw.githubusercontent.com/michaelrobertt/PremiumPremiere/main/docs/images/01-central.png" alt="Central do PremiumPremiere" width="100%" /></a>
<h3><a href="https://github.com/michaelrobertt/PremiumPremiere">PremiumPremiere</a></h3>
Painéis para o Adobe Premiere Pro que removem silêncios e geram legendas no próprio computador.
<br /><br />
<code>JavaScript</code> <code>Adobe CEP</code>
</td>
</tr>
</table>

**Também no GitHub:** [RecEITA!](https://github.com/michaelrobertt/RecipesApp), app de receitas em React ([demo](https://receita.surge.sh)) · [Shell em Python](https://github.com/michaelrobertt/codecrafters-shell-python), com parser, REPL e execução de processos · [molisayo](https://github.com/michaelrobertt/molisayo), SPA em JavaScript

---

## Tecnologias

| Área | Ferramentas |
| --- | --- |
| **Front-end** | React, TypeScript, JavaScript, Next.js, Redux, Vite, HTML, CSS, Sass |
| **Back-end** | Node.js, Express, Python, JWT, Sequelize |
| **Dados** | PostgreSQL, MySQL, SQLite |
| **Desktop** | Electron, Tauri, Rust, C#, WPF |
| **Testes e entrega** | Vitest, Jest, Mocha, Testing Library, Playwright, Docker, Git, GitHub Actions |

## Como trabalho

1. Escrevo o problema e o que conta como pronto.
2. Defino dados, permissões e limites antes da interface.
3. Entrego em ciclos curtos, com testes a cada passo.
4. Reviso, meço, documento e publico.

Uso ferramentas de IA no dia a dia para ganhar velocidade. Arquitetura, revisão e responsabilidade pelo código são minhas.

---

## Contato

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

