# Everest Kitchen Music Pack — Releases

Distribuição pública do módulo de músicas para Foundry VTT 13. O código de desenvolvimento e seu histórico ficam em um repositório privado; os arquivos incluídos no pacote de distribuição são públicos.

## Instalar e atualizar

No Foundry, abra **Add-on Modules → Install Module** e informe:

```text
https://github.com/IgorFmatheus/everest-kitchen-music-releases/releases/latest/download/module.json
```

Ative o módulo no mundo e importe as playlists do compêndio. Para instalações antigas, reinstale pelo novo manifesto para trocar o endereço de atualização; as playlists dos mundos permanecem salvas.

As releases incluem o manifesto, o ZIP com áudios e compêndio, e SHA256SUMS.txt.

## Automação

O workflow consulta a tag estável mais recente do repositório privado a cada 30 minutos (o GitHub pode atrasar tarefas agendadas). Também pode ser executado em **Actions → Publicar pacote do repositório privado → Run workflow**, opcionalmente informando a tag. Versões já publicadas são ignoradas, sem baixar os áudios. Rascunhos interrompidos podem ser reexecutados. Tags novas devem usar versões novas.

Uma deploy key SSH somente leitura do repositório de origem fica no secret SOURCE_SSH_KEY deste repositório. Ela serve apenas para obter o código e os objetos LFS; a publicação usa o GITHUB_TOKEN temporário deste repositório público. Não inclua tokens no manifesto nem habilite eventos de pull request neste workflow.

O GitHub pode desativar agendamentos em repositórios públicos sem atividade por 60 dias; reative o workflow ou use Run workflow nesse caso.
