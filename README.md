<div align="center">

<img src="Images/Logo.svg" alt="Logo da Diamond Garage" width="200">

# Diamond Garage

**Loja virtual de peças e acessórios esportivos para quem leva o carro a sério.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-D4AF37?style=for-the-badge)

[Sobre](#-sobre-o-projeto) •
[Funcionalidades](#-funcionalidades) •
[Fluxos](#-fluxos-do-usuário) •
[Catálogo](#-catálogo) •
[Design](#-design) •
[Estrutura](#-estrutura-do-projeto) •
[Como executar](#-como-executar) •
[Equipe](#-equipe)

</div>

---

## 📖 Sobre o projeto

A **Diamond Garage** nasceu da paixão por carros e motos e da vontade de oferecer peças esportivas boas, com preço justo e atendimento de verdade. Este projeto é o **site da loja**: uma experiência de compra completa, da vitrine até a confirmação do pedido.

Foi desenvolvido como **Projeto Integrador do Grupo 5** do **Centro Universitário Senac**, e abrange todas as etapas de um e-commerce:

- vitrine de produtos com busca, filtros e ordenação
- página de detalhes de cada produto
- carrinho de compras
- cadastro, verificação de e-mail e login
- entrega, com busca automática de endereço pelo CEP
- pagamento por Pix, cartão ou boleto
- páginas institucionais e de contato

> **Nota:** este é um projeto **front-end** (sem servidor ou banco de dados). Os dados do carrinho e da entrega ficam salvos no navegador, e as etapas de login, verificação de e-mail e pagamento são **simuladas**, para fins de aprendizado.

## ✨ Funcionalidades

### 🛍️ Vitrine e catálogo
- Listagem de produtos com **busca por nome**
- **Filtro por categoria** (escapamentos, retrovisores, volantes, emblemas, aerofólios, rodas e grades)
- **Ordenação por preço** (menor ou maior)
- Contador de resultados e mensagem quando nenhum produto é encontrado
- Página de **detalhes do produto**, com descrição, preço e seletor de quantidade

### 🛒 Carrinho
- Adicionar produtos a partir da home, da listagem e da página do produto
- Aumentar, diminuir e remover itens
- Resumo com subtotal, total, valor parcelado e preço no Pix
- **Contador no ícone do carrinho**, atualizado em todas as páginas
- Tela de carrinho vazio

### 🔐 Conta e acesso
- **Cadastro** com validação em tempo real: a senha exige 8 ou mais caracteres, pelo menos uma letra e um número
- Botão para **mostrar ou ocultar a senha**
- **Código de confirmação** de 5 dígitos, com avanço automático entre os campos, suporte a colar o código e **reenvio com tempo de espera crescente**
- Tela de **e-mail verificado**
- **Login** com validação de e-mail e senha

### 📦 Entrega
- Preenchimento automático de rua, bairro, cidade e estado pelo **CEP** (API [ViaCEP](https://viacep.com.br))
- Máscaras e validação de **CPF, telefone, CEP** e demais campos
- Duas opções de frete: **padrão** (grátis, 5 a 8 dias úteis) e **expresso** (R$ 29,90, 2 a 3 dias úteis)
- Resumo do pedido atualizado conforme o frete escolhido
- Dados de entrega salvos para não precisar digitar de novo

### 💳 Pagamento
- **Pix**, com QR Code, código copia e cola e **5% de desconto**
- **Cartão**, em até **10x**, com máscara e validação dos dados
- **Boleto**, com vencimento em 3 dias e validação de CPF
- Confirmação do pedido ao final

### 📱 Experiência de uso
- **Menu mobile** (hambúrguer) com abertura e fechamento por clique, teclado e tecla `Esc`
- Layout **responsivo**, com ajustes para celular, tablet e desktop
- Destaque da **página atual** no menu
- Atributos de acessibilidade (`aria-expanded`, `aria-controls`, `alt` nas imagens)
- Atalhos para **WhatsApp** e **Instagram** da loja

## 🧭 Fluxos do usuário

**Compra**

```
Home ──► Produtos ──► Detalhe do produto ──► Carrinho ──► Entrega ──► Pagamento ──► Pedido feito
```

**Conta**

```
Cadastro ──► Código de confirmação ──► E-mail verificado        Login
```

## 🏷️ Catálogo

O catálogo atual reúne **9 produtos** em **7 categorias**:

| Categoria | Produtos |
|---|---|
| **Escapamentos** | Escapamento Dore Esportivo Titan Fan 160 · New Ponteiras de Escapamento |
| **Aerofólios** | Aerofólio Traseiro Universal estilo GT · Spoiler Dianteiro Universal Ajustável |
| **Volantes** | Volante Esportivo GTI Grafite Renault Clio |
| **Emblemas** | Estrela Emblema do Capô Mercedes |
| **Retrovisores** | Retrovisor Kawasaki Z400 Rosca Honda |
| **Grades** | Grade Frontal Esportiva Civic G10 |
| **Rodas** | Rodas Aro 17 Eclipse 4x100 Kr Krmai K63 Esportivas |

## 🎨 Design

A identidade visual combina **preto e tons terrosos escuros** com o **dourado** como cor de destaque, remetendo ao diamante da marca. As telas foram prototipadas no **Figma** antes de serem desenvolvidas.

| Uso | Cor |
|---|---|
| Destaque da marca (dourado) | `#D4AF37` |
| Dourado em hover | `#E0BE4F` |
| Fundo principal (preto) | `#050505` |
| Superfícies escuras | `#1A1710` · `#26211A` |
| Bordas e detalhes | `#3A3328` |
| Texto de apoio | `#A79D8C` |
| Texto claro | `#F3EAD9` |

**Tipografia:** *Roboto* na home e *Barlow Condensed* e *Manrope* nas telas de cadastro, login e verificação.

## 🛠️ Tecnologias

- **HTML5**: estrutura semântica das páginas
- **CSS3**: Grid, Flexbox e *media queries* para o layout responsivo
- **JavaScript (ES6)**: busca, filtros, carrinho, validações e máscaras de formulário
- **Web Storage**: `localStorage` (carrinho e entrega) e `sessionStorage` (fluxo de verificação de e-mail)
- **API ViaCEP**: busca de endereço pelo CEP
- **Google Fonts**: Barlow Condensed e Manrope
- **Figma**: prototipação da interface

Não há frameworks, bibliotecas de terceiros nem etapa de build.

## 📁 Estrutura do projeto

```
Diamond_Garage/
│
├── pages/                         # Páginas do site
│   ├── home.html                  # Página inicial
│   ├── produto.html               # Listagem de produtos (busca, filtros, ordenação)
│   ├── produto2.html              # Detalhes de um produto
│   ├── carrinho.html              # Carrinho de compras
│   ├── entrega.html               # Dados e opções de entrega
│   ├── pagamento.html             # Pix, cartão e boleto
│   ├── cadastro.html              # Criar conta
│   ├── codigo-verificacao.html    # Código de confirmação do e-mail
│   ├── email-verificado.html      # Confirmação de e-mail
│   ├── login.html                 # Entrar
│   ├── sobre-nos.html             # Institucional e equipe
│   └── contato.html               # Formulário e canais de contato
│
├── css/
│   ├── pages/                     # Um arquivo de estilo por página
│   ├── components/                # Estilos de componentes (header, footer, botões...)
│   └── base/                      # Reset, tokens e tipografia
│
├── js/
│   ├── pages/                     # Um script por página
│   └── components/                # Scripts de componentes (menu mobile, seletor de quantidade)
│
├── Images/                        # Logos, ícones, produtos e fotos da equipe
│
├── docs/                          # Documentação do projeto (Figma, padrões, divisão de tarefas)
│
├── DG_Ficha_de_Cadastro_Atualizada_ABNT.pdf   # Documento do projeto
└── README.md
```

## 🚀 Como executar

### Pré-requisitos

Apenas um navegador moderno e, para rodar localmente, um servidor estático simples.

### Passo a passo

1. **Clone o repositório**

   ```bash
   git clone https://github.com/DevKaua1/Diamond_Garage.git
   cd Diamond_Garage
   ```

2. **Inicie um servidor local na raiz do projeto**

   ```bash
   # com Python
   python -m http.server 8000

   # ou com Node.js
   npx serve .
   ```

   Se preferir, use a extensão **Live Server** do VS Code: clique com o botão direito em `pages/home.html` e escolha *Open with Live Server*.

3. **Acesse no navegador**

   ```
   http://localhost:8000/pages/home.html
   ```

> ⚠️ **Por que não abrir o arquivo direto?**
> Vários caminhos de CSS e imagens são **absolutos** (por exemplo, `/css/pages/home.css`). Abrindo o HTML com duplo clique (`file://`), eles não são resolvidos e a página perde o estilo. Além disso, a busca de CEP precisa de um endereço `http`. Por isso, o site deve ser servido a partir da raiz do projeto.



## 👨‍💻 Autores

| Integrante | Responsabilidade |
|---|---|
| **Gustavo<br>Oliveira** | Documentação do projeto e contextualização da proposta do sistema; elaboração das páginas `Sobre Nós` e `Contato`, incluindo a validação do formulário de contato (`contato.js`) |
| **João Pedro<br>Bashiyo** | Prototipagem da interface no Figma, com foco na organização visual e na experiência de navegação; desenvolvimento das telas `Produto` e `Carrinho`, com busca, filtros, ordenação, detalhes do produto e controle do carrinho (`produto.js`, `produto2.js` e `carrinho.js`) |
| **Kauã<br>Ribeiro** | Estruturação e padronização dos arquivos HTML e CSS do projeto; desenvolvimento das telas `Home`, `Entrega` e `Pagamento`, com busca de endereço pelo CEP (ViaCEP), cálculo de frete, validação de CPF e cartão e pagamento por Pix, cartão e boleto; contribuição na descrição das funcionalidades e da estrutura do sistema |
| **Matheus<br>Dias** | Prototipagem da interface no Figma, visando à organização visual e à facilidade de uso da plataforma; desenvolvimento das telas `Login` e `Cadastro`, com validação de senha em tempo real, código de confirmação e verificação de e-mail (`login.js`, `cadastro.js` e `codigo-confirmacao.js`) |

### 🧩 Resumo das responsabilidades

| Integrante | Função | Telas |
|---|---|---|
| **Gustavo Oliveira da Silva** | Documentador do projeto | Sobre Nós · Contato |
| **João Pedro Perez Bashiyo** | Desenvolvedor U.X | Produto · Carrinho |
| **Kauã Ribeiro Caldeira** | Desenvolvedor Operacional | Home · Entrega · Pagamento |
| **Matheus Silva Dias** | U.I Designer | Login · Cadastro |

## 🔮 Próximos passos

- [ ] Integrar um **back-end** com banco de dados (usuários, produtos e pedidos)
- [ ] Implementar **autenticação real** e envio do código de verificação por e-mail
- [ ] Integrar um **gateway de pagamento** de verdade (Pix, cartão e boleto)
- [ ] Preencher os arquivos de **base** e **componentes** do CSS (reset, tokens, header, footer, botões) e remover estilos repetidos entre as páginas
- [ ] Unificar os scripts do menu mobile (`menu.js` e `home.js` repetem o mesmo código)
- [ ] Completar a pasta `docs/` (padrões de código, link do Figma e divisão de tarefas)
- [ ] Adicionar mais produtos ao catálogo e avaliações dos clientes
- [ ] Criar área do cliente com histórico de pedidos

## 🤝 Como contribuir

1. Faça um **fork** do projeto
2. Crie uma branch para a sua alteração: `git checkout -b minha-melhoria`
3. Faça o commit: `git commit -m "Descrição da melhoria"`
4. Envie para o seu fork: `git push origin minha-melhoria`
5. Abra um **Pull Request**

## 📬 Contato

- 💬 WhatsApp: [falar com a loja](https://wa.link/8gk5db)
- 📸 Instagram: [@diamond_garagerj](https://www.instagram.com/diamond_garagerj)
- ✉️ E-mail: contato@diamondgarage.com

## 📄 Licença

Projeto de caráter acadêmico e educacional. Adicione aqui a licença de sua escolha (por exemplo, MIT).

<div align="center">

DG - DIAMOND GARAGE
</div>
