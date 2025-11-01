# Horas dedicadas por dev

Augusto: 3h (código) / 3h (documentação) semanais (9h código / 9h documentação sprint) <br />
Beatriz (SM): 4h (código) / 2h (documentação) semanais (12h código / 6h documentação sprint) <br />
Caio: (9h sprint) <br />
Davi: 6h semanais (18h sprint) <br />
João: 5h semanais (15h sprint) <br />
Rafael: 4h semanais (12h sprint) <br />
Tiago B.: 5h semanais (15h sprint) <br />
Tiago R.: 4h semanais (12h sprint) <br />
Victor: (14h sprint) <br />

Total (sprint): 116 horas

# Documentação

## Sprint 1

### Feedback do cliente

- Colocar tela do dashboard junto da tela da home (mapa)
- Possibilidade do usuário adicionar, editar e deletar critérios

### Sugestões do Mineda:
- Dicionário de termos
- Adotar padrão de medidas (grupo usando 4 níveis e grupo usando 5 níveis)
- Na apresentação da sprint 2 também apresentar o que foi feito na sprint 1
- Utilizar cache nas consultas para performance

<details>
<summary>Comunicação com o cliente</summary>
<b>(05/09)</b>
<br />
Informamos ao cliente:

```
Sprint 1:

Definição dos critérios de mobilidade:
- Estes critérios serão a base dos nossos indicadores e permitirão determinar a situação de cada indicador e, consequentemente, o nível em que cada área se encontra.
- Entregável: um documento com os critérios e uma breve descrição de cada um.

Definição inicial dos níveis de alerta:
- Com base nos critérios de mobilidade, definiremos níveis de alerta (editáveis) para identificar em qual nível a área se encontra e, em caso de problema, exibir o protocolo adequado definido pela Prefeitura.
- Entregável: um documento com os níveis de cada critério e uma breve descrição.

Página para exibição dos níveis por região:
- Uma página que mostra os níveis conforme os critérios de mobilidade, permitindo visualizar em qual nível estão as áreas.
- Como validar: a página estará pronta quando houver um botão de acesso chamado “Níveis”; ao entrar, será possível ver os critérios pré-estabelecidos e os respectivos níveis por região.

Página de dashboard dinâmico (exemplo com corredores principais):
- Uma página com 1 exemplo de dashboard dinâmico mostrando os corredores pré-definidos R. Bacabal, Av. Cassiano Ricardo e Av. Dr. Nélson d’Ávila, para análise de qual corredor é mais movimentado.
- Como validar: na página principal haverá um botão que leva ao dashboard; ao acessá-lo, o dashboard será visualizado normalmente com os três corredores pré-definidos.

Página pública com mapa da cidade e níveis por área (perfil população):
- Uma página de acesso público (sem login) com o mapa da cidade exibindo os níveis dos indicadores de cada área, para que a população entenda a situação da área desejada.
- Como validar: ao entrar no sistema, o mapa da cidade será carregado exibindo os níveis por área, acessível sem autenticação.

Sprint 2:
- O que será entregue: Funcionalidade para popular gráficos pré-definidos (barra, pizza e dispersão) aplicando filtros escolhidos pelo usuário, garantindo liberdade na escolha tanto dos gráficos quanto das informações filtradas.
- Como validar: na interface, será possível selecionar filtros e o tipo de gráfico; ao confirmar, os gráficos serão exibidos com os dados correspondentes.

- O que será entregue: recebimento de alertas alinhados aos níveis definidos, permitindo investigação e exibição dos protocolos adequados da Prefeitura.
- Como validar: quando ocorrerem condições que gerem alerta, eles serão exibidos no sistema; será possível abrir os detalhes, registrar a investigação e visualizar o “Protocolo recomendado” correspondente.

Sprint 3:
- O que será entregue: um chat integrado que permite perguntas em linguagem natural diretamente sobre os dados do banco e respostas em linguagem natural, oferecendo análises avançadas por IA.
- Como validar: haverá um campo “Chat com os dados”; ao perguntar (ex.: “Quais áreas estão no nível mais crítico hoje?”), o sistema responderá com base nos indicadores atuais.

- O que será entregue: níveis de acesso: usuário geral (sem login), agentes de mobilidade e gestores (ambos com login), garantindo segurança sobre quais dados e funcionalidades cada grupo pode acessar.
- Como validar: ao acessar com cada perfil, somente as funcionalidades e dados permitidos a esse nível estarão disponíveis; o mapa público permanece acessível sem login.

- Pontos a se destacar: disponibilizaremos a você o link do nosso GitHub. Nele, você encontrará um passo a passo para instalação e configuração de todo o sistema — incluindo quais aplicativos utilizar, comandos necessários, como conectar o front-end ao back-end e como iniciar a aplicação. Todo o material estará organizado por pastas (repositórios) e documentado da melhor forma possível.
```

<br />
<b>Resposta do cliente:</b>
<br />

```
No meu entendimento, as fases estão bem descritas e os entregáveis ficaram claros pra mim.
Acredito que os itens listados atendam a todas as expectativas da Prefeitura, porém como não tive oportunidade de conversar com o Dérik depois da última reunião sobre essa pauta, preciso esperar sua volta para dar como certo o meu entendimento.
```

<br />
<b>(10/09)</b>
<br />
Perguntamos e informamos ao cliente:

```
Critérios de mobilidade
1. Congestionamento (velocidade % da regulamentada)
65% – 100% → Nível 1
50% – 65% → Nível 2
35% – 50% → Nível 3
20% – 35% → Nível 4
0% – 20% → Nível 5
Não confiável → NULL

Ex.: Av. Paraibuna, limite 70 km/h, 45 km/h → 64% → Nível 2

2. Densidade de veículos por câmera (cada câmera = subzona)
Comparar número médio da câmera com média da zona
0% – 40% → Nível 1
40% – 60% → Nível 2
60% – 80% → Nível 3
80% – 100% → Nível 4
100% → Nível 5
Sem dados → NULL

Ex.: Zona Oeste / Av. Cassiano Ricardo
Câmera A: 820 veículos/h, média zona 700 → 117% → Nível 5
Câmera B: 650 veículos/h, média zona 700 → 93% → Nível 4

3. Circulação de veículos de grande porte (proporção do fluxo total)
0% – 5% → Nível 1
5% – 10% → Nível 2
10% – 15% → Nível 3
15% – 20% → Nível 4
20% → Nível 5
Sem dados → NULL

Ex.: Av. Florestan Fernandes
Caminhões 18% → Nível 4
Ônibus 6% → Nível 2

4. Infrações por excesso de velocidade
0% – 5% → Nível 1
5% – 10% → Nível 2
10% – 20% → Nível 3
20% – 35% → Nível 4
35% → Nível 5
Sem dados → NULL

Ex.: Av. Dr. Nelson D’Ávila – 38% acima do limite → Nível 5
```

<br />
Resposta do cliente:
<br />

```
Inicialmente, podem seguir com os critérios indicados, acredito que isso estando como uma entrega parametrizável, atenda ao esperado.
```

<br />
<b>(13/09)</b>
<br />
Informamos ao cliente:

```
Durante a análise dos dados identificamos uma diferença na divisão territorial: no documento que recebemos trabalhamos com 5 zonas principais (Norte, Sul, Leste, Oeste e Centro).
No entanto, no site oficial da Prefeitura de São José dos Campos constam 6 zonas, desconsiderando São Francisco Xavier.
Gostaríamos de confirmar com você:
Qual modelo de zonas devemos adotar para o projeto — o de 5 zonas ou o de 6 zonas da Prefeitura?
Esse ponto é importante pois impacta diretamente a organização das informações no front-end do sistema.

Uma outra dúvida que surgiu:
Os agentes de mobilidade que estiverem em campo para receber os alertas, como por exemplo agentes de trânsito, possuem uma área "fixa" de trabalho? Por exemplo, um agente "João" pode trabalhar hoje na zona sul, mas semana que vem ele pode trabalhar na zona leste? Tem essa variação?
E como é atribuída essa área que ele cobre? São bairros? Ou um conjunto de ruas e avenidas?
Estávamos pensando em separar essas "áreas" por radares, por exemplo, esse agente "João" vai cobrir 10 ruas que temos informações de radares nessa semana, mas semana que vem ele cobre outras 10 ruas. Faz sentido essa divisão?
```

<br />
Resposta do cliente:
<br />

```
Quanto a primeira pergunta, sugiro usar as 6 zonas da Prefeitura.
Quanto à área de atuação dos agentes de mobilidade, não posso afirmar com certeza, preciso confirmar...

Confirmei com o Dérik, quanto a atuação dos agentes de mobilidade e não há padrão de onde os agentes irão trabalhar.
```

<br />
<b>(21/09)</b>
<br />
Informamos ao cliente:

```
Boa noite. Fizemos esse documento para a parte de critérios, gostaríamos de saber se vocês tem algo a adicionar ou corrigir.
E também, identificamos que no id do radar, o último número parece representar a faixa da vida. Podeira confirmar se entendemos corretamente? Pois vamos usar isso para um dos cálculos.
https://docs.google.com/document/d/1nYMk8_eNSb3n_O1GIcC_0TNi-E5IPQmiVWSlxsdCkDQ/edit?usp=drive_link
```

<br />
Resposta do cliente:
<br />

```
Bom dia!
Augusto, é isso mesmo, o último número representa a faixa da via. Dérik conseguiu a informação.
```

OBS: Não obtivemos resposta sobre o documento enviado, aceitamos como correto.

</details>

## Sprint 2

### Feedback do cliente

- Cliente não participou da apresentação. Até o momento não tivemos feedback

### Sugestões do Mineda:

- O grupo está entregando front e back separado, mas sem integrar os dois, o que não agrega valor para o cliente. Focar em integrar tudo que temos pronto
- Todos atuarem como full stack

<details>
<summary>Comunicação com o cliente</summary>
<b>(03/10)</b>
<br />
Informamos ao cliente:

```
Bom dia, Dérik e Marcia.
Conforme combinado, gostaria de informar o que pensamos para entrega da próxima sprint. Queria aproveitar e fazer um resumo do que entregamos, mas queria atentar para algumas mudanças que surgiram ao longo do caminho.

O que combinamos para a Sprint 1:
1. Definição dos critérios de mobilidade (documento disponível em - https://drive.google.com/file/d/1IKE2cbQQ0cMa3z-ZV18vwZaXsBptKfXH/view?usp=drive_link)
2. Definição inicial dos níveis de alertas (documento disponível em - https://drive.google.com/file/d/1IKE2cbQQ0cMa3z-ZV18vwZaXsBptKfXH/view?usp=drive_link)
3. Uma tela que mostra os níveis conforme os critérios de mobilidade, permitindo visualizar em qual nível estão as áreas.
4. Tela de dashboard dinâmico (exemplo com corredores principais)
5. Tela pública com mapa da cidade e níveis por área (perfil população)

Sobre os pontos 1, 2 e 4, foram feitos como combinados. No ponto 3 fizemos as descrições de nível, mas não entregamos a exibição por zona. No ponto 5 fizemos o mapa, mas não entregamos a exibição por zona e nem os níveis.
Esses pontos pendentes vamos ter foco na Sprint 2.

Já para a Sprint 2, o que havíamos combinado era:
1. Funcionalidade para popular gráficos pré-definidos (barra, pizza e dispersão) aplicando filtros escolhidos pelo usuário, garantindo liberdade na escolha tanto dos gráficos quanto das informações filtradas
2. Recebimento de alertas alinhados aos níveis definidos, permitindo investigação e exibição dos protocolos adequados da Prefeitura

Gostaríamos de fazer uma proposta para a modificação na entrega em relação ao ponto 1. Ao invés de possibilitar usuário criar e escolher gráficos através do sistema, gostaríamos de pré-estabelecer alguns gráficos e indicadores no dashboard já existente, de forma a entregar análises de valor para vocês e que atenda o prazo que o time consegue dispor. Caso seja aceita essa modificação, vou elaborar algumas sugestões para validarmos.

Em relação ao ponto 2, gostaríamos de manter essa entrega, e dividimos ela em 3 entregas de valor. Caso haja alguma discordância com o esperado por vocês, favor nos informar para que possamos corrigir.
1. Como agente e como gestor, quero receber alertas quando houver mudança nos níveis de qualquer indicador, para que eu tenha noção de quando o trânsito piorar e possa tomar medidas para solucionar o problema
2. Como gestor, quero poder criar “causas raíz” para alertas disparados e poder criar protocolos para essas “causas raíz”, para que o agente tenha uma orientação de como resolver os alertas que surgirem
3. Como agente, quero poder visualizar um alerta específico, para que possa documentar informações sobre este alerta, obter informações sobre como resolver o problema que gerou o alerta e finalizá-lo
```

<br />
Resposta do cliente:
<br />

```
Boa tarde Augusto!
Pensando na importância em se manter o prazo de entrega, entendo a alteração relacionada ao ponto 1, sabemos que a complexidade na primeira ideia apresentada é grande. Aguardamos as sugestões propostas para validação.
```

<br />
Réplica:
<br />

```
Boa noite, sobre as sugestões de informações para o dashboard, pensamos nos seguintes:
 Principais vias:
 Velocidade média
 Quantidade de veículos leves
 Quantidade de veículos grandes
 Quantidade de infrações 
Essas informações serão dispostas em gráfico de barra e de linhas, com opção de filtro por período (manhã, tarde, noite)

2. Linha do tempo
 Indicadores de trânsito, dispostos em gráficos de linha do tempo, em que o eixo x é o tempo e eixo  y é o resultado da qualidade do índice
Possui um filtro de período para o usuário

Essas informações podem ser melhor visualizadas no nosso protótipo do figma:
https://www.figma.com/proto/lk2lV7XpSpoS1hqHCWC5dp/API-4%C2%BA-Semestre?node-id=86-2&t=iey07m2Ey0RHiR9E-1

Para chegar na tela mencionada, seguir o fluxo:
 Clicar no ícone superior da direita
 Escolher logar como gestor
 Clicar na aba de Dashboard que se encontra à esquerda
 Navegar entre as abas do Dashboard

Fique à vontade para navegar como desejar
```

<br />
Tréplica:
<br />

```
Peço desculpas pela demora na resposta!

Os itens indicados como Excelente, Bom, Médio.... sugiro alterar para os níveis de alerta (1, 2, 3...)
Uma dúvida: Já pensaram em quais critérios deverão ser utilizados para considerar "Congestionamento"?

Sugerimos também um filtro para selecionar a(s) Vias.

Estamos no caminho!!!
```

<br />
Resposta:
<br />

```
Boa tarde, Márcia.
Vou fazer as alterações dos níveis como sugerido.
Para o cálculo do indicador de "Congestionamento", a princípio a fórmula está no documento que enviei:
https://drive.google.com/file/d/1IKE2cbQQ0cMa3z-ZV18vwZaXsBptKfXH/view?usp=drive_link
Mas a ideia é na terceira sprint deixar como editável, conforme foi pedido pelo Dérik.
 
Uma dúvida: o filtro sugerido para selecionar as vias seria na parte de dashboards?
```

A partir de então, <b>NÂO</b> tivemos mais respostas do cliente.

<b>(20/10)</b>
<br />
Informamos ao cliente:

```
Boa noite.
Queria verificar com vocês se o disparo do alerta precisa ser por whatsapp ou se podemos fazer pelo telegram, já que o whatsapp é pago por mensagem
```

<br />
Validado com o professor Garcia que seguiríamos com o Telegram
<br />

<b>(23/10)</b>
<br />
Informamos ao cliente:

```
Boa noite, Márcia.
Conversei com o Garcia sobre o disparo do alerta e acordamos que podia ser por Telegram, a princípio. Se for o caso de mudar, favor avisar que podemos ver como alocar isso na terceira sprint
```

<b>(30/10)</b>
<br />
Informamos ao cliente:

```
Bom dia.
Tivemos nossa apresentação da entrega da sprint-2 essa semana. Vou reunir o time hoje pra fazer um plano detalhado da sprint-3 e pretendo validar com o P2 (professor Garcia) amanhã, então devo enviar esse plano completo amanhã a noite ou sábado.
Por conta disso, sei que vocês só vão ter acesso na segunda (primeiro dia da sprint), mas caso precisemos alterar algo ou alinhar, conforme vocês acharem necessário, favor avisar. Vamos dar prioridade para o que for alinhado com vocês.
```

<b>(31/10)</b>
<br />
Informamos ao cliente:

```
Bom dia, Dérik e Marcia.
Conforme combinado, gostaria de informar o que pensamos para entrega da próxima sprint. Queria aproveitar e fazer um resumo do que entregamos, mas queria atentar para algumas mudanças que surgiram ao longo do caminho.

O que combinamos para a Sprint 2:
1. Exibição de gráficos pré-definidos (gráfico de principais vias - com exibição de "velocidade média", "quantidade de veículos leves", "quantidade de veículos grandes", "quantidade de infrações"; gráifco de linha do tempo -  indicadores de trânsito, dispostos em gráficos de linha do tempo, em que o eixo x é o tempo e eixo  y é o resultado da qualidade do índice)
2. Recebimento de alertas alinhados aos níveis definidos, permitindo investigação e exibição dos protocolos adequados da Prefeitura

Sobre o ponto 2, foi feito, com a ressalva que os disparos ainda não reconhecem o cargo do usuário, então eles recebem alerta de todas regiões (por enquanto). No ponto 1 não conseguimos terminar a entrega a tempo, e a entrega parcial não foi possível pois não agregaria valor.
Esses pontos pendentes vamos ter foco na Sprint 3.

Já para a Sprint 3, o que havíamos combinado era:
1. Um chat integrado que permite perguntas em linguagem natural diretamente sobre os dados do banco e respostas em linguagem natural, oferecendo análises avançadas por IA

Gostaríamos de fazer uma proposta para a modificação dessa entrega, pois acreditamos existirem funcionalidades de maior valor no momento. Ao invés da criação do chat, gostaríamos de atuar:
1. Na parte de permissões, para possibilitar o uso de diferentes funcionalidades por permissão de usuário, conforme exibido no Figma (https://www.figma.com/proto/lk2lV7XpSpoS1hqHCWC5dp/API-4%C2%BA-Semestre?node-id=86-2&t=iey07m2Ey0RHiR9E-1), entre elas, o disparo de alerta para agentes, enviando somente alertas das regiões que ele está responsável.
2. Na entrega de telas pendentes que possuímos (Alertas, usuários, transferir dashboard para home - pedido do Dérik)

Também gostaria de alinhar que devido ao tempo disponível pela equipe, gostaríamos de deixar fora do escopo as seguintes funcionalidades:
1. Chat com IA
2. Criação, edição e deleção de indicadores pelo usuário - sabemos que foi uma sugestão do Dérik, mas no momento a parte de indicadores é uma funcionalidade que está funcionando, e gostaríamos de fazer entregas de novas funcionalidades, para tornar o projeto bem integrado como um todo

Fico no aguardo para saber se devemos fazer alguma alteração neste planejamento
```

</details>

## Sprint 3

### Feedback do cliente

- TODO

### Sugestões do Mineda:

- TODO

<details>
<summary>Comunicação com o cliente</summary>
<b>(xx/xx)</b>
<br />
Informamos ao cliente:

```
TODO
```
</details>