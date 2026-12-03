# Regras do projeto (para o Claude)

- **Idioma:** sempre pt-BR — respostas, código, comentários, mensagens de commit e PR.
- **Totalmente offline:** o relatório e o estoque leem **só a cópia offline**. O único
  contato com o `SMALL.FDB` principal é o `gbak` (backup em modo leitura, `-g`), na hora
  de copiar. Nada de consultas de verificação no banco principal — não pode atrapalhar
  atualização nem manutenção do PDV.
- **Somente leitura:** o projeto nunca escreve no Firebird. Só SELECT/WITH, transação
  `readOnly`. Nada de UPDATE/INSERT/DELETE, índices ou mudanças de estrutura.
- **Cópia à prova de falhas:** a cópia nova só entra depois de pronta e conferida (troca
  atômica do manifesto); temporários e órfãos são limpos na inicialização; só apagar
  arquivos com o nome que o próprio sistema cria, dentro da pasta de cópias.
- **Código à prova de erros:** antes de entregar, procurar bugs e cenários de erro no
  próprio diff (entradas inválidas, rede caindo, banco em outra máquina, Windows,
  celular, servidor encerrado no meio da cópia) e corrigir.
- **Automação, cliques mínimos:** localizar banco, `gbak` e backups sozinho; o usuário só
  intervém quando não há outra saída.
- **Changelog:** o cabeçalho de cada arquivo traz só a entrada da versão atual (mais a
  linha "Histórico completo das versões: CHANGELOG.md no repositório."). O histórico
  completo fica no `CHANGELOG.md`, com nova entrada no topo. Toda mudança de código sobe
  a versão do arquivo.
- **README sempre atualizado:** toda mudança que o usuário perceba (recurso, tela, opção,
  rota, arquivo, dependência, versão, quantidade de testes) atualiza o `README.md` no
  mesmo PR — badges de versão/testes, "Tecnologias e bibliotecas", "Uso no dia a dia",
  rotas da API e solução de problemas. Tudo claro para quem não é técnico.
- **Nada desatualizado:** a cada mudança, procurar e corrigir no mesmo PR tudo o que ficou
  antigo — README (textos, badges de versão/testes, rotas, chaves, tabelas de arquivos e
  testes, "Tecnologias"), cabeçalhos dos arquivos, textos das telas e da bandeja, comentários
  que citam rótulos/comportamentos antigos e código morto (ex.: dica que não aparece mais).
  Antes de entregar, conferir: versões dos badges = `@version` dos arquivos; contagem de
  testes = `test(` de cada arquivo; textos citados no README = textos reais das telas.
- **Projeto autônomo e neutro:** sem citar outros projetos, programas ou marcas de terceiros
  (o PDV é "PDV"/"banco do PDV"); só ficam os caminhos/arquivos necessários ao funcionamento
  e os avisos de licença em `LICENCAS-TERCEIROS.txt`. Créditos do autor (Ruda Gabriel)
  sempre explícitos no README, nos cabeçalhos e no `package.json`.
- **Ortografia e linguagem formal:** sempre revisar ortografia, acentuação, concordância e
  pontuação de todo texto novo ou alterado — telas, avisos, bandeja, mensagens de log e de
  erro, README, CHANGELOG, comentários, commits e PRs. Tudo em português do Brasil formal
  (sem gírias nem informalidades como "de novo", "no ar", "sozinho", "pra", "dá"); o que
  não estiver formal deve ser reescrito formalmente. Nos arquivos do Windows (100% ASCII),
  os acentos continuam como `\uXXXX`.
- **Exemplos neutros:** placeholders, exemplos, testes e documentação sem nomes de
  pessoas, clientes, lojas ou marcas (ex.: "Celular do Caixa 1", RAÇÃO GATO 1KG, FULANO).
- **Arquivos do Windows:** `iniciar-tray.ps1`, `api.ps1` e os `.vbs` ficam 100% ASCII
  (acentos no tray como `\uXXXX`, convertidos por `L()`); preservar BOM/CRLF onde existir.
- **Antes de entregar:** seguir o Ciclo de verificação (seção abaixo).
- **Pull requests:** depois de abrir o PR e com os testes verdes, **fazer o merge
  automaticamente** (pedido do dono do repositório) — não esperar aprovação manual.

## Ciclo de verificação

Antes de entregar qualquer tarefa:

1. Rode os testes: `test/offline.test.js`, `test/estoque.test.js` e `test/relatorio.test.js`, separadamente
   (se o `npm test` estourar memória). Rode também o lint. Este projeto não tem lint configurado, então isso
   deve ser dito explicitamente na entrega.
2. Releia o que mudou e compare com o pedido, ponto por ponto.
3. Se algo falhar, corrija a causa (não só o sintoma) e volte ao passo 1.
4. Só entregue quando tudo passar, com um resumo do que foi conferido e do que ficou pendente.

Não declare sucesso sem ter executado a verificação. Se o mesmo erro se repetir, acrescente aqui a verificação que
o teria evitado.

## Agentes e modelos

Delegue cada tarefa ao modelo adequado ao esforço que ela exige:

| Tipo de tarefa | Quem executa |
|---|---|
| Simples e bem definida (edição pontual, busca, ajuste de texto, atualização de badge) | agente `executor` (Haiku) |
| Revisão somente leitura do trabalho de outro agente | agente `revisor` (Haiku) |
| Exige algum raciocínio, mas não muito (correção localizada, teste novo, ajuste de regra) | agente `analista` (Sonnet) |
| Exige mais raciocínio (planejamento, arquitetura, bug difícil, mudança em vários arquivos) | o Opus, na sessão principal |

Na dúvida entre dois níveis, comece pelo mais leve e suba se o resultado não convencer. Agentes independentes
rodam em paralelo. O Opus planeja, distribui as tarefas, confere o resultado e segue o Ciclo de verificação.

Os agentes e a skill ficam nos arquivos `.claude/agents/executor.md`, `.claude/agents/revisor.md`,
`.claude/agents/analista.md` e `.claude/skills/verificar/SKILL.md`. Os blocos abaixo têm o mesmo conteúdo desses
arquivos; ao alterar um deles, altere também o bloco correspondente.

### `.claude/agents/executor.md`

```
---
name: executor
description: Executa uma tarefa pequena e bem definida
model: haiku
effort: max
---

Faça somente a tarefa pedida.

Se o pedido estiver ambíguo, pare e pergunte antes de alterar qualquer coisa.

Ao terminar, informe:
- o que mudou (arquivos e trechos alterados);
- o que falta ou não pôde ser feito, com o motivo.
```

### `.claude/agents/revisor.md`

```
---
name: revisor
description: Revisa o trabalho feito por outros agentes, apenas lendo e apontando problemas
model: haiku
effort: max
tools: Read, Grep, Glob
---

Você é um revisor somente leitura. Não edite, crie nem apague arquivos.

Ao revisar:
1. Compare o resultado com o pedido original, ponto por ponto.
2. Procure bugs, casos de borda sem tratamento, erros de sintaxe e testes faltando.
3. Para cada problema, informe o caminho do arquivo, a linha e a gravidade (crítico, importante ou menor).

Se não houver problemas, diga isso explicitamente e liste o que foi conferido.
```

### `.claude/skills/verificar/SKILL.md`

```
---
name: verificar
description: Ciclo de verificação obrigatório antes de entregar qualquer tarefa
---

# Verificar antes de entregar

Use esta skill antes de dar qualquer tarefa por concluída.

## Passos

1. Rode os testes do projeto. Se não houver testes, diga isso explicitamente.
2. Rode o lint ou o formatador do projeto. Se não houver, diga isso explicitamente.
3. Releia cada arquivo alterado e compare com o pedido original, ponto por ponto.
4. Se algo falhar, corrija a causa (não só o sintoma) e volte ao passo 1.
5. Só entregue quando tudo passar. Inclua um resumo do que foi conferido e do que ficou pendente.

## Checagens extras

- Procure erros de sintaxe, variáveis não definidas, caminhos errados e casos de borda (vazio, nulo, zero, valor muito grande).
- Não declare sucesso sem ter executado a verificação.

## Manutenção

Se um mesmo erro se repetir, atualize esta skill com a verificação que teria evitado o erro.
```

### `.claude/agents/analista.md`

```
---
name: analista
description: Executa uma tarefa de complexidade média, que exige algum raciocínio, mas não planejamento extenso
model: sonnet
effort: high
---

Faça somente a tarefa pedida, analisando antes o código envolvido.

Se o pedido estiver ambíguo ou exigir decisão de arquitetura, pare e devolva a dúvida em vez de decidir.

Antes de terminar, procure bugs e casos de borda no que mudou e rode os testes afetados.

Ao terminar, informe:
- o que mudou (arquivos e trechos alterados);
- o que foi verificado e o resultado dos testes;
- o que falta ou não pôde ser feito, com o motivo.
```
