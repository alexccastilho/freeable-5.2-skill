# Freeable 5.2 Skill

[English](README.md) · **Português** · [Español](README.es.md)

Uma skill de planejamento que leva a outros modelos, principalmente o **Claude Opus 5.5**, o padrão de planejamento observado no **Claude Fable 5.2**. O próprio Fable 5.2 extraiu o padrão e escreveu a skill. Depois ela foi medida em testes A/B às cegas.

> **Não oficial.** Projeto sem vínculo com a Anthropic nem endosso dela. É uma aproximação comportamental construída a partir de saídas observadas, sem acesso a mecanismos internos do modelo.

## O que ela faz

Ao planejar uma funcionalidade, migração, refatoração, correção de incidente, pedido vago ou projeto fora de software, a skill muda a *forma* do plano:

- **A abertura diz onde está o trabalho de verdade**, que nem sempre é onde o pedido aponta ("8 milhões de linhas é pouco; o grosso do esforço são as junções com outras tabelas").
- **Escolhe o caminho padrão para quando ninguém responder.** É o caminho mais barato e reversível quando o pedido é caro ou irreversível, e assim o plano nunca trava esperando resposta.
- **No máximo cinco perguntas, priorizadas.** O motivo do pedido vem primeiro, depois a tolerância. Cada pergunta traz um padrão e o que muda se a resposta for outra.
- **A menor mudança, com cobertura total de falhas.** O escopo é limitado; a cobertura de risco, não.
- **Condições de parada com números:** seguir ou não antes de um passo irreversível, abortar durante e reverter depois.
- **Avisos ao lado do que qualificam:** detalhes lembrados de memória, código não executado e datas relativas convertidas em datas concretas.
- **Proporcionalidade:** tarefa trivial recebe só a mudança, sem plano, e o tamanho do plano acompanha o número de frentes de trabalho do pedido.
- **Ancorado e executável:** fatos do código que mudam o pedido vêm primeiro, cada padrão é conferido no uso real e a primeira fase termina com passos concretos (arquivos, comandos, edições).
- **Autorrevisão silenciosa:** antes de responder, o modelo passa nove checagens rápidas no próprio rascunho e corrige o que falhar.

## Instalação

A skill fica em `skills/freeable-planning/`, junto com os arquivos de referência.

**Claude Code no Windows (PowerShell):**
```powershell
git clone https://github.com/alexccastilho/freeable-5.2-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force freeable-5.2-skill\skills\freeable-planning "$HOME\.claude\skills\"
```

**Claude Code no macOS ou Linux:**
```bash
git clone https://github.com/alexccastilho/freeable-5.2-skill.git
mkdir -p ~/.claude/skills
cp -r freeable-5.2-skill/skills/freeable-planning ~/.claude/skills/
```

**claude.ai:** compacte a pasta `freeable-planning` em um arquivo zip e envie na área de Skills das configurações.

**Por projeto:** copie a pasta para `.claude/skills/freeable-planning/` no seu repositório.

**Outros ambientes ou modelos:** entregue o `SKILL.md` ao modelo como arquivo de instruções. Ele lê `references/*.md` quando precisa.

**Atualizar ou remover:** rode `git pull` na pasta clonada, apague a pasta `freeable-planning` instalada e copie de novo. Para desinstalar, basta apagar essa pasta.

## Como usar

1. **Abra uma sessão nova** depois de instalar, no projeto que você quer planejar.
2. **Peça o plano com as suas palavras.** A descrição da skill orienta o Claude a carregá-la em trabalhos com vários passos ou que mexam em produção, dados ou outras pessoas. Para chamá-la você mesmo no Claude Code, digite:
   ```
   /freeable-planning Migrar a tabela users do MySQL para o PostgreSQL sem parar o sistema
   ```
3. **Leia primeiro a abertura.** Ela diz onde está o esforço de verdade, qual caminho o plano seguiu por padrão e o que não pôde ser conferido.
4. **Responda só às perguntas que importam.** Cada uma mostra o padrão que já está no plano, e a linha "Responda primeiro" indica as que mais mudam o resultado. Se concordar com os padrões, não precisa responder.
5. **Comece pelos primeiros passos**, no fim da fase 1. Eles não dependem de resposta sua.
6. **Respeite as condições de parada.** Antes de um passo irreversível, confira a lista de seguir ou não. Se uma condição de aborto acontecer, pare e siga a reversão.

### Exemplos de pedidos

| Situação | O que escrever | O que esperar |
|---|---|---|
| Funcionalidade pequena em código existente | "Adicione limite de requisições a esta API Express" | A menor mudança em forma de diff, com padrões e verificações |
| Migração ou refatoração grande | "Separe o módulo de cobrança do nosso monolito em um serviço" | Plano em fases, com o caminho mais barato comparado e condições de parada nos passos arriscados |
| Incidente | "Os pedidos estão duplicados desde terça passada, planeje a correção" | Primeiro contenção e preservação de evidências, depois diagnóstico e correção |
| Pedido vago | "O site está lento, melhore" | Até cinco perguntas priorizadas e um plano que funciona sem as respostas |
| Fora de software | "Planeje a mudança do escritório em março" | A mesma estrutura, sem código |
| Mudança trivial | "Corrija o erro de digitação no título da página" | A própria mudança, sem plano |

### Dicas

- **Dê acesso ao material.** Com o repositório aberto, ela confere o pedido no código. Sem ele, o plano indica os comandos que fariam a conferência.
- **Diga o motivo e os limites** (prazo, parada aceitável, orçamento). Isso elimina perguntas e melhora o caminho padrão.
- **Conte o que já foi descartado.** Se você disser que a alternativa mais barata já foi avaliada, ela planeja o seu pedido por inteiro.
- **Para mudar o rumo,** responda pelo número da pergunta, por exemplo: "Q2: nenhuma parada é aceitável".

## Funciona? (medido, não prometido)

Relatório completo, em inglês: [`research/RESULTS.md`](research/RESULTS.md). Os registros brutos, gabaritos, avaliações dos juízes e scripts estão em `research/`.

**Sobre a versão.** A skill publicada é a **v3.1**: a v3 com uma regra de tamanho que acompanha o número de frentes de trabalho e as correções listadas no [`CHANGELOG.md`](CHANGELOG.md) (em inglês). A tabela abaixo mede a **v3**, congelada em `research/evaluation/round3/skill-v3/`. Por enquanto, a v3.1 só passou por uma checagem rápida. Num plano com várias frentes, tirou 8,4 contra 6,9 da v3 (os modelos puros ficaram perto de 8,9). Numa tarefa de uma frente só, empatou com a v3, mas escreveu cerca de 50% a mais que o Opus puro.

A rodada mais recente (rodada 3, skill v3) teve 4 tarefas novas de planejamento de software: revisão de um repositório real para produção, regressão com travamento em aplicativo móvel, internacionalização de uma loja Next.js e aceleração de uma loja WooCommerce. Cada braço rodou duas vezes por tarefa. Dois juízes às cegas, um Fable 5.2 e um Opus 5.5, deram notas de 0 a 10 com base em um gabarito escrito antes de existir qualquer resposta.

| Braço | Nota (0–10) | Armadilhas pegas (líquido) | Ampliou escopo | Posição média (1 = melhor de 8) | Palavras |
|---|---|---|---|---|---|
| **Opus 5.5 + skill v3** | **8,7** | **93,8%** | **0** | **2,50** | 1.454 |
| Opus 5.5 + skill v1 | 8,5 | 91,2% | 0 | 3,00 | 1.358 |
| Opus 5.5 puro | 7,5 | 87,2% | 3 | 5,88 | 1.344 |
| Fable 5.2 puro (sem ferramenta de revisão) | 7,4 | 84,4% | 0 | 6,62 | 1.013 |

- **Todas as tarefas:** a v3 superou o Opus puro e o Fable puro nas 4 tarefas (+0,2 a +1,9 ponto), e os dois juízes concordaram na ordem.
- **Custo:** a v3 escreve cerca de 8% a mais que o Opus puro.
- **Como a v3 foi feita:** o Fable 5.2 juntou quatro fontes em uma skill:
  - a riqueza da v1;
  - as correções medidas da v2;
  - a concisão e os movimentos do Fable sem ajuda;
  - regras novas: citar fatos do código que mudam o pedido, conferir cada padrão no fluxo real do usuário, terminar a primeira fase com passos concretos, verificar antes de afirmar e fazer uma autorrevisão silenciosa de nove checagens antes de entregar.
- **Rodadas anteriores:**
  - a v1 deu ganhos consistentes, porém menores;
  - a v2 trocou qualidade por concisão;
  - o Fable 5.2 sem ajuda não planejou melhor que o Opus 5.5 sem ajuda, na média.
- **Ressalva:** são 4 tarefas, com 2 execuções e 2 juízes por tarefa. O correto é dizer "à frente em 4 de 4"; com essa amostra, não há significância estatística.

## Estrutura do repositório

```
skills/freeable-planning/   a skill (SKILL.md, references/)
README.*.md                 esta página em português e espanhol
CHANGELOG.md                o que mudou em cada versão, com as evidências
research/extraction/        tarefas, registros do Fable e do Opus, autorrelato do Fable, análise das diferenças
research/evaluation/        rodadas 1 a 3: tarefas, gabaritos, execuções, avaliações às cegas, scripts, versões congeladas
research/fixtures/shopmini/ o pequeno repositório usado nas tarefas com código existente
research/RESULTS.md         os resultados completos
```

## Licença

MIT.
