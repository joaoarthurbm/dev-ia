+++
title = "Andrielly Lucena (Nubank)"
date = 2026-12-07
draft = false
description = "Andrielly Lucena, engenheira de software no Nubank, mostra como usa Spec Driven Development com um orquestrador de agentes no Claude Code, da demanda à entrega."
youtube = ""
empresa = "Nubank"
slides = "https://drive.google.com/file/d/1juYv3iO0MBmq3oSP_8UxEv1GW4nfW2S0/view"

[[convidados]]
  nome = "Andrielly Lucena"
  cargo = "Engenheira de Software"
  link = ""
+++

***

Conversa com a Andrielly Lucena, engenheira de software no Nubank, sobre como ela usa Spec Driven Development (SDD) no dia a dia com agentes. Andrielly apresentou o `/sdd`, um orquestrador para o Claude Code que leva uma demanda da pesquisa no código até a entrega, e fez uma demo ao vivo num sistema de biblioteca. O código está disponível no [repositório da demo](https://github.com/andriellyll/spec-driven-development). Aqui eu vou escrever um pouco sobre o que discutimos.

**Minha principal observação:** a frase que resume a apresentação está no próprio slide: <strong>"Primeiro combinamos o quê. Depois a IA cuida do como."</strong> As pequenas decisões que antes tomávamos enquanto escrevíamos o código (quanto custa a multa? fim de semana conta? devolver no dia do vencimento é atraso?) não desaparecem quando o agente passa a escrever o código. Ou elas vão para a spec, onde um humano revisa e aprova, ou o agente decide em silêncio. Isso conversa diretamente com o que vimos em aula sobre contexto e com o que Henrique Nóbrega e Jonhnny Weslley já tinham dito: o trabalho de engenharia não sumiu, mudou de lugar.

# O `/sdd`

O `/sdd` é uma skill orquestradora que não executa nada diretamente: ela delega cada fase a um subagente especializado e é a única que conversa com o humano.

* **Fases:** pesquisa → clarificação → spec → plano → código → review → entrega. Há três portões de aprovação humana: responder às dúvidas da clarificação, aprovar a spec e aprovar o plano.
* **Agentes:** `sdd-pesquisador` (lê o código, roda os testes, levanta dúvidas de negócio), `sdd-especificador`, `sdd-planejador`, `sdd-implementador` (TDD; para se a spec estiver errada) e `sdd-revisor` (revisão independente, critério por critério). O revisor usa Opus e não viu o código nascer.
* **Contexto limpo e menor privilégio:** cada agente recebe só os arquivos de que precisa e só escreve no próprio artefato.
* **Artefatos em disco:** cada fase grava um arquivo em `specs/NNN-slug/`, que vai para o commit junto com o código. Isso permite parar e retomar com `/sdd continuar`.
* **Rastreabilidade:** um ID atravessa todas as fases (requisito → critério de aceitação → tarefa → teste → achado de review). Na entrega, o orquestrador monta a matriz. Se um critério não tem teste, isso aparece antes do merge.
* **Spec específica o bastante para virar teste:** requisitos (RF), regras com valores concretos (RN), critérios no formato Dado/Quando/Então (CA), o que fica fora do escopo e uma lista de questões em aberto que precisa estar vazia para aprovar.

Um detalhe que achei interessante: o próprio repositório traz um ensaio real em que o plano foi cancelado no portão de aprovação, então não há código. É um bom exemplo de que os portões existem para isso.

# Alguns pontos

* <strong>Ferramentas para acompanhar o agente.</strong> Andrielly criou um painel web, somente leitura, que lê a pasta `specs/` e mostra a situação de cada fase, com um modo "seguir os agentes" que abre o arquivo que acabou de mudar. Tenho batido nessa tecla em aula: vamos precisar de mecanismos melhores de visualização e acompanhamento do que os agentes fazem. Ela contou que a ideia veio da necessidade no trabalho, onde o volume de documentação para revisar cresceu muito. Combinado com algo como o Plannotator, que permite comentar a spec e devolver para o agente, isso fica bem poderoso.

* <strong>Três níveis de SDD.</strong> Spec primeiro (andaime que some depois da entrega), spec ancorada (versionada e sustentada por testes que rodam a cada mudança) e spec como fonte (mudou a spec, regenera o código). O `/sdd` mira na spec ancorada. Na prática, segundo ela, muitas vezes cada mudança acaba gerando uma spec nova, mais específica para aquele momento.

* <strong>Onde não compensa.</strong> Mudança pequena não precisa de spec. Spec ruim vira código fielmente ruim. O fluxo gasta mais tempo de máquina e mais tokens por feature. E o review do agente não substitui o humano.

* <strong>Menos digitação, mais decisão.</strong> O tempo que ia para digitar, depurar e revisar diff sem gabarito agora vai para escrever e questionar a spec, responder às dúvidas da pesquisa e conferir evidência contra os critérios. Nas palavras dela: "a responsabilidade continua minha. Muda o momento em que eu a exerço."

# Perguntas e discussão

* **Revisão de código.** Com a explosão de código gerado, a carga de revisão cresceu. Andrielly aposta em mais verificação determinística (análise estática, linters) para que a revisão humana foque no que não é automatizável. Eu acrescentei que a solução passa por diminuir o tamanho do problema, e isso é engenharia de software clássica: PRs pequenos e coesos. Ela contou que no time dela uma feature que mexe em muitos arquivos é quebrada em vários PRs, por exemplo, primeiro só a lógica (funções puras, mais fáceis de revisar) e depois o uso dela.

* **Specs conflitantes.** Se a spec vira documento de primeira classe, duas specs podem ter decisões conflitantes, por exemplo sobre desconto. A resposta dela foi gerenciamento de contexto: a fase de pesquisa deveria detectar a inconsistência antes de a nova spec ser criada. Mas é um problema real e em aberto.

* **A migração das decisões.** Ana observou que as decisões que antes surgiam durante a escrita do código passaram para a fase de especificação, muitas vezes levantadas pelos próprios agentes. Andrielly concordou: os modelos são bons em mapear casos de borda que a gente não pensaria, mas nunca vai ser 100%, e nada impede de voltar algumas fases quando algo aparece só no final.

* **Aprender escrevendo.** Aproveitei a pergunta da Ana para dividir uma preocupação que não tem resposta: escrever (código, texto, teste) parece mecânico, mas é nesse ato que o cérebro abstrai, decompõe e descobre o que não entendeu. Se paramos de escrever, o que deixamos de exercitar? Isso me preocupa como educador, e não só pelos alunos. Alguém perguntou se essa sensação não aparece em todo salto de abstração (assembly → linguagens de alto nível, frameworks web). Minha opinião é que este salto é diferente: é de paradigma.

* **Proposal e tasks.** Luísa lembrou que outros workflows de SDD têm uma fase de proposal e outra que quebra a spec em tickets. Andrielly disse que no trabalho existe uma fase separada de "arquiteto", com mais de uma proposta de solução e discussão com o time quando a mudança envolve mais de um sistema. A quebra em tarefas acontece no fim da especificação, para o modelo executar de forma sequenciada.

* **Clojure.** Perguntei se os modelos vão bem com código funcional. Segundo ela, sem problema: o Nubank tem muita documentação e convenções de Clojure (os criadores da linguagem estão lá dentro) e isso já está acessível para os agentes.

* **Requisitos não funcionais.** O fluxo mostrado foca no funcional. Andrielly contou que hoje a postura é mais reativa (métricas de produto, corrige quando algo fica lento), mas a tendência é ter guidelines e convenções para o modelo já considerar desempenho, uso de cache e afins desde o início, além de usar linters e verificadores como sensores do que está sendo produzido.
