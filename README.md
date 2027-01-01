# Dark List

Gerenciador de tarefas minimalista em tema escuro, construído como **Progressive Web App (PWA)** usando apenas HTML, CSS e JavaScript puro — sem frameworks.

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA" />
  <img src="https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow?style=flat-square" alt="Status: Em desenvolvimento" />
</p>

## Sobre o projeto

A **Dark List** nasceu com o objetivo de consolidar fundamentos de desenvolvimento web na prática — manipulação do DOM, gerenciamento de estado, acessibilidade básica e arquitetura offline-first — antes de avançar para frameworks como React e Next.js.

## Funcionalidades

### Já implementado
- Criação de tarefas com geração de ID único via `crypto.randomUUID()`
- Envio rápido pelo teclado (`Enter`)
- Marcar e desmarcar tarefas como concluídas
- Edição inline de tarefas
- Exclusão e filtragem de itens
- Tema escuro minimalista
- Estrutura base de PWA (`manifest.json` e `sw.js`)

### Próximos passos (Roadmap)
- [ ] Persistência de dados com `localStorage`
- [ ] Busca de tarefas em tempo real
- [ ] Reordenação de itens via *drag-and-drop*
- [ ] Ajustes finais de instalação/cache do Service Worker

## Decisões técnicas

- **Vanilla JS em vez de framework:** foco em entender o ciclo de atualização do DOM e eventos do navegador sem abstrações prontas.
- **PWA (`manifest.json` + `sw.js`):** permitir uso leve no celular e no desktop com experiência próxima à de um app nativo.
- **`crypto.randomUUID()`:** evitar colisões de IDs que costumam acontecer ao usar apenas índices de array ou `Date.now()`.

## Como executar localmente

1. Clone este repositório:
   ```bash
   git clone [https://github.com/SEU-USUARIO/dark-list.git](https://github.com/samreis007/dark-list.git)