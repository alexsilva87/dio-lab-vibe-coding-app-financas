# Um aplicativo de organização e controle de suas finanças pessoais. O mesmo não faz recomendações sobre o mercado financeiro.

# 💬 Conversa Financeira

> Organize suas finanças conversando. Sem formulários e sem planilhas complicadas.

O **Conversa Financeira** é um app web de finanças pessoais para quem está começando a cuidar do próprio dinheiro. Você escreve do seu jeito, como em uma conversa ("gastei 45 no mercado"), e a Inteligência Artificial entende o valor, a categoria e a data. Antes de salvar, ela mostra um cartão para você conferir.

Projeto criado durante os meus estudos na [DIO](https://dio.me), na trilha **Carreira AI Builder**, para praticar como transformar um PRD (documento de requisitos de produto) em um app funcional com IA.

🔗 **Experimente agora (versão independente):** https://SEU-USUARIO.github.io/conversa-financeira/
🤖 **Versão com IA (requer conta do Claude):** https://claude.ai/artifact/Nmgni1VxEi994Gx6HhxyPP

---

## 📸 Telas

| Chat | Metas | Painel |
|------|-------|--------|
| ![Chat com cartões de confirmação](docs/chat.png) | ![Metas de economia e limites](docs/metas.png) | ![Painel mensal](docs/painel.png) |

---

## ✨ Funcionalidades

### Fase 1: registro pelo chat
- **Registro em linguagem natural:** a IA extrai valor, descrição, categoria, data e tipo (despesa ou receita).
- **Confirmação antes de salvar:** cartão com os botões *Confirmar*, *Corrigir* e *Descartar*.
- **Perguntas quando falta informação:** "gastei 50" → *"Em que foi esse gasto?"*
- **Categorias fixas:** Alimentação, Moradia, Transporte, Saúde, Educação, Lazer, Compras, Assinaturas, Renda e Outros.
- **Painel mensal:** receitas, despesas, saldo e gráfico de gastos por categoria.
- **Extrato:** lançamentos agrupados por dia, com filtro, edição e exclusão.
- **Entrada por voz:** botão de microfone para ditar o lançamento.

### Fase 2: metas
- **Metas de economia:** "quero juntar 3000 para uma viagem até julho" cria a meta e calcula quanto guardar por mês.
- **Dinheiro guardado:** "guardei 200 para a viagem" soma o valor à meta e atualiza a barra de progresso.
- **Limites mensais por categoria:** "quero gastar no máximo 800 com alimentação" faz o app avisar ao passar de 80% e de 100% do limite.
- **Perguntas sobre o seu dinheiro:** "quanto falta para a minha meta?" recebe uma resposta baseada nos seus dados.

### Exemplos de frases

| Você escreve | O app entende |
|---|---|
| `gastei 45 no mercado` | Despesa · R$ 45,00 · Mercado · Alimentação · hoje |
| `paguei 120 de luz ontem` | Despesa · R$ 120,00 · Conta de luz · Moradia · ontem |
| `recebi 2500 de salário` | Receita · R$ 2.500,00 · Salário · Renda · hoje |
| `uber 18,90` | Despesa · R$ 18,90 · Uber · Transporte · hoje |
| `gastei 50` | Pergunta: "Em que foi esse gasto?" |

---

## 🧠 Como funciona

O app é uma única página (`index.html`) que roda como **artifact do Claude**. A plataforma do Claude oferece à página alguns recursos:

| Recurso | Para que é usado |
|---|---|
| `sample` | Pede ao Claude que interprete a frase e devolva os dados em JSON |
| `db` | Guarda lançamentos, metas e limites de forma persistente |
| `user` | Identifica quem está usando e mantém os dados de cada pessoa separados |
| `dictation` | Transforma a fala em texto no botão de microfone |

Fluxo de um lançamento:

```
Usuário escreve a frase
      ↓
IA interpreta → JSON {status, tipo, valor, descricao, categoria, data}
      ↓
App valida os dados e mostra o cartão de confirmação
      ↓
Usuário confirma → salvo na área privada dele → Painel e Extrato atualizam na hora
```

### Duas formas de rodar o mesmo arquivo

O mesmo `index.html` percebe onde está rodando e se adapta:

| | Dentro do Claude | Fora do Claude (GitHub Pages ou arquivo local) |
|---|---|---|
| Entendimento das frases | IA do Claude | Modo simples: expressões regulares e palavras-chave |
| Onde os dados ficam | Banco de dados da plataforma, por usuário | `localStorage` do navegador |
| Conta necessária | Conta do Claude | Nenhuma |
| Voz (microfone) | Sim | Não |

No modo simples, o app também entende metas e limites com frases como "quero juntar 3000 para uma viagem até julho", "guardei 200 para a viagem", "quero gastar no máximo 800 com alimentação" e "quanto falta para a minha meta?".

As duas versões usam a mesma interface de dados (`collection`, `doc`, `set`, `delete`, `onSnapshot`). Na versão independente, uma pequena implementação sobre o `localStorage` imita essa interface, e o resto do código não precisa saber onde os dados estão.

### Estrutura dos dados

```
data/users/<id-do-usuario>/                  → transações
data/users/<id-do-usuario>/lists/metas       → metas de economia
data/users/<id-do-usuario>/lists/limites     → limites por categoria
```

Cada transação guarda: `id`, `usuario`, `tipo`, `valor`, `descricao`, `categoria`, `data` e `criado_em`.

---

## 🛠️ Tecnologias

- HTML, CSS e JavaScript puro (sem frameworks e sem etapa de build)
- Runtime de artifacts do Claude (IA, banco de dados, usuário e ditado)
- Fonte [Schibsted Grotesk](https://fonts.google.com/specimen/Schibsted+Grotesk)
- Design *mobile-first*, com tema claro e escuro automáticos

---

## ▶️ Como usar

**Online, sem instalar nada:** abra o link da versão independente no topo desta página, no celular ou no computador.

**Localmente:** baixe o `index.html` e abra no navegador. Os dados ficam salvos nesse navegador.

**Com IA:** abra o link da versão com IA usando uma conta do Claude. Na primeira mensagem, o Claude pede permissão para o app usar a IA.

### Publicar no GitHub Pages

1. Crie um repositório público chamado `conversa-financeira` e envie os arquivos (`index.html`, `README.md`, `LICENSE` e a pasta `docs/`).
2. No repositório, vá em **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)` e clique em **Save**.
4. Em um ou dois minutos, o app fica disponível em `https://SEU-USUARIO.github.io/conversa-financeira/`.

---

## 🔒 Privacidade

- **Versão com IA:** cada pessoa vê e altera **apenas os próprios lançamentos**, numa área privada da plataforma do Claude. Nem o dono do app tem acesso aos dados dos outros usuários.
- **Versão independente:** os dados **não saem do seu aparelho**. Ficam só no navegador que você usa, sem servidor, cadastro ou envio para terceiros. Se você limpar os dados do navegador ou trocar de aparelho, os lançamentos não vão junto.
- O app não se conecta a bancos nem a Open Finance, e não pede dados bancários.

> ⚠️ Este app ajuda a organizar suas finanças e **não oferece recomendação de investimentos**.

---

## 🗺️ Roadmap

- [x] **Fase 1:** chat com IA, categorização, Painel e Extrato
- [x] **Fase 2:** metas de economia e limites mensais por categoria
- [ ] **Fase 3:** Agente Financeiro com dicas automáticas e resumo semanal
- [x] Versão independente para o GitHub Pages, com dados salvos no navegador
- [ ] Exportação e importação dos dados (backup e troca de aparelho)
- [ ] Exportação do extrato em planilha

---

## 📚 Aprendizados

- Escrever um **PRD** claro, com escopo, exemplos e critérios de pronto, antes de construir
- Dividir o produto em **fases** para entregar valor cedo
- Usar a IA como interpretadora de linguagem natural, com **saída estruturada em JSON** validada pelo código
- Prever **casos difíceis** (informação faltando, IA fora do ar) e oferecer correção ao usuário
- Comparar ferramentas de *vibe coding* (Lovable e Claude) para o mesmo PRD

---

## 👤 Autor

**Alexandre Luiz Nascimento da Silva**
Advogado em transição para a área de tecnologia, estudante da Carreira AI Builder na DIO.

---

## 📄 Licença

Distribuído sob a licença MIT. Sinta-se à vontade para estudar, copiar e adaptar.

*** O PRD utilizado foi otimizado utilizando o LLM do Claude e foi adaptado da seguinte forma: ***

# Pedido
Claude, construa este app como um artifact (página interativa publicada na minha conta),
usando os recursos de dados por pessoa, identificação do usuário e IA do Claude.

# Visão do produto
App web de finanças pessoais chamado "Conversa Financeira", em português do Brasil,
em que o usuário registra gastos e receitas conversando em um chat, sem preencher
formulários. Público: iniciantes em organização financeira.
Tom: simples, acolhedor e educativo, sem jargões.

# Escopo (Fase 1)
1. Identificação pelo usuário da conta Claude, com saudação pelo nome
   ("Olá, Alexandre!"). Cada pessoa vê e altera apenas as próprias transações.
2. Tela de Chat: o usuário escreve em linguagem natural e o app registra a transação.
3. Classificação automática em categorias fixas.
4. Tela de Painel: resumo do mês e gráfico simples por categoria.
5. Tela de Extrato: lista de transações com opção de editar e excluir.
6. (Opcional) Botão de microfone no chat para ditar o gasto.

# Como o chat deve funcionar
- A IA do Claude extrai da frase: valor, descrição, categoria, data e tipo
  (despesa ou receita), devolvendo os dados em formato estruturado.
- Se faltar informação essencial (valor ou do que se trata), o assistente pergunta
  antes de salvar.
- Antes de salvar, mostrar um cartão de confirmação com os dados extraídos e os
  botões "Confirmar" e "Corrigir" ("Corrigir" abre os campos para ajuste rápido).
- Sem data informada, usar a data de hoje; entender "ontem" e "anteontem".
- Se a IA estiver indisponível, mostrar mensagem amigável e permitir tentar de novo.

Exemplos:
- "gastei 45 no mercado" → Despesa | R$ 45,00 | Mercado | Alimentação | hoje
- "paguei 120 de luz ontem" → Despesa | R$ 120,00 | Conta de luz | Moradia | ontem
- "recebi 2500 de salário" → Receita | R$ 2.500,00 | Salário | Renda | hoje
- "uber 18,90" → Despesa | R$ 18,90 | Uber | Transporte | hoje
- "gastei 50" → perguntar: "Em que foi esse gasto?"

# Categorias fixas
Alimentação, Moradia, Transporte, Saúde, Educação, Lazer, Compras, Assinaturas,
Renda, Outros.

# Dados de cada transação
id, usuário, tipo (despesa/receita), valor, descrição, categoria, data, criado_em.
Histórico do chat: não precisa ser salvo nesta fase.

# Painel
- Cartões: total de receitas, total de despesas e saldo do mês.
- Gráfico de pizza ou barras com os gastos por categoria.
- Seletor de mês.

# Extrato
- Lista agrupada por data, da mais recente para a mais antiga.
- Filtro por mês e por categoria.
- Editar (valor, descrição, categoria, data, tipo) e excluir com confirmação.

# Padrões
- Moeda em R$ (formato 1.234,56); datas em dd/mm/aaaa.
- Mobile-first, com navegação inferior: Chat, Painel, Extrato.
- Visual limpo, cores calmas (verde e azul), fontes legíveis.
- Aviso no rodapé: "Este app ajuda a organizar suas finanças e não oferece
  recomendação de investimentos."

# Fora do escopo agora
Integração com bancos ou Open Finance, várias moedas, metas, dicas automáticas,
notificações e app nativo.

# Critérios de pronto
- Consigo registrar uma despesa e uma receita só pelo chat.
- A transação aparece no Extrato e altera o Painel na hora.
- Consigo corrigir uma categoria errada e excluir uma transação.
- Os dados continuam lá quando fecho e abro o app de novo.
- Outra pessoa com quem eu compartilhar o link não vê os meus dados.

****  APENAS A TÍTULO INFORMATIVO, SEGUE AS IMAGENS DO APP EM FUNCIONAMENTO. ****

  - <img width="390" height="2198" alt="image" src="https://github.com/user-attachments/assets/e32c1123-cb15-4b17-85fe-c849f1adfb64" />

  <img width="390" height="1240" alt="image" src="https://github.com/user-attachments/assets/a90b5bee-c50b-44f8-b381-80b3a1e775df" />

  <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/28669248-ca3f-453c-9904-d2231eb8f9d1" />

  ***  COM ISSO PODEMOS RESUMIR O APLICATIVO DA SEGUINTE FORMA: ***

Conversa Financeira é um app de finanças pessoais em que o controle do dinheiro acontece por conversa, não por formulários ou planilhas.

O problema: muita gente desiste de organizar as finanças porque os apps exigem muita digitação manual, campos para preencher e categorias para escolher. Para quem está começando, isso vira uma obrigação chata e é abandonado em poucos dias.

A solução: a pessoa escreve do jeito que falaria com um amigo, como "gastei 45 no mercado" ou "recebi 2500 de salário". O app entende valor, categoria, data e tipo, mostra um cartão para conferir e salva com um toque. Se faltar alguma informação, ele pergunta ("Em que foi esse gasto?"), como faria uma pessoa atenciosa.

Para quem: iniciantes em organização financeira que querem algo prático, com linguagem simples e sem jargões.

O que o app faz:

Registra gastos e receitas pelo chat, digitando ou por voz, e classifica tudo em categorias automaticamente.
Mostra um panorama do mês no Painel (receitas, despesas, saldo e gastos por categoria) e um Extrato que pode ser editado.
Acompanha metas: "quero juntar 3000 para uma viagem até julho" vira uma meta com barra de progresso e a sugestão de quanto guardar por mês.
Ajuda a se controlar com limites mensais por categoria, avisando quando o gasto chega a 80% e a 100%.
Responde perguntas sobre o próprio dinheiro, como "quanto falta para a minha meta?".

Princípios do produto:

Confirmar antes de salvar: a IA sugere, mas quem decide é a pessoa.
Privacidade: cada usuário vê só os próprios dados, e o app não se conecta a bancos nem pede dados bancários.
Educar, não aconselhar: o app dá dicas de organização, mas não recomenda investimentos.
Acessível: funciona no celular, tem uma versão com IA dentro do Claude e uma versão independente e gratuita no navegador.

Em uma frase: é um assistente financeiro de bolso que transforma o "anotar gastos" numa conversa rápida, para que organizar o dinheiro deixe de ser tarefa e vire hábito.

*** REFLEXÃO SOBRE O EXERCÍCIO ***

O treino de Vibe Coding foi desafiador, por mais que não se treine código, a montagem do aplicativo e a sua forma de utilização são desafiadoras para formação de senso crítico e criação eficaz de algo que se bem estruturado pode ajudar a sociedade com aplicações rápidas para o dia a dia. Comecei otimizando o PRD pelo Claude, após a criação do aplicativo pelo Lovable, mas os créditos acabaram e não pude finalizar. Como tinha pressa para terminar, resolvi terminar pelo Claude, fiz os ajustes necessários e consegui por index público para acesso gratuito no próprio navegador do usuário. Para quem for acessar espero que goste e seja usual para ti.

  





