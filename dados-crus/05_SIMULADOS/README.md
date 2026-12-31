# Simulado SEDUC/AM — Assistente Técnico

Simulado autoral para Eirunepé baseado no Edital 01/2026. Contém 40 questões de cinco alternativas e 60 pontos. São 20 questões gerais de peso 1 e 20 específicas de peso 2.

## Fazer a prova

Abra simulado.html no navegador. O arquivo funciona localmente e mostra a correção comentada depois que todas as questões forem respondidas. O botão Exportar respostas gera um JSON da tentativa.

## Arquivos

- simulado.json contém os dados completos do simulado, incluindo alternativas, gabarito, explicações e pesos.
- simulado.html é a versão interativa independente.
- importar-firestore.mjs grava o simulado no Cloud Firestore quando executado explicitamente.
- package.json lista a dependência usada pelo importador.

## Gravar no Cloud Firestore

O importador pressupõe um ambiente Node.js já configurado para usar o Firebase Admin SDK no projeto desejado. Ele não foi executado durante a preparação do material.

Na pasta do simulado, instale as dependências com o comando abaixo.

    npm install

Informe no ambiente a variável FIREBASE_PROJECT_ID com o identificador do seu projeto Firebase. Depois execute o comando abaixo.

    npm run importar -- --confirmar

O importador cria o documento simulados/seduc-am-assistente-tecnico-eirunepe-01 e os documentos q01 a q40 na subcoleção questoes. A operação de criação falha se os documentos já existirem. Ela não substitui documentos existentes.

Os dados do documento principal incluem título, versão, duração, pontuação máxima e nota mínima de referência. Cada questão inclui disciplina, tema, enunciado, alternativas, resposta correta, explicação, bloco e peso.

Se o aplicativo usar outro modelo de dados, adapte os nomes dos campos ao modelo existente antes da importação. O JSON também pode ser utilizado diretamente pelo aplicativo.

## Referência

Edital e anexos no portal da SEDUC/AM e no site da Fundação Cesgranrio. O simulado é independente e não contém questões oficiais da banca.

Documentação do Firestore

https://firebase.google.com/docs/firestore/manage-data/add-data

https://firebase.google.com/docs/admin/setup
