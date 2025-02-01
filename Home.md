# Bem vindo ao SONIC2
Este é o cluster de alto desempenho do laboratório SPEED do DCC/UFMG. Nele temos máquinas com diversas configurações para uso coletivo por meio do sistema slurm. Nesta página temos explicações completas do que está disponível para uso, assim como uma seção too long, didn’t read (TLDR) com informações resumidas para uso imediato do cluster.

Também temos um [FAQ](user/faq.md) com material recente. Favor ler as dúvidas existentes caso tenha problemas. Naturalmente, por mais que tentemos, haverão gaps de informações nesta documentação, assim como possíveis problemas não recorrentes. Neste caso, pode-se pedir ajuda no grupo do Telegram, tentando se atentar a algumas [recomendações de etiqueta de perguntas](user/perguntas.md)

## Caindo de Paraquedas
 - [Acessando o cluster](start/acesso.md)
 - [Quick Start](start/quick-start.md)

## Entendendo um Pouco Mais
 - [Como funciona?](user/como-funciona.md)
 - [Como submeter jobs](user/submissao-slurm.md)
 - [Storage](user/storage.md)
 - [Gerenciando dependências](user/gerencia-de-deps.md)

## Tópicos Avançados
 - [Prioridade de fila](user/prioridade-de-fila.md)
 - [Referência de filas](user/filas-atual.md)
 - [Referência de máquinas](user/nodes.md)
 - [Estatísticas de uso](management/stats.md)

## Favor, Ler Antes...
 - [FAQ](user/faq.md)
 - [Fazendo perguntas](user/perguntas.md)

# Management
Essa é a parte de gerenciamento do cluster. Nela estão as etapas necessárias para montar o cluster do zero, ou fazer manutneção no mesmo. Se você não está prestando manutenção no cluster, não precisa ler nada daqui para baixo.

 - [Arquitetura](Architecture)
 - [Management Nodes]()
 - [Login Nodes]()
 - [NFS Nodes]()
 - [Compute Nodes]()

# TODO List:
 - [ ] alexandria1
   - [ ] Adicionar mais SSDs/HDDs
   - [ ] Formatar Rocky 9.5
   - [ ] Configurar IP
   - [ ] Instalar zfs
   - [ ] Instalar NFS
   - [ ] Configurar LDAP
   - [ ] Formatar /dfs/scratch com raid-z
   - [ ] Implementar quotas em scratch
   - [ ] Bloquear acesso de users via ssh (apenas admin), e outros serviços
   - [ ] Formatar /dfs/etc
   - [ ] Mover config files globais para /dfs/etc

 - [ ] ostia1
   - [ ] Formatar Rocky 9.5
   - [ ] Configurar IP
   - [ ] Configurar LDAP
   - [ ] Montar /dfs/etc
   - [ ] Criar local cache para /dfs/etc
   - [ ] Resolver links para /dfs/etc
   - [ ] Montar /dfs/scratch
   - [ ] Criar local cache para /dfs/scratch (precisa?)
   - [ ] Instalar slurm client

 - [ ] roma1
   - [ ] Formatar Rocky 9.5
   - [ ] Configurar IP
   - [ ] Configurar LDAP
   - [ ] Montar /dfs/etc
   - [ ] Criar local cache para /dfs/etc
   - [ ] Resolver links para /dfs/etc
   - [ ] Instalar slurm


 - [ ] gorgonas
   - [ ] Escolher uma gorgona vitima para testes
   - [ ] Formatar Rocky 9.5
   - [ ] Configurar LDAP
   - [ ] Montar /dfs/etc
   - [ ] Criar local cache para /dfs/etc
   - [ ] Resolver links para /dfs/etc
   - [ ] Montar /dfs/scratch
   - [ ] Criar local cache para /dfs/scratch (precisa?)
   - [ ] Instalar slurm client



