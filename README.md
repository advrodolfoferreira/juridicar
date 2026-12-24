# Juridicar (piloto)

Painel para acompanhar processos públicos do TJSP: situação, datas para resposta, calendário, andamentos, decisões e resumo.

> **Aviso legal:** uso apenas informativo. Os dados podem ter erro ou atraso. A plataforma não garante a veracidade deles e, na medida permitida em lei, não responde pelo uso que se faça deles. O correto é consultar os sites oficiais (TJSP e DJEN) e os autos, que prevalecem. Veja [Termo de uso e aviso legal](#termo-de-uso-e-aviso-legal).

## Instalação (cerca de 10 minutos)

### 1. Planilha e Apps Script
1. Crie uma planilha Google nova e abra **Extensões > Apps Script**.
2. Apague o conteúdo do editor, cole o arquivo `Codigo.gs` e salve.
3. Selecione a função **configurar** e clique em **Executar**. Autorize o acesso.
4. Copie o **código de acesso** que aparece em "Registro de execução".
5. Clique em **Implantar > Nova implantação > App da Web**. Em "Executar como", escolha **Eu**; em "Quem pode acessar", **Qualquer pessoa**.
6. Copie o endereço que termina em `/exec`.

Ao alterar o código depois, use **Implantar > Gerenciar implantações > Editar > Nova versão**, para manter o mesmo endereço.

### 2. Página no GitHub
1. Abra o `index.html` em um editor de texto, procure `const API_URL=''` e cole entre as aspas o endereço que termina em `/exec`. O e-mail de contato já está em `const CONTATO`: ele aparece no aviso de privacidade e recebe as respostas dos avisos por e-mail.
2. No GitHub, crie um repositório público e envie para a raiz os arquivos da tabela abaixo (**Add file > Upload files**).
3. Em **Settings > Pages**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`. Salve e aguarde alguns minutos: o endereço da página aparece no mesmo lugar.
4. Abra a página e clique em **Entrar com código**. Use o código que `configurar` mostrou. Em **Conexão**, você pode trocá-lo por um seu.

| Arquivo | Para que serve | Onde vai |
|---|---|---|
| `index.html` | a página | repositório (obrigatório) |
| `README.md` | estas instruções | repositório |
| `LICENSE` | direitos reservados | repositório |
| `.nojekyll` | publica os arquivos sem o processamento do Jekyll | repositório |
| `.gitignore` | evita enviar planilhas, senhas e arquivos do sistema | repositório |
| `Codigo.gs` | macro: guarda os dados, consulta o DataJud e envia e-mails | **Apps Script da planilha**; no repositório é só uma cópia, opcional |

**Nunca escreva o código de acesso no `index.html`:** o repositório é público. O endereço `/exec` pode ficar.

### Quem vê e quem altera
| | Sem código | Com código |
|---|---|---|
| Ver processos, prazos, calendário e filtros | sim | sim |
| Cadastrar, atualizar, editar, excluir | não | sim |
| E-mail, providências, reuniões e decisões resumidas à mão | não | sim |
| Processos em segredo de justiça | não aparecem | cadastro recusado |
| Clientes, Contatos e Finanças | não | sim |
| Processos que a página não conseguiu conferir | não aparecem | aparecem, com o motivo e o botão para liberar |
| Lista de processos | só digitando o número | sim |
| Texto das publicações, com nomes | não é guardado: só no link oficial | não é guardado: só no link oficial |
| Andamentos do DataJud | só se você ligar | sim |

O código é conferido na planilha, e o que é oculto não chega ao navegador do visitante. O nome do cliente aparece só para quem tem o código. Se você usou apelido de processo em uma versão anterior, ele ainda aparece ao visitante, menos em processo criminal.

### Clientes: por onde entram os processos
A aba **Clientes** só aparece para quem entrou com o código, e a planilha confere o código em cada acesso.

1. Clique em **Novo cliente** e preencha nome, número do processo, tipo de ação, valor da causa, porcentagem cobrada, telefone e e-mail. Só o nome e o número são obrigatórios.
2. Ao guardar, o processo passa a ser acompanhado: a página consulta na hora e a planilha, a cada 8 horas.

- **Segredo de justiça:** o cadastro é recusado e nada é salvo, inclusive quando o tipo de ação já indica o sigilo, como divórcio ou guarda.
- **Contatos:** telefone ou e-mail preenchido cria o contato do cliente, ainda **sem autorização**. Registre a autorização em **Contatos** antes de enviar avisos. Se o telefone ou o e-mail mudar, a autorização dele precisa ser registrada de novo.
- **Finanças:** ao digitar o número do processo em um lançamento, o nome, o valor e a porcentagem vêm preenchidos. Se você corrigir a ficha, os lançamentos que tinham os mesmos dados acompanham.
- **Exclusão:** excluir o cliente não apaga o processo, o contato nem os lançamentos. Para parar o acompanhamento, exclua também na aba **Processos**.

### 3. Avisos por e-mail
1. Com a página conectada à planilha, abra **Conexão**, preencha **E-mail que recebe os avisos** e clique em **Salvar e enviar teste**.
2. Pronto. A função `configurar` já ligou a consulta a cada 8 horas, que roda mesmo com a página fechada.

O e-mail sai quando a situação de um processo muda, inclusive quando ele vai ao juiz para decidir ou volta. Para parar a consulta automática, execute **desativarAtualizacao**.

### Se você já tinha instalado o Acompanhar
Troque todo o código pelo novo `Codigo.gs`, execute **configurar** de novo e publique uma **Nova versão** da implantação. Os processos cadastrados continuam.

### 4. Avisos por e-mail e WhatsApp a clientes, advogados e equipe
1. Com o código, abra a aba **Contatos** e inclua **quem envia**: nome, função (advogado responsável ou membro da equipe) e OAB, se houver.
2. Cadastre o contato: tipo, e-mail ou WhatsApp, autorização de cada canal e processos vinculados.
3. Clique em **Enviar aviso**, escolha quem envia, ajuste o **Resumo da situação** e confira o texto.

- **Enviar resumo:** o botão fica em cada processo e monta a mensagem em tópicos: **Processo**, **Duração**, **Dados**, **Resumo**, **Datas** e **Consulta oficial**. Só aparecem contatos autorizados e vinculados ao processo.
- **Duração:** usa a data de início que a equipe informar. Sem ela, usa o ano que faz parte do número do processo. A data do DataJud só entra se você ligar a opção em **Conexão**.
- **Negrito:** o texto entre asteriscos antes dos dois-pontos, como `*Resumo:*`, chega em negrito no WhatsApp e no e-mail.
- **E-mail:** sai na hora, pela conta Google dona da planilha, com o nome de quem envia. As respostas vão para o e-mail em `CONTATO`.
- **WhatsApp:** abre a conversa com o texto pronto, e você toca em enviar. A mensagem sai do WhatsApp conectado no aparelho. Em **WhatsApp de envio**, guarde o número da equipe: ele fica na planilha, só para quem tem o código, e aparece como lembrete antes do envio. A página não escolhe nem confere esse número.
- **Modelo:** é o mesmo nos dois canais e pode ser mudado em **Editar modelo da mensagem**.
- **Resumo da situação:** vem das publicações do DJEN. A situação do DataJud só entra se você ligar a opção em **Conexão**.
- **Clientes:** datas não confirmadas e reuniões ficam de fora. **Advogados e equipe:** datas não confirmadas vão marcadas como estimativa.
- **Bloqueios:** sem autorização registrada ou com sinal de sigilo, o envio não é liberado.
- Se alguém pedir para sair, desmarque a autorização ou exclua o contato.

### 5. Finanças
A aba **Finanças** só aparece para quem entrou com o código, e a planilha confere o código em cada acesso.

1. Clique em **Novo lançamento** e preencha advogado, cliente, número do processo, valor da causa, porcentagem cobrada e, se houver, a sucumbência, em porcentagem do valor da causa.
2. Cada advogado ganha uma aba com cliente, processo, valor da causa, total do processo e o resultado no fim. **Resultado geral** reúne todos.

- **Divisão:** metade do total de cada advogado vai para Rodolfo Ferreira e é descontada do que esse advogado recebe. Nos processos do próprio Rodolfo Ferreira não há desconto. O nome está em `const TITULAR`, no `index.html`.
- **Conta:** total do processo = valor da causa × porcentagem cobrada + valor da causa × porcentagem de sucumbência. É uma previsão: não considera impostos, custas nem pagamentos já feitos.
- **Quem vê:** todos os que têm o código veem as finanças de todos os advogados.
- **Nome do cliente:** fica só na planilha e nesta aba. Não vai para a consulta aberta nem para as mensagens.
- **Exclusão:** excluir um processo do acompanhamento não apaga o lançamento financeiro.
- Na planilha, a aba `Financas` guarda valores em centavos e porcentagens em centésimos. Edite pela página.

## Datas para resposta
- A página procura prazos em dias no texto das publicações do DJEN e calcula o vencimento conforme o tipo de processo:

| Tipo | Contagem | Para de 20/12 a 20/01 |
|---|---|---|
| Cível, família, fazenda, juizado cível | dias úteis | sim |
| Criminal comum | dias corridos | sim |
| JECRIM (Juizado Especial Criminal) | dias corridos | sim |
| Criminal com réu preso, Maria da Penha ou urgente | dias corridos | não |
| Infância e Juventude (ECA) | dias corridos | não (opção cautelosa) |
| Personalizado | você define | você define |

- O tipo é deduzido da classe do processo. No criminal, a dedução usa a contagem sem parada, que vence antes; troque se não houver réu preso nem urgência.
- **Execução invertida (60 dias):** quando a publicação cita execução invertida e não traz prazo em dias, a página conta 60 dias pelo calendário do processo (no cível, dias úteis). Se o juiz fixou outro prazo no texto, vale o do texto. A contagem é só automática: se a data não servir, use **Corrigir data ou anotar providência**. Esses 60 dias foram definidos pelo responsável, e não pela lei: confira nos autos o prazo que o juiz fixou.
- Em **Alterar contagem e feriados do foro**, você troca o tipo e inclui os feriados da comarca, que valem para todos os processos do mesmo foro.
- A data aparece como **calculada, a confirmar** até você confirmar ou corrigir. Confira sempre nos autos.
- Quando a publicação não traz o prazo em dias, a página avisa e você inclui a data.
- Não são considerados: feriado municipal que você não incluiu, prazo em dobro, prazo em horas, intimação por portal ou Domicílio Judicial Eletrônico, nem a quem o prazo se dirige.
- A lista de dias sem expediente vale até o fim de 2027. Para 2028, atualize `SEM_EXPEDIENTE` no `index.html` e no `Codigo.gs`.

## De onde vêm os dados

| Dado | Fonte | Quem consulta |
|---|---|---|
| Andamentos, classe, vara, assunto | API Pública do DataJud (CNJ) | Apps Script |
| Decisões e intimações, só em resumo, e classe | API do DJEN (CNJ) | O seu navegador, porque a API recusa servidores fora do Brasil |

## Limites
- O DataJud tem atraso: a página mostra até que data o tribunal enviou dados.
- O DJEN só traz o que foi publicado. Sem publicação, use **Resumir decisão**.
- O aviso depende do DataJud, que tem atraso. As publicações do DJEN podem depender de você abrir a página: aberta, ela as busca a cada 8 horas.
- O Google limita cada execução a 6 minutos. Com muitos processos, parte fica para a execução seguinte.
- A situação é deduzida dos andamentos por regras. Pode errar em casos atípicos.
- Processos em segredo de justiça não aparecem.
- O uso da API do DataJud é não comercial.
- Prazos devem ser conferidos nos autos ou com o advogado.

## Problemas comuns
- **"DataJud recusou a chave":** o CNJ trocou a chave pública. O script procura a nova sozinho na página do CNJ; se o aviso aparecer mesmo assim, copie a nova em https://datajud-wiki.cnj.jus.br/api-publica/acesso e crie a propriedade `DATAJUD_KEY`.
- **"O DJEN recusou o acesso (403)":** desligue a VPN.
- **"Não foi possível falar com o Apps Script":** confira se a implantação está como "Qualquer pessoa".

## Sigilo e proteção de dados
- **Só resumos:** o texto da publicação é lido na hora, vira um resumo com frases padronizadas (resultado, prazo, o que responder) e é descartado. Nomes e dados pessoais do texto não vão para a planilha, a tela nem o e-mail. O conteúdo completo fica no link oficial.
- **Datas:** ficam salvas e visíveis: disponibilização, publicação, início e fim do prazo, andamentos e as datas futuras citadas no ato, como audiência, perícia e leilão, com rótulo padronizado. Quando a publicação cita um desses atos e a data não é reconhecida, a página avisa. Datas anteriores à publicação são ignoradas, porque costumam ser fatos ou nascimento.
- **Se você usou uma versão anterior:** execute **configurar** de novo. Ela troca os textos salvos por resumos. O histórico de versões da planilha ainda pode ter os textos: se for o caso, crie uma planilha nova.
- **Planilha:** não compartilhe. Ela guarda tudo, inclusive o que é oculto na página.
- **Segredo de justiça:** a plataforma não trabalha com esses processos. O cadastro é recusado, sem salvar nada, quando há nível de sigilo no DataJud, classe ou assunto de família, infância, crime sexual ou medida protetiva, ou publicação que cita o segredo. Se o sinal surgir depois, as consultas e os avisos param e a página recomenda excluir. A detecção é automática e pode falhar: não cadastre processo que você sabe ser sigiloso.
- **Processo cadastrado que não aparece na consulta pública:** abra-o com o código. O quadro **Oculto na consulta pública** diz o motivo. O mais comum é o DataJud não ter trazido o processo: sem classe e assunto, a página não confere o sigilo sozinha e não mostra o processo. Clique em **Atualizar agora**; se continuar, confira nos autos e, não havendo segredo, use **Mostrar aos visitantes**. Com sinal de segredo de justiça, não há como liberar.
- **DataJud:** o termo de uso é não comercial, veda distribuir informações da API (cláusula 3.8) e pede ciência ao CNJ do que for divulgado ao público (3.9). Por isso, os andamentos vêm desligados para visitantes.
- **Lista de processos:** o Código de Ética da OAB (art. 42, IV) veda divulgar listas de clientes e demandas. Por isso, **Não listar processos** vem ligado: o visitante precisa digitar o número.
- **Inteligência artificial:** o botão de copiar leva só o resumo e pede confirmação quando pode haver sigilo. Não cole texto sigiloso em ferramenta sem garantia de confidencialidade.
- **Exclusão:** exclua os processos de que não precisa mais e atenda aos pedidos de retirada que chegarem ao contato.
- Esta revisão não substitui a avaliação de um advogado ou encarregado de dados.

## Termo de uso e aviso legal
O mesmo texto abre pelo rodapé da página. Versão de 22/12/2026.

1. **Finalidade.** O Juridicar é uma ferramenta particular de organização e consulta informativa de processos públicos do TJSP. Não é serviço do Tribunal de Justiça, do CNJ nem de outro órgão público, e não tem vínculo, convênio ou aprovação deles.
2. **Sites oficiais e autos prevalecem.** O correto é consultar os sites oficiais e os autos antes de qualquer decisão ou providência. Se houver diferença, vale o que consta neles. O conteúdo desta página não é certidão, não tem valor de prova e não substitui citação, intimação ou publicação oficial.
3. **Sem garantia de veracidade.** Os dados vêm de fontes de terceiros (DataJud e DJEN) e são resumidos automaticamente. Podem estar errados, incompletos, desatualizados ou indisponíveis. A plataforma não garante a veracidade, a exatidão, a atualização nem a integridade deles.
4. **Prazos e datas são estimativas.** O cálculo pode não considerar feriado local, suspensão, prazo em dobro, forma de intimação ou particularidade do caso. Mesmo a data marcada como confirmada foi confirmada por uma pessoa, e não pelo tribunal. Não perca um prazo por confiar só nesta página: confira nos autos.
5. **Não é orientação jurídica.** As informações não são parecer nem consulta jurídica. Usar a página ou receber um aviso não cria, por si só, relação entre advogado e cliente. Para o seu caso, fale com um advogado.
6. **Responsabilidade pelo uso.** Quem usa os dados responde pelo uso que faz deles e pelas decisões que toma. Na medida permitida em lei, o titular não responde por prejuízo que venha do uso dos dados, de erro ou atraso das fontes, da falta de conferência nos sites oficiais ou de falha e indisponibilidade da página, das fontes, do e-mail ou do WhatsApp.
7. **Uso adequado.** É proibido usar os dados para fim ilícito, discriminação, perseguição, exposição de pessoas ou exploração comercial, tentar identificar pessoas a partir dos resumos, extrair dados em massa ou tentar burlar o código de acesso.
8. **Segredo de justiça.** A plataforma não trabalha com processos em segredo de justiça. A detecção é automática e pode falhar. Se encontrar um caso, não divulgue e avise o responsável, pelo contato do aviso de privacidade.
9. **Avisos por e-mail e WhatsApp.** São uma cortesia informativa. Podem atrasar, não chegar ou deixar de ser enviados, e a falta de aviso não significa que o processo ficou parado.
10. **Limites deste termo.** Este termo não afasta direitos que a lei garante, como os da Lei Geral de Proteção de Dados e os do consumidor, nem os deveres profissionais do advogado com seus clientes. Aplica-se a lei brasileira.
11. **Direitos autorais e mudanças.** © 2026 Rodolfo Ferreira. Todos os direitos reservados. A consulta é livre; qualquer outro uso da plataforma depende de autorização por escrito. Este termo pode mudar, e vale a versão publicada nesta página.

## Licença
© 2026 Rodolfo Ferreira. Todos os direitos reservados. É proibido usar, copiar, modificar, hospedar ou distribuir o Juridicar sem autorização por escrito. A consulta na página mantida pelo titular é livre. Os termos completos estão no arquivo `LICENSE`.

**Limite do GitHub:** em repositório público, os Termos de Serviço (seção D.5) garantem aos outros usuários ver o código e fazer fork dentro do GitHub. A seção D.4 também permite ao GitHub usar o conteúdo para treinar inteligência artificial. A licença não afasta esses dois pontos. Um repositório privado evita o fork por terceiros, e o GitHub Pages em repositório privado exige plano pago. Mesmo assim, o código do `index.html` continua visível no navegador de quem abre a página.
