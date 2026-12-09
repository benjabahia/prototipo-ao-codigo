# prototipo-ao-codigo

Uma skill do Claude para transformar um protótipo aprovado no Claude Design em uma tela de verdade, igual ao desenho, usando prompts em etapas para o Claude Code ou o Cowork.

## O que ela faz

1. Pergunta só o que falta saber do projeto (tecnologia, repositório, comandos de teste, quem acessa a tela, componentes que já existem).
2. Monta o protótipo no Claude Design e anota cada decisão que você toma.
3. Depois de aprovado, você tira um print de cada estado (normal, escuro, celular, carregando, erro, vazio).
4. Gera um arquivo com uma sequência de prompts, seguindo SDD (spec primeiro) e TDD (Red, Green, Refactor), cada um com modelo, esforço e prints a anexar.
5. A cada relatório do Claude Code, as divergências entre o protótipo e o código real são decisão sua: o Claude explica as opções e recomenda, e você escolhe.

## Como usar

Copie o arquivo `SKILL.md` para criar a skill no Claude. Onde adicionar a skill depende da sua conta e da sua organização, então confira nas configurações do Claude. Depois, numa conversa nova, escreva algo como:

> Use a skill prototipo-ao-codigo. Quero criar a tela X do app Y. O código é em React e Tailwind, está em tal pasta, e os testes rodam com tal comando.

## Origem

Nasceu de uma tarefa real em que a tela implementada ficou idêntica ao protótipo. O fluxo foi generalizado para funcionar em outros projetos.
