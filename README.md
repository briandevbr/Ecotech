<div align="center">

# 🌱 EcoTech

**Plataforma educativa que responde dúvidas sobre meio ambiente com inteligência artificial**

**[🌐 Abrir a versão web](https://briandevbr.github.io/Ecotech/)**

</div>

---

O **EcoTech** é uma plataforma web de educação ambiental que utiliza inteligência artificial para tornar o conhecimento sobre sustentabilidade mais acessível. Por meio de um chat, o usuário esclarece dúvidas sobre temas como reciclagem, preservação e mudanças climáticas, com um assistente orientado a responder em linguagem clara e educativa. A experiência é complementada por um globo interativo e por uma página dedicada à natureza, com o propósito de incentivar práticas sustentáveis no dia a dia.

---

## 📑 Sumário

-   [🎯 Problema](#-problema)
-   [💡 Solução](#-solução)
-   [✅ Objetivos](#-objetivos)
-   [👥 Público-alvo](#-público-alvo)
-   [✨ Funcionalidades](#-funcionalidades)
-   [💬 Exemplos de perguntas](#-exemplos-de-perguntas)
-   [🔄 Como funciona](#-como-funciona)
-   [📋 Requisitos](#-requisitos)
-   [📰 Regras de negócio](#-regras-de-negócio)
-   [⚙️ Tecnologias](#️-tecnologias)
-   [🧩 Framework: Vue 3](#-framework-vue-3)
-   [🗂️ Estrutura do projeto](#️-estrutura-do-projeto)
-   [🗄️ Modelo de dados](#️-modelo-de-dados)
-   [🎨 Wireframe](#-wireframe)
-   [🚀 Como executar](#-como-executar)
-   [🚧 Limitações](#-limitações)
-   [👤 Participantes](#-participantes)

---

## 🎯 Problema

Nem sempre é fácil encontrar informação ambiental simples e confiável.

## 💡 Solução

O EcoTech reúne em uma página um assistente com inteligência artificial especializado em meio ambiente. A pessoa escreve a dúvida com as próprias palavras e recebe uma explicação em português acessível, com exemplos do dia a dia e formas práticas de ajudar.

## ✅ Objetivos

-   Responder dúvidas sobre meio ambiente.
-   Divulgar informações sobre reciclagem e preservação.
-   Incentivar práticas sustentáveis.

## 👥 Público-alvo

Estudantes, professores, famílias e todos os interessados em sustentabilidade.

## ✨ Funcionalidades

-   [x] Chat com IA focado em temas ambientais
-   [x] Mensagens separadas entre usuário e EcoTech
-   [x] Mensagens de erro em português
-   [x] Globo 3D interativo: clicar em um lugar envia uma pergunta ao chat
-   [x] Sugestões de perguntas para testar o chat com um clique
-   [x] Página sobre a natureza com animação de abertura
-   [x] Layout adaptado para celular e computador
-   [ ] Botão "Menu" da página sobre a natureza
-   [ ] Botão de tema e área dos criadores, previstos no wireframe
-   [ ] Servidor intermediário para proteger a chave
-   [x] Ícone do cabeçalho da página sobre a natureza corrigido
-   [x] Chat reativo com Vue 3 e rolagem automática

**Progresso: 8 de 11 itens da lista**

## 💬 Exemplos de perguntas

-   "Como separar o lixo reciclável em casa?"
-   "O que são mudanças climáticas?"
-   "Como economizar água no dia a dia?"
-   "Onde devo descartar pilhas usadas?"

Perguntas fora do tema ambiental devem ser recusadas com educação pelo assistente.

## 🔄 Como funciona

### Navegação

```mermaid
flowchart LR
  A["index.html<br/>chat + globo"] -->|botão Conheça mais| B["infopage.html<br/>natureza"]
  B -->|Home| A
  A --> V["app.js (Vue 3)"]
  V --> C["ai.js"]
  C <--> D["API Gemini"]
  B -.-> M["botão Menu<br/>sem ação"]
  classDef done stroke:#2e7d4f,stroke-width:2px
  classDef todo stroke-dasharray:5 5
  class A,B,V,C,D done
  class M todo
```

<sub>Borda verde: existe no código · borda tracejada: ainda falta</sub>

Na página inicial, o `app.js` usa o Vue 3 para mostrar as mensagens, bloquear o botão enquanto espera e rolar o chat até a resposta. Quem conversa com a API é o `ai.js`, que também guarda o histórico e trata os erros.

### Caminho de uma pergunta

```mermaid
flowchart TD
  A[Usuário envia a dúvida] --> B{Texto vazio?}
  B -- Sim --> X[Nada é enviado]
  B -- Não --> C{Menos de 2 s desde a última?}
  C -- Sim --> Y[Aviso para aguardar]
  C -- Não --> D[Mostra Pensando...]
  D --> E[Envio à API Gemini]
  E -- Sucesso --> F[Resposta no chat]
  E -- Falha --> G[Nova tentativa ou próximo modelo]
  G -- Funciona --> F
  G -- Todos falham --> H[Mensagem de erro]
```

### Proteções do chat

| Proteção             | Como funciona                                                                    |
| -------------------- | -------------------------------------------------------------------------------- |
| Modelos alternativos | `gemini-3.8-flash`, `gemini-3.5-flash-lite` e `gemini-flash-latest`, nessa ordem |
| Nova tentativa       | Em erro 429 ou 503, espera 1,5 s e tenta o mesmo modelo mais uma vez             |
| Contexto limitado    | Envia no máximo as 8 mensagens mais recentes                                     |
| Resposta limitada    | Até 600 tokens, com temperatura 0,7                                              |
| Antispam             | Intervalo de 2 segundos entre perguntas                                          |
| Erros amigáveis      | Traduz os códigos 400, 403, 429 e 503 para português                             |

### Saídas reais do `ai.js`

Obtidas com Node.js 22, simulando as respostas da API (sem chamar a IA):

```text
validarCooldown(2000)  1ª chamada   → true
validarCooldown(2000)  logo depois  → false
sem chave        → Erro de autenticação na chave da API. Verifique o arquivo config.js.
erro 429         → Limite de perguntas atingido no momento. Aguarde alguns segundos e tente novamente.
erro 503         → Os servidores de IA estão sobrecarregados agora. Tente novamente em instantes.
erro 403         → Erro de autenticação na chave da API. Verifique o arquivo config.js.
falha de rede    → Falha de conexão com a internet. Verifique sua rede e tente novamente.
```

## 📋 Requisitos

### Funcionais

-   **RF01:** permitir que o usuário envie uma pergunta.
-   **RF02:** exibir a pergunta e a resposta no chat.
-   **RF03:** recusar, com educação, perguntas fora do tema ambiental (por instrução à IA).
-   **RF04:** mostrar mensagens de erro compreensíveis.
-   **RF05:** permitir o acesso à página sobre o meio ambiente.

### Não funcionais

-   **RNF01:** interface em português e de uso simples.
-   **RNF02:** layout adaptável a celular e computador.
-   **RNF03:** intervalo mínimo de 2 segundos entre perguntas.

## 📰 Regras de negócio

-   **RN01:** responder apenas sobre meio ambiente e sustentabilidade.
-   **RN02:** usar português claro, acessível e educativo.
-   **RN03:** relacionar a explicação com exemplos do dia a dia e formas de ajudar.
-   **RN04:** recusar com educação perguntas fora do tema.
-   **RN05:** não inventar dados e avisar quando não tiver certeza.

Essas regras são instruções enviadas à IA, que pode não segui-las sempre.

## ⚙️ Tecnologias

-   [HTML5](https://developer.mozilla.org/pt-BR/docs/Web/HTML): estrutura das duas páginas
-   [CSS3](https://developer.mozilla.org/pt-BR/docs/Web/CSS): Grid, Flexbox, media queries e animações com `@keyframes`
-   [Vue 3](https://vuejs.org/) via CDN: interface reativa do chat
-   JavaScript (módulos ES): chat, [Fetch API](https://developer.mozilla.org/pt-BR/docs/Web/API/Fetch_API) e animações
-   [API Gemini](https://ai.google.dev/): respostas do assistente
-   [globe.gl](https://github.com/vasturiano/globe.gl): globo 3D da página inicial
-   [Google Fonts](https://fonts.google.com/): Bodoni Moda e Montserrat nas duas páginas
-   [GitHub Pages](https://pages.github.com/): hospedagem
-   Git e GitHub: versionamento
-   [Prettier](https://prettier.io/): formatação do código

## 🧩 Framework: Vue 3

O chat usa o **[Vue 3](https://vuejs.org/)**, adicionado por CDN, sem etapa de build. Ele deixa a interface reativa: as mensagens aparecem sozinhas na tela, o botão é bloqueado durante o envio e o chat rola até a resposta.

## 🗂️ Estrutura do projeto

| Caminho                       | Descrição                                                                                            |
| ----------------------------- | ---------------------------------------------------------------------------------------------------- |
| `index.html`                  | Página inicial: apresentação, objetivos, chat, globo e botão para a página sobre o meio ambiente     |
| `style.css`                   | Estilos da página inicial: tema escuro, mensagens do chat e layout em duas colunas a partir de 768px |
| `assets/infopage.html`        | Página sobre a natureza, com galeria de três fotos e texto                                           |
| `assets/infopage.css`         | Estilos e animações de abertura dessa página                                                         |
| `assets/js/app.js`            | Estado e interface do chat com Vue 3                                                                 |
| `assets/js/globo.js`          | Globo 3D com lugares clicáveis que enviam perguntas ao chat                                          |
| `assets/js/ai.js`             | Comunicação com a API Gemini, proteções e histórico                                                  |
| `assets/js/config-exemplo.js` | Modelo do arquivo de configuração da chave                                                           |
| `assets/data/noticias.js`     | Notícias ambientais de cada continente                                                               |
| `assets/images/world-map.svg` | Mapa-múndi da página de informações                                                                  |
| `README.md`                   | Documentação do projeto                                                                              |
| `assets/js/infopage.js`       | Dispara as animações quando a página carrega                                                         |
| `assets/images/`              | Fotos, logo e wireframe                                                                              |
| `.prettierrc`                 | Padrão de formatação do código                                                                       |
| `.gitignore`                  | Impede o envio do `config.js`                                                                        |

### Árvore de arquivos

```
🗂️ Ecotech
├── 📁 assets
│   ├── 📁 images
│   │   ├── 📁 logo
│   │   │   └── 🖼️ logo.png
│   │   ├── 📁 wireframes
│   │   │   └── 🖼️ homePage.jpg
│   │   ├── 🖼️ img1.jpg
│   │   ├── 🖼️ img2.jpg
│   │   └── 🖼️ img3.jpg
│   ├── 📁 js
│   │   ├── ⚙️ ai.js
│   │   ├── ⚙️ app.js
│   │   ├── ⚙️ config-exemplo.js
│   │   ├── ⚙️ globo.js
│   │   └── ⚙️ infopage.js
│   ├── 🎨 infopage.css
│   └── 🌐 infopage.html
├── 🔧 .gitignore
├── 🔧 .prettierrc
├── 📄 README.md
├── 🌐 index.html
└── 🎨 style.css
```

## 🗄️ Modelo de dados

O projeto não usa banco de dados. O histórico fica na memória do navegador e some ao recarregar a página.

| Campo          | Tipo  | Valores               | Para que serve       |
| -------------- | ----- | --------------------- | -------------------- |
| `role`         | texto | `"user"` ou `"model"` | Indica quem escreveu |
| `parts[].text` | texto | conteúdo da mensagem  | Pergunta ou resposta |

```js
{ role: "user", parts: [{ text: "Como separar o lixo reciclável?" }] }
```

<sub>Exemplo ilustrativo do formato.</sub>

## 🎨 Wireframe

O wireframe é o rascunho da página inicial, desenhado à mão para planejar a organização dos elementos antes do desenvolvimento. Sem se preocupar com cores ou imagens finais, ele mostra o nome do projeto no topo, os espaços para textos e conteúdos, a área do chat com o campo "Digite sua dúvida" e o rodapé.

Ele serve como ponto de partida e guia visual para a equipe. Por isso, a versão atual do site pode ter diferenças em relação ao desenho.

![Wireframe da página inicial](assets/images/wireframes/homePage.jpg)

## 🚀 Como executar

**Só quer ver?** Abra a [versão web](https://briandevbr.github.io/Ecotech/). O chat só responde se a publicação tiver uma configuração de chave.

**Quer rodar no computador?** Você precisa do [Git](https://git-scm.com/downloads), do [Python 3](https://www.python.org/) (ou da extensão Live Server no VS Code), de internet e de uma chave do [Google AI Studio](https://aistudio.google.com/).

```bash
git clone https://github.com/briandevbr/Ecotech.git
cd Ecotech
```

Crie o arquivo `assets/js/config.js` com este conteúdo:

```js
window.CONFIG = {
    GEMINI_API_KEY: 'COLE_SUA_CHAVE_AQUI',
};
```

Troque o texto pela sua chave e inicie um servidor local, necessário porque o projeto usa módulos ES:

```bash
python3 -m http.server
```

Abra `http://localhost:8000` no navegador.

## 🚧 Limitações

-   O chat depende de internet, de uma chave válida e dos limites de uso da API.
-   As respostas são geradas por IA e podem conter erros. Confira informações importantes em fontes oficiais.
-   O globo e o Vue dependem de sites externos.
-   Os arquivos `config-exemple.js` e `config-exemplo.js` são modelos com formatos que não funcionam com o código atual. Use o formato de [Como executar](#-como-executar).

## 👤 Participantes

| Integrante       | GitHub                                                             |
| ---------------- | ------------------------------------------------------------------ |
| David Brian      | [@briandevbr](https://github.com/briandevbr)                       |
| Davi Perrelli    | [@DaviPerrelli15](https://github.com/DaviPerrelli15)               |
| Carlos Henrique  | [@carloshenrique1611](https://github.com/carloshenrique1611)       |
| Kauã Heinzel     | [@kauaheinzel](https://github.com/kauaheinzel)                     |
| Miguel Arthur    | [@miguelarthur202](https://github.com/miguelarthur202)             |
| Guilherme Cauã   | [@gui-cauadev](https://github.com/gui-cauadev)                     |
| Thiago Guimarães | [@thiagoguimaraessf-afk](https://github.com/thiagoguimaraessf-afk) |
| Rayanne Melo     | [@rayannemelo222](https://github.com/rayannemelo222)               |
| Miguel Pereira   | [@miguelitopereiraa-dev](https://github.com/miguelitopereiraa-dev) |

---

<div align="center">  <img src="assets/images/logo/logo.png" width="85" alt="Logo EcoTech">  <h3>🌱 EcoTech</h3>  <p><em>Tecnologia e conhecimento por um futuro mais sustentável.</em></p>  <br><sub>Desenvolvido pela equipe EcoTech · 2º período de ADS · UNINASSAU Olinda</sub>

</div>
