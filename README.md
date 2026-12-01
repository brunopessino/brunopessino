<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Bruno Pessino · Desenvolvedor Full Stack" />
</p>

<p align="center">
  <img src="./assets/disponivel.svg" alt="Disponível para vagas: Full Stack, Front-end ou Back-end" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/brunopessino"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:brunopessino.dev@gmail.com"><img src="https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" /></a>
</p>

<p align="center">
  Crio sistemas web completos, do front-end ao back-end, para resolver problemas reais de pessoas e negócios.<br />
  Já coloquei no ar uma <b>loja online com API, banco de dados e pagamentos</b> e a <b>plataforma de Natal de um projeto social</b>, em React e TypeScript, com 90 testes automatizados.
</p>

---

## 🚀 Projetos em destaque

### 🎄 Apadrinhamento MK 2.0 · plataforma de Natal do Meu Kantinho Centro de Cultura

Plataforma de apadrinhamento de Natal de um projeto social de música no Rio de Janeiro. As pessoas escolhem um participante no catálogo e se comprometem a presenteá-lo; a equipe acompanha tudo por um painel. **Reescrevi do zero** a versão de 2025 e está **no ar, em uso na campanha de 2026**. Trabalho voluntário.

<table>
<tr>
<td width="55%" valign="top">
<a href="https://natal-meukantinho.netlify.app"><img src="https://raw.githubusercontent.com/brunopessino/apadrinhamento-mk-2.0/main/docs/portfolio/home.png" alt="Página inicial do Apadrinhamento MK 2.0" /></a>
</td>
<td width="45%" valign="top">

- ⚛️ **React 19 + TypeScript (strict)**, Vite e Tailwind CSS
- 🔒 **Apadrinhamento atômico:** transação no Firestore + Security Rules; com duas confirmações ao mesmo tempo, só uma é aceita
- 🛡️ **Privacidade por design:** dados públicos e privados separados
- 🧑‍💼 **Painel `/admin`** com perfis de acesso, relatórios em Excel/CSV e histórico de auditoria
- 📥 **Importação do Google Forms** com detecção de duplicados e fotos ligadas a cada pessoa
- 🧪 **90 testes automatizados:** Vitest, Testing Library, Playwright e Firebase Emulator
- 📱 Responsivo de 320 a 1920 px, com acessibilidade (meta WCAG 2.2 AA)

</td>
</tr>
</table>

<a href="https://natal-meukantinho.netlify.app"><img src="./assets/buttons/ver-site.svg" alt="Ver site" /></a>
<a href="https://github.com/brunopessino/apadrinhamento-mk-2.0"><img src="./assets/buttons/codigo-2-0.svg" alt="Código da versão 2.0" /></a>
<a href="https://github.com/brunopessino/apadrinhamento-mk"><img src="./assets/buttons/codigo-2025.svg" alt="Código da versão 2025" /></a>

<details>
<summary><b>Telas e tecnologias</b></summary>
<br />

| Catálogo | Painel administrativo |
|---|---|
| <img src="https://raw.githubusercontent.com/brunopessino/apadrinhamento-mk-2.0/main/docs/portfolio/catalogo.png" alt="Catálogo" /> | <img src="https://raw.githubusercontent.com/brunopessino/apadrinhamento-mk-2.0/main/docs/portfolio/admin-painel.png" alt="Painel administrativo" /> |

React 19 · TypeScript · Vite · Tailwind CSS · Firebase (Auth, Firestore, Storage, Security Rules) · Vitest · Testing Library · Playwright · Netlify

> Imagens feitas no modo de demonstração, com nomes e fotos fictícios.

</details>

<br />

<table>
<tr>
<td width="50%" valign="top">

### 🛒 Natural do Russo
**Sistema de pedidos online · full stack**

Loja online, painel administrativo e API, tudo feito por mim.

- 🧾 Carrinho e checkout em 4 etapas, com frete por bairro
- 💠 **PIX gerado no navegador** no padrão do Banco Central (BR Code/EMV + CRC16)
- 📊 Painel do dono com dashboard, atualização automática e alerta sonoro de pedido novo
- 🔐 API REST em Node.js e Express, com login por JWT e senhas com bcrypt
- 💳 Integração com Mercado Pago (Checkout Pro + webhook) pronta no código

<a href="https://naturaldorusso.netlify.app"><img src="./assets/buttons/ver-loja.svg" alt="Ver loja" /></a>
<a href="https://painel-naturaldorusso.netlify.app"><img src="./assets/buttons/ver-painel.svg" alt="Ver painel" /></a>
<a href="https://github.com/brunopessino/natural-do-russo-frontend"><img src="./assets/buttons/codigo-front-end.svg" alt="Código do front-end" /></a>
<a href="https://github.com/brunopessino/natural-do-russo-backend-public"><img src="./assets/buttons/codigo-api.svg" alt="Código da API" /></a>

<details>
<summary><b>Tecnologias</b></summary>
<br />

HTML · CSS · JavaScript puro · Fetch API · Node.js · Express · MySQL (7 tabelas) · TiDB Cloud com TLS · JWT · bcrypt · Multer · Mercado Pago · Netlify · Render

</details>

</td>
<td width="50%" valign="top">

### 🩺 DiagnoPC
**Sistema especialista · projeto acadêmico UVA**

Faz a triagem de problemas comuns de computador com perguntas de sim, não e não sei, e explica cada conclusão.

- 🧠 Motor de inferência em **Python**, baseado em regras, com encadeamento para frente
- 🖥️ Versão no terminal e **interface web**, as duas usando o mesmo motor
- ✅ **Testes automatizados** (unittest) para todos os cenários do projeto

<a href="https://github.com/brunopessino/DiagnoPC"><img src="./assets/buttons/ver-codigo.svg" alt="Ver código" /></a>

</td>
</tr>
</table>

---

## 🎨 Design de interfaces (Figma)

### 👕 NEND · aplicativo de loja virtual de moda
**Projeto acadêmico · UVA · UI/UX no Figma**

Projeto completo de um app de loja virtual, do zero até o protótipo de alta fidelidade.

- 🧭 Processo de UX: identidade da marca, moodboard, sitemap e guia de estilos
- ✏️ Wireframes de baixa e de alta fidelidade
- 📱 Mais de 20 telas: splash, login, cadastro, feed, categorias, favoritos, carrinho, produto, pesquisa, perfil e compra
- 🎨 Estilos de texto e de cores organizados e grid de 4 colunas

<a href="https://www.figma.com/design/K6nGJAzFVVc8dFozzda0nF/NEND"><img src="./assets/projetos/nend-telas.png" alt="Telas do app NEND no Figma" width="100%" /></a>

<a href="https://www.figma.com/design/K6nGJAzFVVc8dFozzda0nF/NEND"><img src="./assets/buttons/ver-no-figma.svg" alt="Ver no Figma" /></a>

---

## 🛠️ Tecnologias

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,tailwind,vite,nodejs,express&perline=9" alt="Front-end e back-end" /><br />
  <img src="https://skillicons.dev/icons?i=python,mysql,firebase,git,github,vscode,netlify,figma&perline=8" alt="Banco de dados e ferramentas" />
</p>

---

## 🎓 Formação

| Curso | Instituição | Situação |
|---|---|---|
| Engenharia de Software | Universidade Veiga de Almeida (UVA) | 4º período · conclusão prevista em 2029 |
| Desenvolvimento Full Stack | Mate Academy | Cursando |

Também tenho experiência com **suporte de TI** (Service Desk N1, Microsoft 365 e suporte remoto), que me ensinou a entender o problema do usuário antes de pensar na solução.

---

## 📫 Vamos conversar?

Se você está contratando ou quer trocar uma ideia sobre algum projeto, me chama no
[LinkedIn](https://linkedin.com/in/brunopessino) ou pelo e-mail **brunopessino.dev@gmail.com**.

<p align="center">
  <img src="./assets/footer.svg" width="100%" alt="Obrigado pela visita!" />
</p>
