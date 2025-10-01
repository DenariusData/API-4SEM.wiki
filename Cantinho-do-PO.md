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
Boa noite. Fizemos esse documento para a parte de critérios, gostaríamos de saber se vvocês tem algo a adicionar ou corrigir.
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

- TODO

### Sugestões do Mineda:

-  TODO

<details>
<summary>Comunicação com o cliente</summary>
<b>(xx/xx)</b>
<br />
Informamos ao cliente:

```
TODO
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