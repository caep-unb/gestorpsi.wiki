# Resumo
- Inicialmente contribuímos no [repositório do Caep](https://github.com/caep-unb/gestorpsi), dando prosseguimento ao desenvolvido pela equipe anterior do Lappis. Focamos em melhorar os testes (não existiam testes de integração até então), caso contrário a atualização de versões de pacotes seria perigosa (quase impossível);
- Após interagirmos com o Tiago, principal desenvolvedor do GestorPSI, decidimos que seria interessante contribuir com o [repositório oficial](https://github.com/gestorpsi/gestorpsi). Após algumas reuniões alinhamos com ele os próximos passos que tomaríamos, principalmente a respeito das contribuições já feitas no repositório do CAEP;
- Começamos então uma etapa de migração das contribuições presentes no repositório do CAEP (principalmente de configuração, refatorações e testes), de modo que atualmente o GestorPSI conte com três _apps_ testados (por nós do Lappis);
- Nosso foco nesse momento é então: continuar o teste de mais _apps_; implantar o GestorPSI do repositório oficial para que seja usado pelo CAEP (a versão atual usa o repositório do CAEP); e migrar a versão do Django utilizado pelo GestorPSI.

# Lista de atividades
- [x] Consertar build do GestorPSI oficial 
> A build do GestorPSI estava com alguns problemas, como o uso de pacotes descontinuados, scripts quebrados, entre outras coisas. Com certo esforço, deixamos a _build_ do GestorPSI funcional e implantamos integração contínua.

- [x] Alinhar tarefas com o pessoal de MES
> Um time de uma disciplina da UnB-FGA está contribuindo com o GestorPSI oficial. Alinhamos com eles, e nesse momento eles já tem tarefas alocadas (principalmente refatorações, _clean code_ e testes).

- [ ] Escrita de testes
> Embora já tenhamos testados três _apps_, ainda não é suficiente para fazer a atualização de versão de maneira segura.

- [ ] Implantar o GestorPSI oficial no repositório do CAEP
> Estamos esperando um momento de maior estabilidade do GestorPSI antes de implantarmos para o CAEP. Com a escrita dos novos testes estamos descobrindo mais _bugs_ e pontos de melhora do servidor. Essa tarefa não dura muito tempo, contudo, não vemos como positivo dar foco nisso agora.