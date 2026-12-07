# Prumo QA / instaladores oficiais

Este repositorio distribui os instaladores e os arquivos SHA-256 do Prumo QA. O codigo-fonte permanece em um repositorio privado separado.

Baixe os instaladores pela [pagina de releases](https://github.com/AnaPLysyk/Prumo-QA-Releases/releases) ou pelo [site oficial](https://prumo-qa-docs.onrender.com/).

Confira o SHA-256 antes de instalar. O checksum verifica integridade; o estado de assinatura informado nas notas de cada versão.


## Regra permanente - estrutura unica e economia de disco

- E proibido criar clones, worktrees, pastas, arquivos, backups, scripts ou artefatos duplicados ou alem do estritamente necessario. Reutilize o repositorio, os componentes, testes e a estrutura existentes; mantenha uma unica copia de trabalho por projeto.
- Antes de criar qualquer arquivo ou pasta, verifique se ja existe equivalente. Excecoes temporarias indispensaveis devem ter finalidade definida, ficar fora do codigo versionado quando apropriado e ser removidas ao concluir a tarefa.
- Nao versione dependencias instaladas, caches, builds, capturas, videos, logs ou resultados descartaveis; preserve somente evidencias exigidas, fontes, configuracoes, lockfiles e dados necessarios.
- Antes de limpar, confira Git status, branches/remotos, commits locais, stashes e arquivos nao rastreados; nunca descarte trabalho unico, dados, configuracoes ou evidencias obrigatorias. Nao use limpeza global forcada.
- A revisao final de cada entrega deve conferir duplicidades e residuos temporarios, remover apenas o que for comprovadamente dispensavel e informar pendencias. Esta regra vale para todos os agentes, IAs e automacoes; nao pode ser flexibilizada sem autorizacao humana.
