# AS IS — Endpoints da API do gov.br

Os endpoints da **API de serviços estaduais do gov.br** (Serpro, o "estaleiro") que o Admin da EDS usa hoje. Todos
partem da mesma base, que no Admin fica na variável `GOVBR_SERVICE_URL`.

!!! info "Documentação oficial"
    A API tem Swagger nos ambientes de homologação e produção, mantido pelo Serpro. A SGD tem as credenciais de
    homologação (protocolo 2026063162511) e já as repassou à X-VIA. O endereço do Swagger não vai neste guia
    público: peça à SGD.

## Resumo

| # | Operação | Método | Caminho | Quando o Admin chama |
|---|---|---|---|---|
| 1 | Autenticar | `POST` | `/autenticar` | Antes de qualquer chamada, se o token não estiver em cache (vale 12 h) |
| 2 | Inserir serviço | `POST` | `/servicoEstadual/inserir` | Carta ativa salva pela primeira vez, com categoria gov.br |
| 3 | Editar serviço | `PUT` | `/servicoEstadual/editar/{id}` | Carta ativa que já tem id do gov.br é salva |
| 4 | Publicar serviço | `PUT` | `/servicoEstadual/publicar/{id}` | Só pelo comando em lote (`--operation publicar`) |
| 5 | Despublicar serviço | `PUT` | `/servicoEstadual/despublicar/{id}` | Carta inativa, ou categoria sem código gov.br, é salva |
| 6 | Excluir serviço | `DELETE` | `/servicoEstadual/excluir/{id}` | Exclusão (antes, o título é editado para `excluido_<data> …`) |
| 7 | Obter serviço | `GET` | `/servicoEstadual/{id}` | Só nos comandos de conferência (`api_serpro_govbr`) |
| 8 | Inserir etapa | `POST` | `/servicoEstadual/etapa/inserir` | Etapa salva, quando a carta já tem id e a etapa ainda não |
| 9 | Editar etapa | `PUT` | `/servicoEstadual/etapa/editar/{id}` | Etapa que já tem id é salva |
| 10 | Excluir etapa | `DELETE` | `/servicoEstadual/etapa/excluir/{id}` | Etapa apagada no Admin |

Cabeçalhos de todas as chamadas, menos a de autenticar:

```http
Content-Type: application/json
Accept: */*
Authorization: <token devolvido pelo /autenticar>
```

Resposta de sucesso das operações de serviço e etapa: `{"resposta": <id>}`. O Admin só usa o `resposta` no
**inserir**, para gravar o id.

## 1. Autenticar

```http
POST /autenticar
Content-Type: application/json
```

```json
{ "email": "<GOVBR_SERVICE_USER>", "senha": "<GOVBR_SERVICE_PASSWORD>" }
```

O token **não** vem no corpo: vem no **cabeçalho** `authorization` da resposta. O Admin guarda no cache do Django
(chave `token_serpro`, 12 horas).

## 2 e 3. Inserir e editar serviço

```http
POST /servicoEstadual/inserir
PUT  /servicoEstadual/editar/{id_servico_govbr}
```

Corpo (exemplo com valores fictícios):

```json
{
  "uf": "MS",
  "idCategoria": 9,
  "nomeServico": "Aderir ao programa X - IAGRO - DDSA",
  "siglaServico": "",
  "descricaoServico": "<p>O que é este serviço…</p>",
  "statusServico": "P",
  "tagsServico": "Adesão | Programa | IAGRO",
  "nomesPopulares": "Formulário de adesão",
  "solicitanteServico": "Cidadão, Empresa",
  "url": "https://www.ms.gov.br/<categoria>/<slug>",
  "linkServicoDigital": "https://www.ms.gov.br/<categoria>/<slug>",
  "cidade": "",
  "contato": "(67) 0000-0000"
}
```

| Campo | De onde vem no Admin | Regra |
|---|---|---|
| `uf` | fixo | Sempre `MS` |
| `idCategoria` | `servico.tema.id_categoria_govbr` | Obrigatório. Sem ele, o Admin não envia |
| `nomeServico` | `titulo` + sigla do órgão + sigla do setor | Separados por ` - ` e cortados em 200 caracteres |
| `siglaServico` | — | Vazio |
| `descricaoServico` | `descricao` | HTML do editor |
| `statusServico` | — | Sempre `P` |
| `tagsServico` | `palavra_chave` | Vírgulas viram ` \| `. Sem palavra-chave, vai `\|` |
| `nomesPopulares` | `nome_popular` | Vazio se não houver |
| `solicitanteServico` | `publico_especifico_listagem()` | Público marcado na carta |
| `url`, `linkServicoDigital` | `PORTAL_URL/<categoria>/<slug>` | O mesmo link nos dois campos |
| `cidade` | — | Vazio |
| `contato` | `orgao.contatoOrgao.telefone` | Espaço em branco se não houver |

## 4 e 5. Publicar e despublicar

```http
PUT /servicoEstadual/publicar/{id_servico_govbr}
PUT /servicoEstadual/despublicar/{id_servico_govbr}
```

O Admin manda o mesmo corpo do serviço. No uso diário só o **despublicar** é chamado sozinho. O **publicar** fica
para o comando em lote.

## 6. Excluir serviço

```http
DELETE /servicoEstadual/excluir/{id_servico_govbr}
```

Antes do `DELETE`, o Admin faz um **editar** trocando o título para `excluido_<AAAA-MM-DD_HH-MM-SS> <título>`. Assim,
se a exclusão falhar, o serviço fica marcado no gov.br.

## 7. Obter serviço

```http
GET /servicoEstadual/{id_servico_govbr}
```

Usado pelo comando `api_serpro_govbr` para listar e conferir o que está no gov.br por faixa de ids.

## 8 e 9. Inserir e editar etapa

```http
POST /servicoEstadual/etapa/inserir
PUT  /servicoEstadual/etapa/editar/{id_etapa_govbr}
```

```json
{
  "idServico": 16551,
  "ordemEtapa": 1,
  "nomeEtapa": "Preencher o formulário",
  "descricaoEtapa": "<p>Acesse o formulário…</p>",
  "canaisPrestacaoEtapa": "Online | Presencial",
  "documentacaoEtapa": "",
  "tempoDuracao": ""
}
```

| Campo | De onde vem | Regra |
|---|---|---|
| `idServico` | `jornada.servico.id_servico_govbr` | Sem ele, a etapa não vai |
| `ordemEtapa` | `ordem` | |
| `nomeEtapa` | `titulo` | |
| `descricaoEtapa` | `conteudo` | HTML do editor |
| `canaisPrestacaoEtapa` | `canal_prestacao` (lista) | Unidos por ` \| `. No AS IS vão **todos** os canais da etapa |
| `documentacaoEtapa`, `tempoDuracao` | — | Vazios |

## 10. Excluir etapa

```http
DELETE /servicoEstadual/etapa/excluir/{id_etapa_govbr}
```

Disparado pelo `post_delete` da etapa no Admin.
