<p align="center">
  <img src=".github/logo.svg" width="480" alt="Portfólio · Lucas Volpe">
</p>

# Portfólio · Lucas Volpe

Portfólio de Lucas Volpe, suporte de TI em São Paulo (hardware, redes e JavaScript). Tem uma topologia de rede que se conecta no scroll e um PC montado peça por peça na seção de projetos.

## Stack

- Next.js (App Router) com TypeScript
- Tailwind CSS
- GSAP (ScrollTrigger e SplitText) e Lenis
- Deploy na Vercel

## Arquitetura

- `app/`: páginas e layout
- `components/`: seções e animações do site
- `content/`: todos os textos (perfil, projetos e skills), editáveis sem mexer nos componentes
- `public/`: foto e currículo

## Comandos

| Comando | Para que serve |
| :-- | :-- |
| `npm install` | instala as dependências |
| `npm run dev` | sobe o site em http://localhost:3000 |
| `npm run build` | gera a versão de produção |
| `npm run lint` | checa o código |
