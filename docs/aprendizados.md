# Aprendizados

O edit.r está arquivado. Aqui fica por que ele existiu, o que ele virou e o que segue para o sucessor, o puppet.

## Origem

O primeiro edit.r foi minha primeira experiência criando um editor de texto, ou melhor, uma IDE. Um tempo depois arquivei aquele projeto e criei este com o mesmo nome, em homenagem.

Este nasceu de um problema bem específico: quando saía do PC, eu perdia o controle do que minhas IAs estavam fazendo. Na academia vinha uma ideia e eu não conseguia pedir para a IA fazer. Anotava no WhatsApp, chegava em casa e nem sempre dava para fazer, porque o projeto estava em outra máquina.

Descobri o controle remoto do Claude Code, mas queria controle total: funcionalidades específicas como ouvir a resposta da IA, temas, ver os arquivos do projeto e muito mais.

## O que ele virou

Em quatro semanas, de 17/10 a 12/11/2026, foram 546 commits, 137 pull requests, cerca de 75 mil linhas de TypeScript e um README de 755 linhas.

Além de conduzir as conversas, o painel ganhou editor de arquivos com abas em grupos, terminal, git, worktrees, GitHub, busca nos arquivos, ditado (Whisper), leitura em voz alta (Piper), notificações push, PIN, várias máquinas, sincronização de configuração, WakaTime, tarefas, protótipos e um app de PC em Electron.

## O pato

O pato nada, anda na terra e voa, mas faz tudo mais ou menos. Um pato de verdade não deve ser tão ruim assim nessas coisas; é só uma analogia. Aprendendo cada vez mais sobre IA e sobre como eu gosto de trabalhar com ela, percebi que o edit.r tinha virado um pato: um faz-tudo, com funcionalidade demais.

Software que faz tudo cobra caro:

- Fica difícil de manter, porque cada funcionalidade nova esbarra nas outras.
- Codar à mão fica quase impossível, e o projeto fica refém da IA.
- A dor que originou o projeto, controlar as IAs de longe, divide atenção com todo o resto.

## O que segue para o puppet

O puppet volta às origens: controlar as IAs remotamente, de vários aparelhos, com foco exclusivo no controle das conversas.

- Fica: o PC executa e os outros aparelhos controlam.
- Fica: o painel não se prende a um agente.
- Sai: tudo o que não é conversa, como editor, terminal, git e explorador de arquivos.
- Muda: a codebase, que nasce limpa e pequena o bastante para ser mantida à mão.
