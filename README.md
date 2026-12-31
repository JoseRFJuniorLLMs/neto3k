# Eirunepe 3K — Simulado SEDUC-AM 2026

Aplicação web mobile-first para preparação ao cargo de Assistente Técnico da SEDUC-AM, com referência à distribuição informada do Edital 01/2026.

## Recursos
- Banco externo em `data/questions.json`, com 803 questões autorais e comentários.
- Simulado com 40 questões: Português 8, Raciocínio Lógico 4, Geo-história do Amazonas 3, Informática 3, Legislação do Amazonas 2 e Conhecimentos Específicos 20.
- Treino completo com 803 questões e feedback imediato.
- Prova cronometrada em 3h30, navegação entre questões, resultado por disciplina.
- Pomodoro 25/5 e histórico local no navegador.
- Layout responsivo e instalação como PWA básica.

## Executar localmente
Sirva a pasta por HTTP (por exemplo, `npx serve .`). O carregamento do JSON via `fetch` não funciona abrindo o HTML diretamente por `file://`.

## Firebase Hosting
1. Instale Firebase CLI: `npm i -g firebase-tools`.
2. Execute `firebase login`.
3. Na pasta do projeto: `firebase use --add` e selecione seu projeto Firebase.
4. Publique com `firebase deploy --only hosting`.

O arquivo `firebase.json` publica os arquivos estáticos. Não há backend nem cobrança de Firestore neste MVP.

## Estrutura
- `index.html`: interface.
- `styles.css`: estilos responsivos.
- `app.js`: lógica de prova, treino, timer e histórico.
- `data/questions.json`: banco de questões.

## Observação pedagógica
Questões elaboradas para estudo com base nos tópicos fornecidos. Não são questões oficiais nem substituem a leitura integral do edital e da legislação vigente. A nota de corte e critérios devem ser confirmados no edital oficial.