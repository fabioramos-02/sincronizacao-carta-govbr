# Para o dev

Tudo está no repositório **`k0802-admin`** (Django + Celery), no grupo EDS do GitLab.

## Onde está cada coisa

| Arquivo | O que faz |
|---|---|
| `gerenciamento/signals/servicos_signals.py` | Ao salvar um `Servicos` (a carta), chama a regra de sincronização |
| `gerenciamento/signals/jornadas_signals.py` | Ao salvar ou apagar uma `Jornada` (a etapa), agenda a tarefa da etapa |
| `gerenciamento/utils/govbr_service_integration.py` | Decide a operação do serviço: inserir, editar ou despublicar |
| `gerenciamento/tasks/govbr_services.py` | Tarefa Celery `govbr_service_task`: chama a API e grava o id devolvido |
| `gerenciamento/tasks/govbr_steps_tasks.py` | Tarefa Celery `govbr_step_task`: o mesmo para a etapa |
| `core/services/govbr_services_integration.py` | Autenticação no Serpro, com o token guardado em cache por 12 horas |
| `core/services/govbr_integration_services.py` | `GovBrServices`: monta o payload do serviço e faz as chamadas |
| `core/services/govbr_integration_steps.py` | `GovBrSteps`: monta o payload da etapa e faz as chamadas |
| `core/services/govbr_integration_handler.py` | Traduz a operação (`inserir`, `editar`…) no método (`create`, `update`…) |
| `core/services/payload.py` | As URLs da API, montadas a partir de `GOVBR_SERVICE_URL` |
| `core/management/commands/integration_service_govbr.py` | Comando para sincronizar em lote (carga inicial ou correção) |
| `core/management/commands/integration_steps_govbr.py` | O mesmo para as etapas |

## O fluxo

```mermaid
sequenceDiagram
  participant G as Gestor (Admin)
  participant S as Signal post_save
  participant C as Celery
  participant A as API Serpro (gov.br)
  G->>S: salva Servicos
  S->>S: decide a operação (inserir, editar ou despublicar)
  S->>C: govbr_service_task.apply_async
  C->>A: POST /autenticar (se o token não estiver em cache)
  A-->>C: token no cabeçalho authorization
  C->>A: POST /servicoEstadual/inserir
  A-->>C: {"resposta": id}
  C->>C: grava Servicos.id_servico_govbr
  G->>S: salva Jornada (etapa)
  S->>C: govbr_step_task (só se o serviço já tiver id)
  C->>A: POST /servicoEstadual/etapa/inserir
  A-->>C: {"resposta": id}
  C->>C: grava Jornada.id_etapa_govbr
```

## Regra que decide a operação do serviço

Está em `govbr_service_integration_handler`, e roda a cada `save` da carta:

| Situação da carta | Operação |
|---|---|
| Ativa, **sem** `id_servico_govbr` e com `tema.id_categoria_govbr` | `inserir` (POST) |
| Ativa, **com** `id_servico_govbr` e com `tema.id_categoria_govbr` | `editar` (PUT) |
| Inativa, ou o tema perdeu a categoria, e tem `id_servico_govbr` | `despublicar` (PUT) |
| Sem categoria do gov.br e nunca enviada | nada |

Para a etapa, o signal da `Jornada` só age se a carta já tiver `id_servico_govbr`: sem id, `inserir`; com id,
`editar`. Ao apagar a etapa, `excluir`.

Ao excluir um serviço, a tarefa primeiro renomeia o título para `excluido_<data> <título>`, edita no gov.br e só
depois chama o `excluir`.

## API usada

Base: a variável `GOVBR_SERVICE_URL` (o "estaleiro" do Serpro). Login por e-mail e senha (`GOVBR_SERVICE_USER` e
`GOVBR_SERVICE_PASSWORD`), e o token volta no cabeçalho `authorization`.

| Operação | Método | Caminho |
|---|---|---|
| Autenticar | POST | `/autenticar` |
| Obter serviço | GET | `/servicoEstadual/{id}` |
| Inserir serviço | POST | `/servicoEstadual/inserir` |
| Editar serviço | PUT | `/servicoEstadual/editar/{id}` |
| Publicar | PUT | `/servicoEstadual/publicar/{id}` |
| Despublicar | PUT | `/servicoEstadual/despublicar/{id}` |
| Excluir serviço | DELETE | `/servicoEstadual/excluir/{id}` |
| Inserir etapa | POST | `/servicoEstadual/etapa/inserir` |
| Editar etapa | PUT | `/servicoEstadual/etapa/editar/{id}` |
| Excluir etapa | DELETE | `/servicoEstadual/etapa/excluir/{id}` |

Toda resposta de sucesso traz o id em `{"resposta": <id>}`.

## Payload do serviço, campo a campo

| Campo no gov.br | De onde vem no Admin | Observação |
|---|---|---|
| `uf` | fixo `"MS"` | |
| `idCategoria` | `servico.tema.id_categoria_govbr` | Sem ele, não envia |
| `nomeServico` | `titulo - sigla do órgão - sigla do setor` | Cortado em 200 caracteres (`get_cut_string`) |
| `siglaServico` | vazio | |
| `descricaoServico` | `descricao` | |
| `statusServico` | `"P"` | |
| `tagsServico` | `palavra_chave`, separadas por `" \| "` | Sem palavra-chave, vai `"\|"` |
| `nomesPopulares` | `nome_popular` | |
| `solicitanteServico` | `publico_especifico_listagem()` | Público do serviço |
| `url` e `linkServicoDigital` | `PORTAL_URL/<categoria>/<slug>` | O link aponta para a carta no ms.gov.br |
| `cidade` | vazio | |
| `contato` | telefone do órgão (`contatoOrgao.telefone`) | |

## Payload da etapa

| Campo no gov.br | De onde vem |
|---|---|
| `idServico` | `jornada.servico.id_servico_govbr` |
| `ordemEtapa` | `ordem` |
| `nomeEtapa` | `titulo` |
| `descricaoEtapa` | `conteudo` |
| `canaisPrestacaoEtapa` | `canal_prestacao` (lista) unido por `" \| "` |
| `documentacaoEtapa`, `tempoDuracao` | vazios |

!!! warning "Etapa × canal"
    No gov.br a carta se organiza **por etapa**, e cada etapa diz os seus canais. No portal novo da X-VIA a carta se
    organiza **por canal**. É a decisão pendente da task #1372623 e está no [Roteiro para o CMS](roteiro-cms.md).

## Sincronizar em lote

```bash
# todos os serviços com categoria do gov.br
python manage.py integration_service_govbr
# só os que ainda não foram enviados
python manage.py integration_service_govbr --naosincronizados True
# etapas
python manage.py integration_steps_govbr
```

O comando roda a mesma regra do signal, sem fila, e registra cada serviço no log.

## Erros e logs

- Falha na API ou na autenticação: a tarefa grava `ERROR` no log ("Falha na integração com o portal de serviços
  gov.br") com o `service_id` e a mensagem. A carta é salva no Admin assim mesmo. **O gestor não vê o erro.**
- Não há nova tentativa automática: a carta só tenta de novo no próximo `save` ou no comando em lote.
