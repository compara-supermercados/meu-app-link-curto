
# Blueprint: Landing Page de Saúde Mental

## Visão Geral

O objetivo deste projeto é criar uma landing page serena e informativa sobre saúde mental. A página servirá como um recurso de apoio, oferecendo mensagens inspiradoras, informações de contato para ajuda e um design acolhedor que promove a calma e o bem-estar. O projeto será desenvolvido utilizando apenas HTML, CSS e JavaScript (vanilla), seguindo as melhores práticas de acessibilidade e responsividade (mobile-first).

## Design e Estilo

- **Paleta de Cores:** Tons suaves e calmantes.
  - Primária: `#A2C2E8` (Azul Céu Suave)
  - Secundária: `#C8E6C9` (Verde Menta Claro)
  - Destaque/Ação: `#E6E6FA` (Lavanda)
  - Texto: `#333333` (Cinza Escuro)
- **Tipografia:**
  - Títulos: 'Merriweather', serifada, para uma sensação de conforto e confiança.
  - Corpo de Texto: 'Lato', sem serifa, para clareza e legibilidade.
- **Iconografia:** Ícones sutis e significativos (ex: coração, telefone) para reforçar visualmente as ações e seções.
- **Efeitos Visuais:**
  - **Scroll Reveal:** Elementos aparecem suavemente à medida que o usuário rola a página.
  - **Hover States:** Efeitos de hover em botões e links para feedback interativo.
  - **Textura de Fundo:** Um ruído sutil no fundo para uma sensação tátil e premium.
  - **Sombras:** Sombras suaves em caixas e botões para criar profundidade.

## Estrutura e Funcionalidades

### 1. **Cabeçalho e Navegação (`<header>`)**
   - Logo ou nome do site.
   - Menu de navegação simples com links para as seções da página (Início, Citações, Ajuda).
   - O menu será responsivo (menu hambúrguer em telas menores).

### 2. **Seção Hero (`<section class="hero">`)**
   - Imagem de fundo impactante e calmante.
   - Título principal (h1) com uma mensagem de esperança.
   - Subtítulo com uma breve descrição do propósito da página.
   - Botão de Call-to-Action (CTA) primário, como "Encontre Apoio".

### 3. **Carrossel de Citações Inspiradoras (`<section class="quotes">`)**
   - Um carrossel que rotaciona 3-4 mensagens inspiracionais sobre saúde mental.
   - Será implementado com vanilla JavaScript, controlando a visibilidade dos slides.
   - Controles de navegação (anterior/próximo) para o carrossel.

### 4. **Seção "Procure Ajuda" (`<section class="get-help">`)**
   - Título claro e direto.
   - **Telefone de Ajuda:** Número de telefone em destaque (fictício ou real), formatado como um link clicável (`tel:`).
   - **Call-to-Action:** Um botão incentivando o usuário a ligar.

### 5. **Seção de Contato e Endereço (`<section class="contact">`)**
   - **Endereço:** Um endereço físico de referência.
   - **Formulário de Contato (Opcional):**
     - Campos para Nome, Email e Mensagem.
     - Botão de envio.
     - *Ainda não implementado na primeira versão.*

### 6. **Rodapé (`<footer>`)**
   - Links para redes sociais (ícones).
   - Informações de copyright.
   - Link de volta para o topo da página.

## Plano de Implementação Atual

O plano a seguir descreve os passos para criar a versão inicial da landing page.

1.  **Estruturar o HTML (`index.html`):**
    -   Definir a estrutura semântica com `<header>`, `<main>`, `<section>`, `<footer>`.
    -   Adicionar o conteúdo de texto: títulos, parágrafos, citações e informações de contato.
    -   Linkar os arquivos `style.css` and `main.js`.

2.  **Estilizar a Página (`style.css`):**
    -   Aplicar o design mobile-first.
    -   Implementar a paleta de cores, tipografia e espaçamento.
    -   Estilizar cada seção (hero, quotes, get-help, etc.).
    -   Adicionar os efeitos de hover, sombras e a textura de fundo.
    -   Criar as animações de scroll reveal.

3.  **Adicionar Interatividade (`main.js`):**
    -   Implementar a lógica do carrossel de citações.
    -   Adicionar a funcionalidade de scroll suave para os links de navegação.
    -   Implementar o menu hambúrguer para dispositivos móveis.
