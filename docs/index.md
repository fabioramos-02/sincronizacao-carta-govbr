# Sincronização da carta com o gov.br

Guia da **SETDIG — Secretaria-Executiva de Transformação Digital** sobre como o Admin do Portal Único, feito pela
EDS, envia a carta de serviço para o portal de serviços do gov.br.

## Em 1 minuto

- **O que vai:** cada carta de serviço do Admin vira um **serviço estadual** no gov.br, e cada etapa da carta vira
  uma **etapa** desse serviço.
- **Para onde:** para a API do portal de serviços estaduais do gov.br, mantida pelo Serpro (o "estaleiro").
- **Quando:** **na hora em que alguém salva** a carta ou uma etapa no Admin. Ninguém aperta botão de sincronizar.
- **Condição:** a categoria (tema) da carta precisa ter o **código da categoria do gov.br** preenchido. Sem ele, a
  carta não vai.
- **O que volta:** o gov.br devolve um número (id) para o serviço e para cada etapa. O Admin guarda esse número para
  editar depois.

```mermaid
flowchart LR
  A[Gestor salva a carta no Admin] --> B{Categoria tem<br>código do gov.br?}
  B -- não --> X[Não envia]
  B -- sim --> C[Fila de tarefas]
  C --> D[API do gov.br<br>Serpro]
  D --> E[gov.br devolve o id]
  E --> F[Admin guarda o id]
```

## Para quem é

| Você é | Leia |
|---|---|
| Analista de negócio | [Como funciona](como-funciona.md): o que o gestor faz no Admin e o que acontece no gov.br |
| Dev | [Para o dev](para-o-dev.md): arquivos, payload campo a campo, regras e erros |
| Quem vai levar isso para o CMS da X-VIA | [Roteiro para o CMS](roteiro-cms.md): o que repetir e o que falta decidir |

A [apresentação](apresentacao/index.html) mostra o mesmo passo a passo em slides.

!!! info "De onde vem este guia"
    Do código do repositório `k0802-admin` (grupo EDS no GitLab), lido em 26/11/2026, e das telas do Admin de
    homologação. Senhas, tokens e endereços internos ficaram de fora.
