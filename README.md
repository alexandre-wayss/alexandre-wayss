<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=200&section=header&color=0:0D1117,55:2A0909,100:FF453A&text=Alexandre%20Wayss&fontColor=FFFFFF&fontSize=56&fontAlignY=36&desc=Desenvolvedor%20%C2%B7%20Web%2C%20macOS%20e%20Android&descAlignY=58&descSize=18" width="100%" alt="Alexandre Wayss — Desenvolvedor Web, macOS e Android" />

**Estudante de Ciência da Computação na UNIJUÍ · Técnico em Informática para Internet (CTISM/UFSM)**

Construo produtos completos: apps nativos para Mac e Android, aplicações web em React e integrações com APIs.

<a href="https://alexandre-wayss.vercel.app"><img src="https://img.shields.io/badge/Portf%C3%B3lio-alexandre--wayss.vercel.app-111111?style=for-the-badge&logo=vercel&logoColor=FF453A" alt="Portfólio" /></a>
<a href="https://www.linkedin.com/in/alexandre-wayss/"><img src="https://img.shields.io/badge/LinkedIn-Alexandre%20Wayss-111111?style=for-the-badge&logo=linkedin&logoColor=FF453A" alt="LinkedIn" /></a>
<img src="https://img.shields.io/badge/Aberto%20a-est%C3%A1gio-111111?style=for-the-badge&logo=rocket&logoColor=FF453A" alt="Aberto a estágio" />

</div>

---

## Sobre mim

Estou no 6º semestre de Ciência da Computação e busco uma oportunidade de **estágio em desenvolvimento**. Gosto de levar um projeto da ideia até a entrega: interface, regras de negócio, testes, empacotamento e documentação.

Hoje mantenho apps que outras pessoas podem baixar e usar, com releases no GitHub, testes automatizados e READMEs com telas reais. Meus projetos vão do **React no navegador** ao **Swift no macOS** e ao **Kotlin no Android**, e estou aprofundando **Java, backend e cloud**.

---

## Projetos em destaque

### [masterSync](https://github.com/masterCorehub/masterSync) — seu Android dentro do Mac

<a href="https://github.com/masterCorehub/masterSync"><img src="https://raw.githubusercontent.com/masterCorehub/masterSync/HEAD/docs/media/tour-escuro.gif" width="100%" alt="Telas do masterSync: visão geral, SMS, fotos, arquivos e apps" /></a>

Dois apps nativos, um para macOS e outro para Android, que conversam direto pela rede local, **sem nuvem e sem servidor**. No Mac aparecem as notificações, os SMS, as fotos, os arquivos, a área de transferência e até a tela do celular, que pode ser controlada com mouse e teclado.

- Conexão criptografada com **pareamento por QR code e certificado fixado**
- Códigos 2FA copiados no Mac e apagados da área de transferência depois de 2 minutos
- Controle do celular por ADB sem fio e scrcpy; apps do Android viram apps do Mac
- Releases automáticos (`.dmg` e `.apk`) a cada atualização da `main`, com testes nos dois lados

<sub>**Swift · SwiftUI · AppKit · Kotlin · Jetpack Compose · Material 3 · ADB**</sub> &nbsp;·&nbsp; [Código](https://github.com/masterCorehub/masterSync) · [Site](https://mastersync-site.vercel.app) · [Baixar](https://github.com/masterCorehub/masterSync/releases/latest)

<br/>

### [Brisa](https://github.com/alexandre-wayss/brisa) — foco, descanso e sono no macOS

<a href="https://github.com/alexandre-wayss/brisa"><img src="https://raw.githubusercontent.com/alexandre-wayss/brisa/HEAD/Brisa/Assets/screenshots/brisa-main.png" width="100%" alt="Tela principal do Brisa com a biblioteca de sons ambientes" /></a>

App nativo para Mac que mistura sons ambientes, um timer Pomodoro com tela de pausa e rotinas automáticas, tudo controlável pela barra de menus. Roda localmente, sem conta, anúncios ou rastreamento.

- Ruídos coloridos e tons binaurais **gerados em tempo real**, além de gravações reais de chuva, floresta e café
- **Modos** que abrem os apps certos, reposicionam as janelas e escondem distrações em um clique
- Integração com **Atalhos, Siri, Spotlight**, filtros de Foco, teclas de mídia e widgets de mesa
- Tema monocromático **Mono** e **tours guiados** em Rotinas e Modos, que explicam cada página e o editor passo a passo
- Testes de compartilhamento de mixes, agendamento de rotinas e síntese de som; distribuído em `.dmg`

<sub>**Swift · SwiftUI · AVFoundation · App Intents · macOS**</sub> &nbsp;·&nbsp; [Código](https://github.com/alexandre-wayss/brisa) · [Baixar](https://github.com/alexandre-wayss/brisa/releases/latest)

<br/>

### [masterStudy](https://github.com/masterCorehub/masterStudy) — organização de estudos com IA local

<a href="https://github.com/masterCorehub/masterStudy"><img src="https://raw.githubusercontent.com/masterCorehub/masterStudy/HEAD/branding/demo.gif" width="100%" alt="Demonstração do masterStudy: criar e concluir tarefa, navegar por disciplinas e abrir a biblioteca" /></a>

Aplicação web e desktop que reúne disciplinas, tarefas, livros, notas e revisões. Funciona offline por padrão, com sincronização opcional na nuvem e ferramentas de estudo com IA rodando no próprio computador.

- **IA local com Ollama**: flashcards, questões de prática, guias de estudo e mapas mentais a partir do material da aula
- Leitor de PDF/EPUB com destaques, notas com links entre ideias e revisão com repetição espaçada
- Atalhos globais no desktop para nota rápida, tradução e **OCR de uma área da tela**
- Sincronização opcional com Supabase, backup em JSON e testes end-to-end com Playwright

<sub>**React · JavaScript · Vite · Electron · Supabase · Ollama · Playwright**</sub> &nbsp;·&nbsp; [Código](https://github.com/masterCorehub/masterStudy) · [Abrir o app](https://master-study-three.vercel.app/)

<br/>

### [Appetit](https://github.com/so-fmcs/appetit) — cardápio e pedidos online de um bistrô

<a href="https://github.com/so-fmcs/appetit"><img src="https://raw.githubusercontent.com/so-fmcs/appetit/HEAD/screenshots/home-desktop.png" width="100%" alt="Home do Appetit com a fachada de bistrô francês e o carrossel de pratos" /></a>

Projeto acadêmico em equipe de um bistrô francês fictício: o cliente navega pelo cardápio, monta o carrinho, faz o pedido e acompanha o preparo em tempo real.

- **Minha parte:** integração do checkout e do acompanhamento do pedido com a API REST em Spring Boot, e o histórico de pedidos salvo no navegador
- Status do pedido consultado a cada 5 segundos, com linha do tempo das etapas
- **100 de acessibilidade no Lighthouse**, no desktop e no celular
- Trabalho em grupo com branches, commits semânticos, Pull Requests e resolução de conflitos

<sub>**React · JavaScript · Vite · Tailwind CSS · React Router · Spring Boot**</sub> &nbsp;·&nbsp; [Código](https://github.com/so-fmcs/appetit) · [Site no ar](https://appetit-liard.vercel.app)

---

## Tecnologias

<div align="center">

<img src="https://skillicons.dev/icons?i=react,js,ts,vite,tailwind,electron,supabase&theme=dark" alt="React, JavaScript, TypeScript, Vite, Tailwind CSS, Electron e Supabase" />
<br/>
<img src="https://skillicons.dev/icons?i=swift,kotlin,androidstudio,java,spring,git,github&theme=dark" alt="Swift, Kotlin, Android Studio, Java, Spring, Git e GitHub" />

</div>

| Área | Na prática |
| --- | --- |
| **Web** | React, JavaScript, TypeScript, Vite, Tailwind CSS, integração com APIs REST |
| **Desktop e mobile** | Swift e SwiftUI (macOS), Kotlin e Jetpack Compose (Android), Electron |
| **Dados e backend** | Supabase, Spring Boot, SQLite |
| **Qualidade e entrega** | Playwright, testes unitários, GitHub Actions, releases, Vercel |
| **Estudando agora** | Java a fundo, Linux, Docker, AWS e SRE ([roadmap](https://github.com/alexandre-wayss/engineering-roadmap)) |

---

## Formação

| | |
| --- | --- |
| **Ciência da Computação** · UNIJUÍ | 2023 – em andamento (6º semestre) |
| **Técnico em Informática para Internet** · CTISM/UFSM | 2020 – 2023 |

---

<div align="center">

**Vamos conversar?** Estou aberto a oportunidades de estágio em desenvolvimento.

<a href="https://alexandre-wayss.vercel.app"><img src="https://img.shields.io/badge/Veja%20meu-portf%C3%B3lio-111111?style=for-the-badge&logo=vercel&logoColor=FF453A" alt="Veja meu portfólio" /></a>
<a href="https://www.linkedin.com/in/alexandre-wayss/"><img src="https://img.shields.io/badge/Fale%20comigo%20no-LinkedIn-111111?style=for-the-badge&logo=linkedin&logoColor=FF453A" alt="Fale comigo no LinkedIn" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:0D1117,50:2A0909,100:FF453A" width="100%" alt="" />

</div>
