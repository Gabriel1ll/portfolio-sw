# Georgy Portfolio - Landing Page em Vue.js

## 📋 Descrição
Landing page profissional de portfólio desenvolvida em Vue.js com design moderno minimalista, tema escuro/claro alternável e todas as seções solicitadas.

## 🎨 Design
- **Tema**: Moderno Minimalista com Tech Elegance
- **Cores Primárias**: Preto (#0a0e27) com acentos em Ciano (#00d4ff)
- **Tipografia**: Montserrat (títulos) + Inter (corpo)
- **Tema Alternável**: Dark/Light com persistência em localStorage

## 📦 Componentes Implementados

### Header.vue
- Logo "Georgy"
- Navegação responsiva (desktop e mobile)
- Botão de alternância de tema
- Menu mobile com hamburger button

### HeroSection.vue
- Imagem circular com gradiente
- Nome "DOUGLAS DEVID"
- Profissão "Data Sorcerer"
- Descrição profissional
- Botão CTA "Contato"

### AboutSection.vue
- Seção "Sobre Mim"
- Descrição profissional em dois parágrafos
- Botão "Download Resumo"

### ServicesSection.vue
- 5 cards de serviços:
  - Data Analytics & Visualization
  - Predictive Analytics
  - Natural Language Processing
  - AI Chatbots
  - Machine Learning
- Hover effects com sombra e borda colorida

### ProjectsSection.vue
- Galeria de projetos com 5 exemplos
- Filtros por categoria (All, Machine Learning, NLP, Power BI, AI/LLMs, Spatial Data Science)
- Cards com imagem, título, tags e categoria
- Overlay ao hover

### ContactSection.vue
- Formulário com campos:
  - Nome
  - Email
  - Serviço (select)
  - Mensagem (textarea)
- Botão "Get in Touch"
- Informações de contato (email)

### Footer.vue
- Copyright com ano dinâmico
- Links sociais (LinkedIn, Twitter, Facebook, Instagram)

## 🚀 Como Rodar

```bash
cd /home/ubuntu/georgy-portfolio
npm run dev
```

O servidor estará disponível em: http://localhost:5175

## 📱 Responsividade
- Mobile-first design
- Breakpoints em 768px para tablet/desktop
- Menu mobile com hamburger button
- Imagens responsivas

## 🎯 Funcionalidades
- ✅ Navegação suave (smooth scroll)
- ✅ Alternância de tema (dark/light)
- ✅ Formulário de contato
- ✅ Filtros de projetos
- ✅ Hover effects e transições suaves
- ✅ Tipografia profissional
- ✅ Design moderno e elegante

## 📂 Estrutura de Arquivos
```
src/
├── components/
│   ├── Header.vue
│   ├── HeroSection.vue
│   ├── AboutSection.vue
│   ├── ServicesSection.vue
│   ├── ProjectsSection.vue
│   ├── ContactSection.vue
│   └── Footer.vue
├── App.vue
├── main.js
└── style.css
```

## 🎨 Paleta de Cores
- Background: #0a0e27 (dark) / #ffffff (light)
- Foreground: #ffffff (dark) / #0a0e27 (light)
- Accent: #00d4ff
- Card: #1a1f3a (dark) / #f5f5f5 (light)
- Border: #2a2f4a (dark) / #e0e0e0 (light)

## 📝 Próximos Passos Sugeridos
1. Adicionar imagens reais do perfil e projetos
2. Integrar backend para envio de formulário
3. Adicionar animações ao scroll (AOS - Animate On Scroll)
4. Implementar validação de formulário
5. Adicionar links reais para projetos e redes sociais
