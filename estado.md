# Estado — ExperimentalCinema.NET (30-11-2026)

**Objetivo (Paulo):** o site serve para "eu ou uma pessoa como eu podermos entrar pelo cinema experimental adentro e ficarmos a saber tudo".
Site: experimentalcinema.net (Hostinger). Repo: index.html único + en.js. Push em `main` = publicação imediata.

## Feito (versão v.·39, 21-11-2026)
- 18 capítulos do Percurso aprofundados, 40 cineastas, 26 obras, Cronologia (46 datas), Filmoteca (~975 entradas), Pesquisa, ligações cruzadas.
- Navegação: Canal, Percurso, Cronologia, Cineastas, Obras, Conceitos, Filmoteca, Onde ver, Pesquisa.
- Site bilingue PT (base) + EN; `en.js` é a fonte do inglês (ao mudar textos PT, atualizar `en.js`).
- Canal: emissão linear desde 1-1-2026, ciclo de 1h52, grelha "Vanguardas" (Cohl, Ruttmann, Eggeling, Dulac, Vertov), `<video>` HTML5 com ficheiros de archive.org, em silêncio; `?real=1` força modo real.
- Direção "árvore": raízes=Conceitos, tronco=Percurso, ramos=capítulos aprofundados, folhas=Cineastas e Obras.

## Falta / ideias
- Continuar a aprofundar ramos e folhas (mais cineastas e obras).
- Canal: domínio público na UE (70 anos pós-morte de realizador, argumentista, dialoguista e compositor); depois filmes cedidos por realizadores.
- Portugal: capítulo retirado em 18-11; textos em `/mnt/project-files/portugal/`. Sem contactos portugueses por agora.
- Estratégia: https://claude.ai/artifact/UqvhYMFEHg1AjfDTUNKpgz

## Decisões do Paulo
- Sem pull requests: commit e push direto em `main`.
- Sem serviços pagos nem gastos no GitHub.
- Filmoteca: só filmes pertinentes (restantes em lista secundária); ligações oficiais/domínio público primeiro, outras como "YouTube (não oficial)" com aviso.
- Não ler PDFs digitalizados antes de OCR (textos em `/mnt/project-files/texto/`).
- Claude vai buscar as fontes sozinho; só pede quando um site bloqueia.
- Português de Portugal; conversas curtas; perguntar antes de criar tarefas agendadas.
- Este projeto trata só do conteúdo; o que é comum aos 7 sites vai para «Gestão dos Sites».
- Caixa comum: aquiaolado/asfeiras, ramo `fonte`, `docs/comum/caixa/` (ler no início de cada tarefa).
- REGRA DO PORTÁTIL (1-12-2026, Paulo): no computador dele, os projetos só mexem em `C:\Users\aquia\Desktop\Sites` (podem criar, mudar e organizar pastas e ficheiros e correr scripts lá dentro). Fora dela não mexem em nada, exceto a pasta «scraper de cearte» enquanto as tarefas a usarem no sítio atual.
- Se mudarem algo que outros projetos usem (mover ou renomear pastas, mudar caminhos, criar tarefas), deixam aviso curto na caixa comum a dizer o que mudou; antes de mexer, leem a caixa.

## Nota técnica
O contentor cloud não chega a archive.org nem ao site; verificar via agente web-fetch. Usar `?nocache=...` para ver a versão nova.
