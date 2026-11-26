# 🥐 Hi & Hello — Bakery & Café (Padaria Tech)

Projeto web desenvolvido em dupla para o curso **Técnico em Desenvolvimento de Sistemas**. A aplicação apresenta a identidade visual, a história da marca, os produtos e o sistema de pedidos de uma padaria e cafeteria fictícia localizada na Zona Sul de São Paulo, contando com catálogo interativo, carrinho de compras e fluxo de autenticação de usuários.

🔗 **Acesse o projeto online:** https://web.app

---

## ✨ Funcionalidades e Páginas do Sistema

* **Página Inicial (`index.html`):**
  * **Cabeçalho Fixo:** Menu com efeito *glassmorphism* (`backdrop-filter: blur`) e menu hambúrguer responsivo para celulares.
  * **Hero Section em Vídeo:** Vídeo de abertura em tela cheia com camada de contraste e chamada institucional.
  * **Apresentação e Vitrine de Destaques:** Seção da fachada e galeria em formato vertical (9:16) com vídeos dos produtos favoritos da casa (*Sky Dream*, *Bonjur* e *HI & HELLO*).
  * **Categorias e Rodapé:** Atalhos por categoria, seção de integração com o Instagram e informações de endereço e horário de funcionamento.
* **Sobre Nós / Nossa História:**
  * Página institucional contando a trajetória da padaria e destacando os pilares e diferenciais de qualidade do estabelecimento.
* **Cardápio Digital Interativo:**
  * Catálogo dividido em 6 categorias: *Pães*, *Tapiocas*, *Salgados*, *Doces*, *Bebidas* e *Especialidades da Casa*.
  * **Modal de Detalhes:** Janela interativa que exibe foto ampliada, descrição e valor de cada produto ao clicar no card.
  * **Carrinho e Controle de Acesso:** Contador dinâmico de itens e modal de bloqueio que solicita login ou cadastro antes de adicionar produtos ao carrinho.
* **Autenticação (`Login` e `Cadastro`):**
  * Tela de cadastro em duas colunas dividida entre *Dados Pessoais* e *Segurança*.
  * Tela de login com opção de mostrar/ocultar senha, recuperação de acesso e alertas visuais de validação.

---

## 🎨 Identidade Visual e Estilização

O design utiliza variáveis CSS (`:root`) para manter a consistência visual em todas as telas, inspirada no ambiente de cafeterias artesanais:
* **Paleta de Cores:** Tons terrosos e aconchegantes (`#3e2723` café escuro, `#6f4e37` marrom, `#fff8f0` creme claro) combinados com laranja vibrante (`#ff7802`) nos destaques.
* **Tipografia:** Combinação das fontes *Fraunces* (serifada, para títulos) e *Inter* (sem serifa, para leitura e botões).
* **Layout Responsivo:** Estrutura desenvolvida com **CSS Grid**, **Flexbox** e *Media Queries* adaptadas para desktop, tablets e smartphones.

---

## 🛠️ Tecnologias Utilizadas

* **Front-end:** HTML5, CSS3 e JavaScript (manipulação de DOM, controle de modais e lógica do carrinho).
* **Hospedagem e Deploy:** Firebase Hosting (`cantina-tech`).

---

## 🚀 Como rodar o projeto localmente

1. Clone este repositório:
   ```bash
   git clone https://github.com
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd NOME-DO-REPOSITORIO
   ```
3. Abra o arquivo `index.html` no seu navegador ou utilize a extensão **Live Server** no VS Code.

---

## 👥 Autores

Projeto desenvolvido em colaboração por:

* **Yago Pereira Martins** — [GitHub](https://github.com/flofli6621)
* **Kauã Heitor Carvalho Rocha** — [GitHub](https://github.com/kauaheitork-bit)
