# Auditar com o DEQ

A grade de auditoria que segue passa um projeto digital pelo crivo das 8+1 Leis. Cada Lei faz nela algumas perguntas de diagnóstico e propõe suas alavancas, pistas de ação e não os ajustes do painel de pilotagem. 2 usos, conforme o tempo de que você dispõe: a leitura apenas das perguntas, que basta para fazer aparecer o que ninguém tinha olhado, e a nota de 0 a 5 em cada Lei, que dá o perfil do projeto e permite compará-lo consigo mesmo, 6 meses depois.

Ela se presta também ao uso que este livro reivindica: confie o texto dela a um assistente, com o que você sabe do seu projeto, e, depois de ter respondido você mesmo, peça a ele que responda por sua vez para ver o que ele encontra. Você ficará com a decisão, ele manterá a lista. Antes de confiar seu projeto a ele, retire os nomes: a seção “[Interrogar este livro com uma IA](https://github.com/remirosinski/qed/blob/main/md/pt-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia)” diz o que manter no seu ambiente.

## Lei 0: a intenção primeiro
*Tudo parte de uma intenção, antes da menor tela. A confiança se concebe desde a origem.*

Perguntas
- A intenção está escrita antes do primeiro mockup?
- Sabe-se por que o produto existe, e para quem, antes de escolher a solução?
- A confiança é concebida desde o início?

Alavancas
- Formular a intenção e o problema antes de qualquer interface.
- Distinguir o que se sabe do que se supõe.

## Lei 1: o conteúdo e a forma, juntos
*O conteúdo e a forma são inseparáveis. O design e o código também.*

Perguntas
- O design e o código são pensados juntos?
- Uma decisão de interface conhece seu custo de fabricação, e uma escolha de código, seu efeito na interface?
- A dívida de experiência é nomeada e escolhida?

Alavancas
- Linguagem comum design ↔ desenvolvimento (tokens, sistema compartilhado).
- Decidir a dívida com conhecimento de causa, pagá-la a cada iteração.
- Tornar a recusa, o descadastramento e o cancelamento tão simples quanto o aceite, o cadastro e a assinatura.

## Lei 2: a influência do contexto
*O contexto muda tudo o que se vive de uma interface. Uma boa experiência se adapta, e continua utilizável quando as condições se degradam.*

Perguntas
- A experiência responde ao contexto observável (lugar, momento, aparelho, rede, cultura) em vez de a um usuário médio?
- O produto continua utilizável quando a rede está lenta ou a atenção está em outro lugar?
- O produto se limita ao contexto que pode observar, sem adivinhar um estado interior?

Alavancas
- Conceber os casos degradados como casos principais.
- Apoiar-se no observável, não na inferência frágil.

## Lei 3: a coerência em todas as escalas
*Os mesmos padrões se repetem do detalhe ao sistema. Algumas camadas evoluem rápido, outras devagar.*

Perguntas
- Os padrões são coerentes do componente ao sistema inteiro?
- Sabe-se o que pode mudar rápido e o que deve permanecer estável?
- Uma mudança local respeita o sistema inteiro?

Alavancas
- Coerência por padrões reutilizáveis.
- Separar as camadas rápidas das camadas lentas, respeitar cada ritmo.

## Lei 4: o acesso para todos
*A experiência se dirige a humanos muito diversos, e agora a máquinas. Os humanos primeiro.*

Perguntas
- Sabe-se quem este design exclui (deficiência, contexto, cultura)?
- Os mecanismos de busca, assistentes e agentes conseguem ler, citar e usar o produto?
- Quando uma IA age, sabe-se quem decide e quem responde por isso?

Alavancas
- Torne primeiro o produto acessível às pessoas. O que você fizer em seguida para as máquinas também as beneficiará.
- Arquitetura de responsabilidade: reversibilidade, rastreabilidade, permissões conforme o papel da IA.

## Lei 5: a lembrança
*Guarda-se o pico e o fim. A emoção faz a memória.*

Perguntas
- O pico e o fim da experiência são concebidos?
- A ressonância buscada serve ao usuário, sem retê-lo contra seu interesse?
- A máquina admite o que não sabe, em vez de bajular ou inventar?

Alavancas
- Cuidar dos momentos de virada (onboarding, fim, sucesso).
- Assumir seus limites, prever pausas, convidar a ir ver em outro lugar.
- Submeter cada procedimento de persuasão ao teste do vidro: ele ainda funcionaria se a pessoa o visse, e ela poderia então resistir a ele?

## Lei 6: a adaptação contínua
*Um produto vivo permanece aberto. Ele aprende e se renova, sem nunca desorientar quem o usa.*

Perguntas
- O produto aprende sem desorientar quem o usa?
- A adaptação segue regras que a equipe domina?
- O usuário mantém suas referências quando tudo muda ao seu redor?

Alavancas
- Adaptação governada: regras explícitas, pontos de referência estáveis.
- Evoluir sem quebrar o mapa mental do usuário.

## Lei 7: a rede viva
*Nenhum produto existe sozinho. A sobriedade é um ato de design.*

Perguntas
- Conhecem-se os efeitos do produto sobre seu ecossistema e sobre os outros produtos?
- O custo energético é ponderado, em especial para os processamentos agênticos?
- O que se ganha em ciclos de trabalho é comparado com a energia que custa?

Alavancas
- Pensar os efeitos de rede e as externalidades como parte do entregável.
- Arbitrar explicitamente o custo energético.

## Lei 8: a interface que se apaga
*No auge de sua arte, a interface se apaga. Mas o invisível deve permanecer compreensível e sob controle.*

Perguntas
- O que se apaga continua compreensível para o usuário?
- O usuário mantém o controle sobre o que se decide sem ele?
- O apagamento alivia a execução sem esconder a decisão?

Alavancas
- Tornar visível o essencial do que age nos bastidores.
- Preservar o controle e a possibilidade de retomá-lo.

---

## O gráfico radar das 8+1 Leis

Dar nota a uma Lei é situá-la em uma escala de 0 a 5, a mesma para as 8+1 Leis. Cada nota descreve o que a equipe realmente faz:

- 0: ninguém pensou nisso.
- 1: fala-se disso, nada é feito.
- 2: é feito, às vezes.
- 3: é feito, e verificado uma vez.
- 4: é mantido ao longo do tempo.
- 5: é mantido, medido, e a medida já mudou uma decisão.

A nota não diz se a resposta é boa. Ela diz até onde a equipe se ocupou da questão. Para dar nota a uma Lei, pegue suas 3 perguntas uma a uma. Para cada uma, procure quem a fez, o que foi feito, e o que o prova, um documento, uma tela, um número. Situe-a depois na escala. A Lei recebe a nota de sua pergunta mais fraca. Não se faz média: uma pergunta em 1 não se compensa com 2 perguntas em 5. Uma pergunta que contém várias recebe a nota de sua parte mais fraca. Uma pergunta sem objeto para o seu produto é riscada, e não conta.

**Um exemplo, a Lei 0 do portal de reserva de salas** (o exemplo do radar e da página de decisão). A intenção está escrita antes do primeiro mockup? Sim, um documento de enquadramento datado, relido a cada versão: é mantido ao longo do tempo, 4. Sabe-se por que o produto existe, e para quem, antes de escolher a solução? As reclamações da recepção são contadas todo mês, e esse número já fez abandonar uma função: 5. A confiança é concebida desde o início? Os dados guardados são listados desde o começo, e a lista é revista a cada versão: 4. A Lei 0 vale, portanto, 4, a nota de sua pergunta mais fraca. Ela é lançada no eixo da Lei 0 do radar.

Um segundo exemplo, a Lei 4 do mesmo portal. Sabe-se quem o portal exclui? Uma reserva falhou pelo teclado, fala-se disso, nada é corrigido, portanto 1. Os assistentes conseguem ler o portal? As tags estão limpas, verificadas uma vez, portanto 3. Nenhuma IA age no portal, e a terceira pergunta é riscada. A Lei 4 vale 1.

Uma última regra mantém a escala honesta. O que você supõe sem poder mostrar continua sendo uma suposição, e a nota para aí. Uma nota sem observação não passa de 2.

**Você audita de fora?** O que você pode fazer e ver por si mesmo no aplicativo conta como uma observação: um gesto bem-sucedido ou fracassado, uma espera cronometrada, uma tela capturada. O que exige a equipe continua suposto, e não passa de 2. O radar diz então o que o usuário vive, não o que a equipe quis. Os 9 passos de “[Auditar sem a equipe (de fora)](https://github.com/remirosinski/qed/blob/main/md/pt-quantum-expansive-design-qed.md#auditar-sem-a-equipe-de-fora)” dão um teste por Lei, e a maneira de ler a escala sem a equipe.

Lance em seguida as 9 notas. No radar, cada Lei tem seu eixo: marque a nota no eixo, depois ligue os 9 pontos. A forma desenha a assinatura do projeto, e os vales mostram onde agir primeiro. Se uma IA abriu o projeto e deu notas por conta própria, trace a linha dela com outra cor: uma diferença de 2 pontos ou mais se discute, e vale a mais baixa das 2 notas enquanto ninguém tiver ido verificar. Se ela só teve a sua descrição, guarde as objeções dela, não a linha dela. No exemplo das páginas para imprimir, a IA é um agente que abriu o código e as telas do portal.

O radar não é uma nota global: 2 projetos com total próximo podem ter forças e fraquezas opostas. Leem-se os vales, não a média. Mirar 5 em tudo não é um objetivo. Um produto escolhe as Leis que contam para ele, conforme seu público, seu custo, seus prazos ou a regulamentação: uma ferramenta interna usada por 10 especialistas não tem as exigências de um serviço público. O que conta é saber por que uma nota continua baixa, e tê-lo escolhido. As outras escalas do livro não se confundem com esta. As alavancas do painel de pilotagem, como sua prática de uma IA agêntica, situam-se em um patamar nomeado: elas são classificadas, não recebem nota. O Índice de Virtude, sobre 100, é um indicador que se mede, não um ajuste.

### **Este livro, em todos os seus formatos**

Esta edição em português está disponível livremente, tanto para os humanos quanto para seus assistentes. O mais leve é o Markdown. Eis os 3 formatos:

* **PDF** (18 MB): https://github.com/remirosinski/qed/blob/main/pdf/pt-quantum-expansive-design-qed.pdf

* **EPUB** (3 MB): https://github.com/remirosinski/qed/blob/main/epub/pt-quantum-expansive-design-qed.epub

* **Markdown** (0,6 MB), para a leitura e a consulta por uma IA: https://github.com/remirosinski/qed/blob/main/md/pt-quantum-expansive-design-qed.md

Referência quântica do livro: **ECU-R-202612292005-DEQ**

É o número desta versão: a sigla da equação do livro, a data e a hora, depois a sigla do método.
