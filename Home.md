Welcome to the sislegis-app wiki!


# Comandos úteis para o ambiente de desenvolvimento

## Criação do logger do JBOSS

Criamos uma categoria de Logger para o sislegis chamada 'br.gov.mj.sislegis'. Para criá-la execute os seguintes comandos:

`./jboss-cli.sh -c /subsystem=logging/file-handler=sislegisfile:add(level=INFO, file={"relative-to"=>"jboss.server.log.dir", "path"=>"sislegis.log"}, append=false, autoflush=true)`

`./jboss-cli.sh -c /subsystem=logging/logger=br.gov.mj.sislegis:add(use-parent-handlers=false,handlers=\["sislegisfile"\])`

No código java utilize:

`Logger.getLogger("br.gov.mj.sislegis").log(Level.FINE, "Buscando dados da sessão do plenario");`