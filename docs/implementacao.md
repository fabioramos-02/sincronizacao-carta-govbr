# AS IS — Implementação no Admin da EDS

Tudo está no repositório **`k0802-admin`** (Django + Celery), grupo EDS do GitLab, lido em 26/11/2026. Os
endpoints chamados estão em [Endpoints](endpoints.md).

## Onde está cada coisa

| Camada | Arquivo | O que faz |
|---|---|---|
| Gatilho | `gerenciamento/signals/servicos_signals.py` | `post_save` de `Servicos` (a carta) chama a regra |
| Gatilho | `gerenciamento/signals/jornadas_signals.py` | `post_save` e `post_delete` de `Jornada` (a etapa) agendam a tarefa |
| Regra | `gerenciamento/utils/govbr_service_integration.py` | Decide a operação do serviço: inserir, editar ou despublicar |
| Fila | `gerenciamento/tasks/govbr_services.py` | Tarefa Celery `govbr_service_task`: chama a API e grava o id |
| Fila | `gerenciamento/tasks/govbr_steps_tasks.py` | Tarefa Celery `govbr_step_task`: o mesmo para a etapa |
| Cliente | `core/services/govbr_services_integration.py` | Autenticação, com o token em cache por 12 h |
| Cliente | `core/services/govbr_integration_services.py` | `GovBrServices`: payload e chamadas do serviço |
| Cliente | `core/services/govbr_integration_steps.py` | `GovBrSteps`: payload e chamadas da etapa |
| Cliente | `core/services/govbr_integration_handler.py` | Traduz a operação (`inserir`) no método (`create`) |
| Config | `core/services/payload.py` | Monta as URLs a partir de `GOVBR_SERVICE_URL` |
| Lote | `core/management/commands/integration_service_govbr.py` | Sincroniza serviços em lote |
| Lote | `core/management/commands/integration_steps_govbr.py` | Sincroniza etapas em lote |
| Lote | `core/management/commands/api_serpro_govbr.py` | Lista, confere e apaga direto na API |

Modelos e campos envolvidos:

| Modelo | Campo | Para quê |
|---|---|---|
| `Temas` (categoria) | `id_categoria_govbr` | Código da categoria no gov.br. Sem ele, nada vai |
| `Servicos` (carta) | `id_servico_govbr` | Id que o gov.br devolveu no inserir |
| `Jornada` (etapa) | `id_etapa_govbr` | Id da etapa no gov.br |
| `Jornada` | `canal_prestacao` | Lista de canais, unida por ` \| ` no envio |

Variáveis de ambiente: `GOVBR_SERVICE_URL`, `GOVBR_SERVICE_USER`, `GOVBR_SERVICE_PASSWORD` e `PORTAL_URL`.

## O fluxo

```mermaid
sequenceDiagram
  participant G as Gestor (Admin)
  participant S as Signal post_save
  participant C as Celery
  participant A as API gov.br (Serpro)
  G->>S: salva Servicos
  S->>S: decide a operação
  S->>C: govbr_service_task.apply_async
  C->>A: POST /autenticar (se não há token em cache)
  A-->>C: token no cabeçalho authorization
  C->>A: POST /servicoEstadual/inserir
  A-->>C: {"resposta": id}
  C->>C: grava Servicos.id_servico_govbr
  G->>S: salva Jornada (etapa)
  S->>C: govbr_step_task (só se o serviço já tem id)
  C->>A: POST /servicoEstadual/etapa/inserir
  A-->>C: {"resposta": id}
  C->>C: grava Jornada.id_etapa_govbr
```

## 1. O gatilho: salvar a carta

```python title="gerenciamento/signals/servicos_signals.py (resumo)"
@receiver(post_save, sender=Servicos)
def tracking_servico(sender, instance, created, **kwargs):
    try:
        govbr_service_integration_handler(instance)   # a cada save, criado ou editado
    except Exception:
        logger(levelname="ERROR", message="Erro ao integrar serviço com o gov.br", ...)
```

## 2. A regra: qual operação

```python title="gerenciamento/utils/govbr_service_integration.py"
def govbr_service_integration_handler(service, operation=None):
    if operation:
        return govbr_service_integration(service, operation)
    if service.ativo and not service.id_servico_govbr and service.tema.id_categoria_govbr:
        govbr_service_integration(service, "inserir")
    elif service.ativo and service.id_servico_govbr and service.tema.id_categoria_govbr:
        govbr_service_integration(service, "editar")
    elif (not service.ativo or not service.tema.id_categoria_govbr) and service.id_servico_govbr:
        govbr_service_integration(service, "despublicar")
```

| Situação da carta | Operação |
|---|---|
| Ativa, sem id e com categoria gov.br | `inserir` |
| Ativa, com id e com categoria gov.br | `editar` |
| Inativa ou sem categoria gov.br, com id | `despublicar` |
| Sem categoria gov.br e sem id | nada |

## 3. A fila: tarefa Celery

```python title="gerenciamento/tasks/govbr_services.py (resumo)"
@app.task()
def govbr_service_task(service_id, operation, id_service_govbr=None):
    service = Servicos.objects.select_related("tema").filter(id=service_id)
    integration = GovBrServices()
    if operation == "excluir":
        s = service.first()
        s.titulo = f"excluido_{agora} {s.titulo}"
        integration.update(s)                 # marca no gov.br antes de apagar
        integration.delete(id_service_govbr)
    else:
        novo_id = GovBrIntegrationHandler(integration).execute(service.first(), operation)
        if novo_id and operation == "inserir":
            service.update(id_servico_govbr=novo_id)
```

A tarefa da etapa (`govbr_step_task`) é igual, gravando `id_etapa_govbr`.

## 4. O cliente: autenticação e chamada

```python title="core/services/govbr_services_integration.py (resumo)"
class GovBrServicesIntegration:
    TOKEN_CACHE_KEY = "token_serpro"
    TOKEN_CACHE_TIMEOUT = 43200   # 12 horas

    def _authenticate(self):
        r = requests.post(config["autenticar"],
                          json={"email": GOVBR_SERVICE_USER, "senha": GOVBR_SERVICE_PASSWORD})
        token = r.headers.get("authorization")   # o token vem no cabeçalho
        cache.set(self.TOKEN_CACHE_KEY, token, self.TOKEN_CACHE_TIMEOUT)
        return token
```

```python title="core/services/govbr_integration_services.py (resumo)"
def send_request(self, method, payload, url):
    headers = {"Content-Type": "application/json", "Authorization": self.token, "Accept": "*/*"}
    response = requests.request(method, url, headers=headers, data=json.dumps(payload))
    response.raise_for_status()
    return response.json().get("resposta")      # id no gov.br
```

O payload, campo a campo, está em [Endpoints](endpoints.md#2-e-3-inserir-e-editar-servico).

## 5. As etapas

```python title="gerenciamento/signals/jornadas_signals.py (resumo)"
@receiver(post_save, sender=Jornada)
def tracking_jornada(sender, instance, created, **kwargs):
    if not instance.id_etapa_govbr and instance.servico.id_servico_govbr:
        govbr_step_task.apply_async(kwargs={"step_id": instance.id, "operation": "inserir"})
    elif instance.id_etapa_govbr and instance.servico.id_servico_govbr:
        govbr_step_task.apply_async(kwargs={"step_id": instance.id, "operation": "editar"})

@receiver(post_delete, sender=Jornada)
def tracking_jornada_delete(sender, instance, **kwargs):
    if instance.id_etapa_govbr and instance.servico.id_servico_govbr:
        govbr_step_task.apply_async(kwargs={"step_id": instance.id, "operation": "excluir",
                                            "id_step_govbr": instance.id_etapa_govbr})
```

## 6. Em lote

```bash
python manage.py integration_service_govbr                          # todos com categoria gov.br
python manage.py integration_service_govbr --naosincronizados True  # só os que não têm id
python manage.py integration_service_govbr --ids 10 20 --operation publicar
python manage.py integration_steps_govbr
python manage.py api_serpro_govbr --operation listar --inicio 16551 --fim 16600
```

O comando aplica a mesma regra do signal, sem fila, e registra cada serviço no log.

## Pontos fracos do AS IS

Servem de aviso para o TO BE:

- **Erro silencioso.** A falha só vai para o log. A carta é salva, o gestor não é avisado e ninguém tenta de novo:
  só no próximo save.
- **Sincroniza a cada save**, sem aprovação no meio. Um rascunho salvo vai para o gov.br.
- **Etapa órfã.** Etapa salva antes de a carta ter id não vai, e só vai se for salva de novo.
- **Todos os canais** da etapa vão juntos, sem prioridade.
- **Mudar a categoria** (perder o código gov.br) não despublica as cartas na hora: só quando cada uma for salva.
