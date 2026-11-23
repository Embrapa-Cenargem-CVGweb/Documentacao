# Documentação da API — CVGWeb

Referência técnica de todos os endpoints da API REST do **Sistema de Gestão de
Campos Experimentais da Embrapa Cenargen (CVGWeb)**.

**Base URL:** `http://localhost:8000/api`

**Autenticação:** Laravel Sanctum — token Bearer retornado no login.

**Content-Type:** `application/json` em todas as requisições e respostas.

**Edição:** toda rota de edição `PUT` também aceita `PATCH`, com o mesmo
comportamento.

---

## Especificação OpenAPI (Swagger)

A especificação formal da API está em **[`swagger.yaml`](swagger.yaml)**
(OpenAPI 3.0.3) — é ela que vale para gerar cliente, importar no Postman ou
abrir uma UI navegável.

```bash
# UI local, sem instalar nada
docker run --rm -p 8081:8080 \
  -e SWAGGER_JSON=/spec/swagger.yaml \
  -v "$PWD/06-api:/spec" swaggerapi/swagger-ui
# abre em http://localhost:8081
```

Também dá para colar o arquivo em [editor.swagger.io](https://editor.swagger.io)
ou importá-lo no Postman/Insomnia.

> Esta página é a referência em prosa: explica cada endpoint, os códigos de
> erro e as regras por trás deles. O `swagger.yaml` é o contrato. Ao mexer em
> rota, mude os **dois**.

---

## Índice

1. [Autenticação](#1-autenticação)
2. [Acesso (convite e recuperação de senha)](#2-acesso-convite-e-recuperação-de-senha)
3. [Funcionários](#3-funcionários)
4. [Projetos](#4-projetos)
5. [Equipe do projeto](#5-equipe-do-projeto)
6. [Casas de vegetação](#6-casas-de-vegetação)
7. [Reservas](#7-reservas)
8. [Assistente (chat LLM)](#8-assistente-chat-llm)
9. [Tabelas de apoio](#9-tabelas-de-apoio)
10. [Auditoria](#10-auditoria)
11. [Painel e contexto](#11-painel-e-contexto)
12. [Códigos de erro](#12-códigos-de-erro)
13. [Rate limiting](#13-rate-limiting)

---

## 1. Autenticação

### `POST /login`

Autentica o usuário e retorna um token Sanctum.

**Rate limit:** `throttle:login` — 5 requisições/minuto por IP + 5/minuto por identificador.

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `email` | string | Sim | E-mail do usuário (único identificador de entrada) |
| `senha` | string | Sim | Senha do usuário |

**Respostas:**

| Status | Descrição |
| --- | --- |
| `200` | Login bem-sucedido. Retorna `{ token, funcionario }` |
| `401` | Credenciais inválidas ou conta inativa |
| `422` | Campos obrigatórios ausentes |
| `429` | Rate limit excedido |

---

### `GET /me`

🔒 **Autenticada**

Retorna os dados do usuário autenticado.

**Resposta `200`:** objeto `Funcionario` com relacionamentos carregados.

---

### `GET /me/contexto`

🔒 **Autenticada**

Retorna o contexto completo pós-login: projetos do usuário, casas de vegetação e permissões por projeto.

**Resposta `200`:** `{ projetos, casas_vegetacao, permissoes }`.

---

### `POST /logout`

🔒 **Autenticada**

Revoga o token atual.

**Resposta `200`:** `{ message: "Logout realizado." }`

---

## 2. Acesso (convite e recuperação de senha)

### `POST /esqueci-senha`

Envia e-mail de recuperação de senha. Sempre retorna a mesma resposta, independentemente de o e-mail existir ou não (prevenção de enumeração).

**Rate limit:** `throttle:acesso` — 5 req/min por IP + 3/min por e-mail.

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `email` | string | Sim | E-mail do usuário |

**Resposta `200`:** `{ message: "Se o e-mail estiver cadastrado, enviaremos o link." }`

---

### `GET /definir-senha/{token}`

Valida um token de convite ou recuperação de senha.

**Rate limit:** `throttle:acesso`

**Parâmetro de rota:**

| Param | Tipo | Descrição |
| --- | --- | --- |
| `token` | string | Token recebido por e-mail (64 caracteres) |

**Respostas:**

| Status | Descrição |
| --- | --- |
| `200` | Token válido. Retorna `{ nome, email, tipo, primeiro_acesso, expira_em }` |
| `404` | Token inválido, expirado ou já utilizado |

---

### `POST /definir-senha`

Define a senha do usuário a partir de um token válido. Invalida todos os tokens e sessões anteriores.

**Rate limit:** `throttle:acesso`

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `token` | string | Sim | Token de 64 caracteres |
| `senha` | string | Sim | Nova senha (mín. 8, máx. 72 caracteres) |

**Respostas:**

| Status | Descrição |
| --- | --- |
| `200` | Senha definida com sucesso |
| `404` | Token inválido |
| `422` | Validação falhou |

---

### `POST /funcionarios/{id}/convite`

🔒 **Autenticada** · Requer permissão de administração

Reenvia o e-mail de convite para um funcionário que ainda não definiu a senha.

**Resposta `200`:** `{ message, link? }` — o campo `link` só aparece quando o e-mail falha (fallback para o admin copiar manualmente).

---

### `GET /acesso/email`

🔒 **Autenticada**

Retorna a situação atual do serviço de e-mail (se o provedor configurado está acessível).

---

## 3. Funcionários

### Sino de avisos

🔒 **Autenticada**

`GET /notificacoes` → `{ nao_lidas, avisos: [{ chave, tipo, tom, titulo, texto, quando, lida, link }] }`.
Os avisos são **calculados na hora** (sem fila nem tarefa agendada):

- **Reserva acabando** (status `ATIVA`, da própria pessoa), com marcos proporcionais
  à duração: até 1 dia → 6 h antes; até 1 semana → 1 dia antes; até 1 mês →
  1 semana e 1 dia antes; mais que isso → a cada 30 dias, e depois 1 semana e
  1 dia antes. Mostra só o marco mais recente; reserva terminada aparece por 2 dias.
- Reserva aprovada, ou cancelada por outra pessoa; convite para projeto recebido;
  convite enviado que foi aceito ou recusado; proposta aprovada ou recusada
  (últimos 7 dias).
- **Só para o admin:** reservas aguardando aprovação, propostas aguardando decisão,
  quem ainda não criou a senha (e se o e-mail do convite não saiu ou venceu),
  projeto com líder desativado.

`POST /notificacoes/lidas` com `{ chaves: [...] }` ou `{ todas: true }` grava o
que a pessoa leu (tabela `notificacoes_lidas`). Um marco novo tem chave nova e
acende o sino de novo.

---

### Liderança de projeto

- Só o **líder** (e o admin) muda o papel na equipe, e nunca o próprio. O líder sai
  do papel **passando** a liderança: marca outro membro como `LIDER`; quem assume
  recebe o mínimo para conduzir (`projeto.editar`, `reserva.criar/editar/cancelar`,
  `equipe.adicionar`).
- `GET /funcionarios/{id}/lideranca` (admin): projetos que a pessoa lidera, com quem
  da equipe pode assumir.
- `PATCH /funcionarios/{id}/situacao` com `ativo: false` de quem lidera projetos
  **exige** `novos_lideres: { projeto_id: funcionario_id }` (pessoa ativa, outra);
  sem isso responde 422 com `projetos_liderados`. Vale também para `DELETE /funcionarios/{id}`.
- `GET /projetos` traz `lider_ativo`: falso quando o líder do projeto está com o acesso desativado.

---

### Convites para projetos

🔒 **Autenticada**

Quem está no projeto chama outras pessoas; a pessoa só entra na equipe se
aceitar, e entra como `PESQUISADOR` **sem nenhuma permissão** (só acompanha).
O convidado recebe um e-mail de aviso (enviado depois da resposta: se o
serviço de e-mail estiver fora, o convite vale do mesmo jeito).

| Método e rota | Quem pode | O que faz |
| --- | --- | --- |
| `GET /convites` | qualquer um | `{ recebidos, enviados }`: os pendentes para a pessoa e os que ela mandou nos últimos 90 dias |
| `POST /projetos/{id}/convites` | admin, quem tem `equipe.adicionar` no projeto, ou o autor de proposta pendente | Body `{ convidados: int[], mensagem?: string }`. Pula quem já está na equipe ou já tem convite pendente (lista em `pulados`); 422 se ninguém novo |
| `POST /convites/{id}/aceitar` | só o convidado | Entra na equipe sem permissão |
| `POST /convites/{id}/recusar` | só o convidado | Encerra o convite |
| `DELETE /convites/{id}` | quem convidou, ou o admin | Cancela um convite ainda sem resposta |

Status: `PENDENTE`, `ACEITO`, `RECUSADO`, `CANCELADO`. `GET /me/contexto`
traz `convites_pendentes` (o contador do botão Convites).

---

### `GET /funcionarios/opcoes`

🔒 **Autenticada** — qualquer funcionário

Pessoas ativas para escolher como participantes de um projeto:
`[{ id, nome, cargo }]`, em ordem de nome. Sem e-mail nem situação do acesso
(isso continua só em `GET /funcionarios`).

---

### `GET /funcionarios`

🔒 **Autenticada** · O administrador vê todos; os demais, só os colegas dos projetos em que participam

Lista funcionários com paginação e busca. Quem não é da administração vê só os
colegas dos projetos em que participa — e, deles, só o necessário para
reconhecer a pessoa (`id`, `nome`, `email`, `cargo`, `ativo`, `situacao`,
`projetos`). Matrícula, observações, perfil e datas de acesso e convite vão
apenas para a administração, para quem tem `funcionario.editar` num projeto da
pessoa e para a própria pessoa.

**Query params:**

| Param | Tipo | Descrição |
| --- | --- | --- |
| `nome` / `email` | string | Filtra por nome (contém) ou e-mail (começa com), com escape de wildcards |
| `ativo` | boolean | Filtra por situação (`1` = ativos, `0` = inativos) |
| `projeto_id` | int | Filtra membros de um projeto específico |
| `page` | int | Página (paginação Laravel padrão) |
| `per_page` | int | Itens por página |

---

### `GET /funcionarios/{id}`

🔒 **Autenticada**

Retorna um funcionário pelo ID com cargo e projetos.

---

### `POST /funcionarios`

🔒 **Autenticada** · Administrador, ou `funcionario.criar` (de sistema ou no projeto — aí `projeto_id` é obrigatório e a pessoa entra na equipe)

Cadastra um novo funcionário. O sistema envia automaticamente o e-mail de convite.

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `nome` | string | Sim | Nome completo (máx. 150) |
| `email` | string | Sim | E-mail válido (RFC strict, máx. 150) |
| `matricula` | string | Não | Identificador interno (máx. 20) |
| `cargo_id` | int | Sim | FK para `cargos`. Também define o acesso: `Administrador` = super usuário (só o SU pode dar esse cargo); os demais = funcionário comum |
| `obs` | string | Não | Observações |
| `projeto_id` | int | Condicional | Obrigatório para quem cadastra via permissão de projeto |

---

### `PUT /funcionarios/{id}`

🔒 **Autenticada** · Requer admin, ou `funcionario.editar` num projeto em comum com a pessoa

Atualiza dados do funcionário. Restrições:
- **cadastro do admin:** só o próprio admin altera (403 para os demais).
- `email`: só o admin troca o e-mail de alguém (403). Mandar o mesmo e-mail,
  em qualquer caixa, não conta como troca. Trocar invalida os links de senha
  já enviados ao endereço antigo.
- `ativo`: só admin pode alterar.
- `senha`: só o próprio usuário ou admin. A troca derruba as outras sessões
  da pessoa (quem trocou a própria senha continua logado).
- `cargo_id`: dar ou tirar o cargo `Administrador` muda quem é admin e só o
  SU pode fazer; o SU não tira o próprio cargo de Administrador (422).

---

### `PATCH /funcionarios/{id}/situacao`

🔒 **Autenticada** · Só o administrador

Ativa ou desativa um funcionário. Desativar revoga todos os tokens de acesso.

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `ativo` | boolean | Sim | Nova situação |

---

### `DELETE /funcionarios/{id}`

🔒 **Autenticada** · Só o administrador

Desativa o acesso — o cadastro, o histórico de reservas e os logs ficam — e
derruba as sessões abertas. Se a pessoa lidera projetos, exige
`novos_lideres: { projeto_id: funcionario_id }`, como o `PATCH .../situacao`.


---

### `GET /funcionarios/{id}/permissoes`

🔒 **Autenticada** · Só o administrador

Tudo o que a pessoa pode fazer: se é administrador, as permissões de sistema
(`globais`), o catálogo das permissões de sistema (`catalogo_global`) e, por
projeto, o papel e as permissões (`projetos[]` com `id`, `codigo`, `titulo`,
`papel`, `permissoes`). É o que abre o modal de permissões da tela de usuários.

---

### `PUT /funcionarios/{id}/permissoes-globais`

🔒 **Autenticada** · Só o administrador

Grava as permissões de sistema da pessoa — valem em todos os projetos, sem
torná-la administradora.

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `permissoes` | string[] | Sim (pode ser vazio) | Subconjunto de `reserva.aprovar`, `reserva.cancelar`, `casa.configurar`, `auditoria.ver`, `funcionario.criar` |

Responde `{ message, globais }` e registra a troca nos logs.
---

## 4. Projetos

### `GET /projetos`

🔒 **Autenticada**

Lista projetos. **Todos veem todos** (só para ver: mexer continua exigindo
estar na equipe com a permissão). Proposta `RECUSADO` só aparece para o autor,
a equipe e o admin. Cada projeto traz o que a pessoa logada é nele:
`participo`, `sou_lider` e `posso_convidar`.

**Query params:**

| Param | Tipo | Descrição |
| --- | --- | --- |
| `busca` | string | Filtra por código ou título (LIKE com escape) |
| `status_projeto_id` | int | Filtra por status |
| `situacao` | string | `PENDENTE`, `APROVADO` ou `RECUSADO` — monta a fila de aprovação |

---

### `GET /projetos/{id}`

🔒 **Autenticada**

Retorna um projeto com responsável, status e equipe.

---

### `POST /projetos`

🔒 **Autenticada** — qualquer funcionário ativo

Administrador cria o projeto já `APROVADO`. Qualquer outra pessoa **propõe**:
o projeto nasce `PENDENTE`, com ela como responsável, e não aceita reservas
até ser aprovado.

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `codigo` | string | Não | Gerado sozinho (`P-AAAA-NNN`) quando não vem; se vier, não pode repetir |
| `titulo` | string | Sim | Nome do projeto (máx. 200) |
| `descricao` | string | Sim | O que o projeto vai fazer (máx. 5000) — a reserva não tem mais observação para isso |
| `status_projeto_id` | int | Não | FK para `status_projeto`; em branco, usa o primeiro cadastrado |
| `funcionario_id` | int | Sim | Pesquisador responsável — ignorado para quem não é admin, que é sempre o próprio |
| `data_inicio` | date | Não | Data de início |
| `data_fim` | date | Não | Data de fim (≥ data_inicio) |
| `colaboradores` | int[] | Não | Participantes (funcionários **ativos**). Qualquer um que cria pode indicar; entram como `PESQUISADOR` sem nenhuma permissão (só leitura) — permissões continuam sendo concessão do admin |

O projeto não pertence a uma estufa: cada reserva aponta para uma estufa e um
projeto, então o mesmo projeto pode usar vasos de várias estufas.

---

### `POST /projetos/{id}/aprovar`

🔒 **Autenticada** · Só o administrador

Aceita a proposta: grava `situacao=APROVADO`, `aprovado_por` e `aprovado_em`, e
concede ao autor, no próprio projeto, `projeto.editar`, `reserva.criar`,
`reserva.editar`, `reserva.cancelar` e `equipe.adicionar`.

**`422`** se o projeto já estiver aprovado.

---

### `POST /projetos/{id}/recusar`

🔒 **Autenticada** · Só o administrador

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `motivo` | string | Sim | Por que a proposta não foi aceita (máx. 255) |

Grava `situacao=RECUSADO` e o motivo. O autor continua podendo editar e
propor de novo.

---

### `PUT /projetos/{id}`

🔒 **Autenticada** · Requer autorização via `ProjetoPolicy`

---

### `DELETE /projetos/{id}`

🔒 **Autenticada** · Só o administrador

---

### Documentos e anotações do projeto

Material da pesquisa guardado dentro do projeto. Ler e incluir: a equipe do
projeto (líder e participantes) e a administração. Excluir: quem enviou, o
líder ou a administração.

| Método | Rota | O que faz |
| --- | --- | --- |
| `GET` | `/projetos/{projeto}/documentos` | Lista os itens, do mais novo para o mais antigo. Cada um traz `tipo`, `titulo`, `texto`, `autor`, `criado_em`, `arquivo` (`nome`, `mime`, `tamanho`) e `posso_excluir` |
| `POST` | `/projetos/{projeto}/documentos` | Inclui um item. **multipart/form-data**: `tipo` (`DOCUMENTO`, `PROTOCOLO`, `IMAGEM`, `ANOTACAO`), `titulo` (máx. 150), `texto` (opcional, máx. 20000) e `arquivo` (opcional só em `ANOTACAO`) |
| `GET` | `/projetos/{projeto}/documentos/{documento}/arquivo` | Baixa o arquivo (`Content-Disposition: attachment`) |
| `DELETE` | `/projetos/{projeto}/documentos/{documento}` | Exclui o item e o arquivo |

Arquivos: até **10 MB**; PDF, documentos (`doc`, `docx`, `odt`, `txt`, `rtf`),
planilhas (`xls`, `xlsx`, `ods`, `csv`), apresentações (`ppt`, `pptx`, `odp`) e
imagens (`png`, `jpg`, `jpeg`, `webp`, `gif`). Quem não é da equipe recebe 403.

---

## 5. Equipe do projeto

### `GET /projetos/{projeto}/equipe`

🔒 **Autenticada**

Lista membros da equipe com função e permissões.

---

### `POST /projetos/{projeto}/equipe`

🔒 **Autenticada** · Requer autorização no projeto

Adiciona membro à equipe.

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `funcionario_id` | int | Sim | ID do funcionário |
| `funcao` | string | Não | Função na equipe (máx. 80) |

---

### `PUT /projetos/{projeto}/equipe/{funcionario}`

🔒 **Autenticada**

Atualiza a função de um membro.

---

### `PUT /projetos/{projeto}/equipe/{funcionario}/permissoes`

🔒 **Autenticada** · Só o administrador

Define as permissões de CRUD de um colaborador dentro do projeto.

---

### `DELETE /projetos/{projeto}/equipe/{funcionario}`

🔒 **Autenticada**

Remove membro da equipe.

---

## 6. Casas de vegetação

### `GET /casas-vegetacao`

🔒 **Autenticada**

Lista casas de vegetação com paginação e busca.

**Query params:**

| Param | Tipo | Descrição |
| --- | --- | --- |
| `busca` | string | Filtra por descrição ou tipo (LIKE com escape) |
| `status` | string | `ATIVA`, `MANUTENCAO` ou `INATIVA` |
| `tipo` | string | Tipo do espaço |

Espaço fora de `ATIVA` (ocupado, reservado, em manutenção, inativo) traz
`situacao_definida`: `{ por, em }` — quem o pôs na situação atual e quando,
lidos da trilha de auditoria. É `null` quando a trilha não registra uma pessoa
para essa mudança. A ficha do mapa mostra isso como responsável quando não há
reserva cobrindo o dia.

---

### `GET /casas-vegetacao/tipos`

🔒 **Autenticada**

Retorna os tipos distintos de espaço cadastrados.

---

### `GET /casas-vegetacao/{id}`

🔒 **Autenticada**

Retorna detalhes de uma casa de vegetação.

---

### `GET /casas-vegetacao/{id}/disponibilidade`

🔒 **Autenticada**

Retorna a capacidade disponível por período.

**Query params:**

| Param | Tipo | Descrição |
| --- | --- | --- |
| `de` | date | Início do período |
| `ate` | date | Fim do período |
| `quantidade` | int | Opcional: diz se essa quantidade cabe (`cabe`, `faltam`) |
| `unidade` | string | `VASO` ou `BANCADA`; sem informar, a unidade principal |
| `tamanho_cm` | number | Opcional, só vasos: a conta passa a ser a dos vasos desse tamanho |
| `ignorar_reserva` | int | Reserva que não entra na conta (a que está sendo editada) |

Nos vasos de uma estufa com a lista por tamanho, a resposta traz
`por_tamanho`: `[{ tamanho_cm, capacidade, livre }]`. O livre de um tamanho é o
que a estufa tem dele menos o reservado nele, limitado ao que sobra no total de
vasos — a reserva de vasos sem tamanho ocupa o total.


---

### `GET /casas-vegetacao/{id}/historico`

🔒 **Autenticada**

Os projetos que já passaram pela estufa (reservas ativas e pendentes), do mais
recente para o mais antigo: `projetos[]` com `codigo`, `titulo`,
`responsavel`, `entrou`, `saiu` e `atual` (se está lá hoje), mais um `resumo`
com o total de projetos e o primeiro e o último dia.
---

### `POST /casas-vegetacao`

🔒 **Autenticada** · Só o administrador, e só abaixo do limite de 51 espaços (`CVGWEB_LIMITE_ESPACOS`). Com o parque completo, responde 422: o cadastro serve para alterar um dos 51

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `codigo` | string | Sim | Código único (máx. 20) |
| `descricao` | string | Sim | Descrição (máx. 150) |
| `tipo` | string | Não | Tipo do espaço (máx. 60, padrão: "Casa de vegetação") |
| `localizacao` | string | Não | Localização no campus (máx. 60) |
| `area_m2` | int | Não | Área em metros quadrados |
| `temperatura_min` | number | Não | Temperatura mínima em °C (-10 a 60) |
| `temperatura_max` | number | Não | Temperatura máxima em °C; não pode ser menor que a mínima |
| `capacidade` | int | Não | Número de bancadas |
| `unidade_capacidade` | string | Não | `VASO` ou `BANCADA` |
| `capacidade_total` | int | Não | Capacidade reservável. Ignorada quando `vasos` vem preenchido numa estufa de vasos |
| `vasos` | array | Não | Vasos por tamanho: `[{"tamanho_cm": 3, "quantidade": 5}, {"tamanho_cm": 20, "quantidade": 2}]` (até 20 tamanhos). A API junta tamanhos repetidos, ordena e grava a soma em `capacidade_total` |
| `obs` | string | Não | Observações |
| `status` | string | Não | `ATIVA`, `RESERVADA`, `OCUPADA`, `MANUTENCAO` ou `INATIVA` |
| `motivo_situacao` | string | Não | Por que está fora de uso (máx. 255). Descartado quando `status` é `ATIVA` |

---

### `PUT /casas-vegetacao/{id}`

🔒 **Autenticada** · Administrador, `casa.configurar` de sistema, ou `casa.configurar` num projeto que tem reserva nesta estufa

---

### `PATCH /casas-vegetacao/{id}/situacao`

🔒 **Autenticada** · Mesma regra do `PUT /casas-vegetacao/{id}`

Altera a situação (`ATIVA`, `RESERVADA`, `OCUPADA`, `MANUTENCAO`, `INATIVA`).

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `status` | string | Sim | Nova situação |
| `motivo` | string | Não | Por que a estufa saiu de uso (máx. 255). Aparece na ficha do mapa, no calendário e na frase de recusa de reserva. Ao voltar para `ATIVA`, é apagado |

### `GET /casas-vegetacao/calendario`

🔒 **Autenticada**

Ocupação de **todas** as estufas no intervalo (`de`, `ate`, até 100 dias),
igual para qualquer pessoa logada. É a fonte do calendário e também do mapa:
as cores dos marcadores saem daqui, não da lista de reservas da pessoa — que a
API filtra por projeto e fazia a mesma estufa aparecer lotada para o
administrador e livre para o pesquisador.

Cada casa traz `capacidades` (por unidade), `status`, `motivo`,
`aceita_reserva` e as `reservas` que cruzam o intervalo, cada uma com `inicio`,
`fim`, `quantidade`, `unidade`, `tamanho_cm`, `status`, `projeto` (título),
`projeto_codigo`, `responsavel`, `finalidade` e `minha`.

---

### `DELETE /casas-vegetacao/{id}`

🔒 **Autenticada** · Só o administrador

---

## 7. Reservas

### `GET /reservas`

🔒 **Autenticada**

Lista reservas. Admin vê todas; demais veem apenas dos seus projetos.

**Query params:**

| Param | Tipo | Descrição |
| --- | --- | --- |
| `casa_vegetacao_id` | int | Filtra por espaço |
| `projeto_id` | int | Filtra por projeto |
| `situacao` | string | `PENDENTE`, `APROVADA`, `CANCELADA` |
| `data_inicio` | date | Início do período |
| `data_fim` | date | Fim do período |

---

### `GET /reservas/{id}`

🔒 **Autenticada**

Retorna detalhes de uma reserva.

---

### `POST /reservas`

🔒 **Autenticada** · `reserva.criar` no projeto informado (projeto aprovado). O administrador pode reservar sem projeto

Cria uma reserva. Valida se a quantidade cabe na capacidade livre do período.

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `casa_vegetacao_id` | int | Sim | FK para casas_vegetacao |
| `funcionario_id` | int | Sim | Pesquisador responsável |
| `projeto_id` | int | Condicional | Obrigatório para não-admin |
| `quantidade` | int | Sim | Quantidade a reservar (≥ 1) |
| `unidade` | string | Não | `VASO` ou `BANCADA`; sem informar, a unidade principal da estufa |
| `tamanho_cm` | number | Não | Só vasos: tamanho entre os que a estufa cadastrou. Numa estufa com um tamanho só, a API grava esse tamanho sozinha |
| `data_inicio` | date | Sim | Data de início |
| `data_fim` | date | Sim | Data de fim (≥ data_inicio) |
| `finalidade` | string | Sim | Finalidade da reserva (máx. 255) |
| `obs` | string | Não | Observação livre. A tela não pede: o que se faz é explicado na descrição do projeto |

---

### `POST /reservas/lote`

🔒 **Autenticada** · Mesma regra do `POST /reservas`

Pede vasos, bancadas ou ambos em um único envio — e, nos vasos, quantos de
cada tamanho. Cada item é gravado como uma reserva própria, mas todos são
validados e salvos na mesma transação, cada um já contando os anteriores do
envio; se um deles não couber no período, nenhum é criado.

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `casa_vegetacao_id` | int | Sim | FK para casas_vegetacao |
| `projeto_id` | int | Condicional | Obrigatório para não-admin |
| `itens` | array | Sim | De 1 a 21 itens, sem repetir a mesma unidade e tamanho |
| `itens[].unidade` | string | Sim | `VASO` ou `BANCADA` |
| `itens[].tamanho_cm` | number | Não | Só vasos: o tamanho deste item. Ignorado em bancadas |
| `itens[].quantidade` | int | Sim | Quantidade do item (≥ 1) |
| `data_inicio` | date | Sim | Data de início |
| `data_fim` | date | Sim | Data de fim (≥ data_inicio) |
| `finalidade` | string | Sim | Finalidade da reserva (máx. 255) |
| `obs` | string | Não | Observação opcional |

**Resposta `201`:** `{ reservas: [...], message }`.

---

### `PUT /reservas/{id}`

🔒 **Autenticada** · Requer autorização via `ReservaPolicy`

Atualiza uma reserva pendente. Revalida capacidade.

---

### `POST /reservas/{id}/aprovar`

🔒 **Autenticada** · Administrador, ou `reserva.aprovar` (de sistema ou no projeto da reserva)

Aprova uma reserva pendente. Revalida capacidade no momento da aprovação.

---

### `POST /reservas/{id}/cancelar`

🔒 **Autenticada** · Requer autorização via `ReservaPolicy`

Cancela uma reserva.

---

### `DELETE /reservas/{id}`

🔒 **Autenticada** · Requer autorização via `ReservaPolicy`

---

## 8. Assistente (chat LLM)

### `GET /assistente`

🔒 **Autenticada**

Verifica se o assistente está configurado (chave Groq presente).

**Resposta `200`:** `{ disponivel: boolean }`

---

### `POST /assistente`

🔒 **Autenticada** · **Rate limit:** `throttle:assistente`

Envia uma mensagem ao assistente com LLM.

**Request body:**

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `mensagens` | array | Sim | Array de mensagens (máx. 32) |
| `mensagens[].role` | string | Sim | `user` ou `assistant` |
| `mensagens[].content` | string | Sim | Conteúdo (máx. 2000 chars) |

**Regras:** a última mensagem deve ter `role: "user"`.

---

## 9. Tabelas de apoio

### `GET /cargos`

🔒 **Autenticada**

Lista todos os cargos. Aceita `?busca=` para filtrar por nome.

---

### `GET /status-projeto`

🔒 **Autenticada**

Lista todos os status de projeto com flag `encerrado`.

---

### `GET /permissoes/catalogo`

🔒 **Autenticada**

Retorna o catálogo completo de permissões disponíveis por projeto.

---

## 10. Auditoria

### `GET /auditorias`

🔒 **Autenticada** · Administrador, ou `auditoria.ver` (de sistema: tudo; de projeto: só os registros daquele projeto)

Lista registros de auditoria com paginação e filtros.

**Query params:**

| Param | Tipo | Descrição |
| --- | --- | --- |
| `funcionario_id` | int | Filtra por autor |
| `entidade` | string | Filtra por tipo de entidade |
| `acao` | string | Filtra por ação (CRIOU, ALTEROU, EXCLUIU, etc.) |
| `data_inicio` | date | Início do período |
| `data_fim` | date | Fim do período |

---

### `GET /auditorias/filtros`

🔒 **Autenticada** · Mesma regra do `GET /auditorias`

Retorna os valores distintos de `entidade` e `acao` para montar filtros na UI.

---

## 11. Painel e contexto

### `GET /painel`

🔒 **Autenticada** · O administrador vê o banco inteiro; os demais, os números dos seus projetos

Retorna números consolidados do sistema: total de funcionários, projetos, casas, reservas ativas, etc.

---

## 12. Códigos de erro

| Código | Significado |
| --- | --- |
| `200` | Sucesso |
| `201` | Recurso criado |
| `401` | Não autenticado |
| `403` | Sem permissão |
| `404` | Recurso não encontrado |
| `422` | Erro de validação. O corpo retorna `{ message, errors: { campo: [...] } }` |
| `429` | Rate limit excedido |
| `500` | Erro interno |

---

## 13. Rate limiting

| Limiter | Rotas | Limite |
| --- | --- | --- |
| `login` | `POST /login` | 5/min por IP + 5/min por identificador |
| `acesso` | `POST /esqueci-senha`, `GET/POST /definir-senha` | 5/min por IP + 3/min por e-mail |
| `assistente` | `POST /assistente` | Configurável via `GROQ_LIMITE_POR_MINUTO` |
| `api` (global) | Todas as rotas autenticadas | 60/min por usuário (padrão Laravel) |

Quando o limite é excedido, a API retorna `429 Too Many Requests` com headers `Retry-After` e `X-RateLimit-*`.
