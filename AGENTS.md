# AGENTS.md

## Regra permanente - estrutura unica e economia de disco

- Uma unica pasta local por projeto. Reutilize o checkout existente e use branches do Git dentro dele; nao crie clones, worktrees ou pastas auxiliares (DEV, MAIN, integracao, homologacao, trabalho de agente) sem autorizacao humana. Remova qualquer worktree auxiliar ao concluir, depois de confirmar que os commits estao no remoto.
- Antes de criar arquivo ou pasta, verifique se ja existe equivalente. Nao versione dependencias, caches, builds, capturas, videos, logs ou resultados descartaveis.
- Retencao: logs, prints, videos, traces e relatorios de teste sao descartaveis; gere-os fora do codigo versionado, preserve apenas a evidencia exigida por defeito aberto e apague o restante ao concluir a tarefa. Builds e instaladores antigos nao ficam acumulados.
- Exclusao segura: o que for dispensavel vai para a Lixeira do Windows, nunca para exclusao permanente; nao use `Remove-Item -Recurse -Force` nem `git clean -fdx` de forma indiscriminada e nao esvazie a Lixeira. Antes, confira `git status`, commits nao enviados, stashes e processos ativos.
- Coordenacao: varios agentes podem compartilhar o mesmo checkout. Confira `git status` e os processos antes de editar ou limpar, nao reverta nem apague alteracoes que nao sejam suas, faca commit somente dos proprios arquivos e nao encerre processos que voce nao iniciou.
- Esta regra vale para todos os agentes, IAs e automacoes; nao pode ser flexibilizada sem autorizacao humana.