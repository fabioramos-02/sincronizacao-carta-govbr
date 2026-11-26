# Do AS IS ao TO BE

Este guia descreve o **AS IS**: como o Admin da EDS sincroniza a carta com o gov.br hoje. É a base para o **TO BE**: o
CMS da X-VIA, que substitui o Admin, precisa fazer o mesmo envio, corrigindo os pontos fracos.

## O que já está decidido (TFS)

| Decisão | De onde vem |
|---|---|
| **Sincroniza ao aprovar.** No TO BE, as alterações vão para o gov.br quando o Aprovador aprova a carta, junto com a publicação no Portal Único | Pacote TO BE da carta de serviço, v5 (PBI #1346152) |
| **Um canal por etapa.** Vai um canal só, pela prioridade **Digital > Semipresencial > Presencial** | Duda, 05/11/2026 (#1373644); decisão registrada na #1372623 |
| **A API é a do gov.br.** O TO BE segue a documentação do governo federal e não a reescreve | Pacote TO BE, seção 5 (Escopo 3) |
| **Credenciais de homologação** foram entregues à X-VIA em 19/08/2026 (protocolo 2026063162511) | #1354073 e #1354074 |

## AS IS × TO BE

| Tema | AS IS (Admin da EDS) | TO BE (CMS da X-VIA) |
|---|---|---|
| Quando envia | A cada save da carta | Na aprovação do Aprovador |
| Canais da etapa | Todos, unidos por ` \| ` | Um só, pela prioridade Digital > Semipresencial > Presencial |
| Erro de envio | Só no log | Avisar quem publicou *(proposta)* |
| Nova tentativa | Só no próximo save | Fila com nova tentativa *(proposta)* |
| Categoria | `Temas.id_categoria_govbr` | Falta definir no CMS (o TO BE de Categorias não trata do código gov.br) |
| Ids do gov.br | `id_servico_govbr`, `id_etapa_govbr` | Herdar os ids do Admin na migração, para não duplicar *(a definir)* |
| Organização da carta | Por etapa (igual ao gov.br) | Por canal; a conversão vale só no envio |

## O que o CMS precisa ter

1. Credencial do Serpro no ambiente do CMS (homologação já entregue; produção a pedir).
2. Código da categoria gov.br em cada categoria do CMS.
3. Campos para o id do serviço e de cada etapa no gov.br.
4. Envio na aprovação, numa fila:
   - publicada e sem id → inserir;
   - com id → editar;
   - inativada ou sem categoria → despublicar.
5. Etapas só depois do serviço, cada uma com **um** canal pela prioridade.
6. Erro visível para quem publicou, com nova tentativa.
7. Migração que herda os ids que o Admin já tem.

## Em aberto

| Ponto | Por quê |
|---|---|
| Herança dos ids | Os ids atuais estão no banco do Admin. Sem herdar, o CMS cria serviços duplicados no gov.br |
| De-para da categoria | O código da categoria do gov.br não existe no CMS hoje |
| Credencial de produção | Só a de homologação foi entregue |

## Onde isso está no TFS

| Item | O que é |
|---|---|
| PBI #1368460 | Definição de envio das cartas do CMS para a API do gov.br (feito) |
| Task #1368624 | Integração do CMS com a API do gov.br (X-VIA, a fazer) |
| Task #1368626 | Homologação da integração (X-VIA, a fazer) |
| PBI #1368465 | Solicitar a API para integrar com a carta do gov.br |
| Task #1372624 | Este mapeamento do AS IS |

## Checklist de pronto do TO BE

- [ ] Credencial do Serpro configurada no CMS.
- [ ] Categoria do CMS com o código do gov.br.
- [ ] Carta aprovada aparece no gov.br e o id fica salvo.
- [ ] Editar e aprovar atualiza o gov.br. Inativar tira do gov.br.
- [ ] Etapas na ordem certa, com um canal só, pela prioridade.
- [ ] Erro de envio aparece para quem publicou.
- [ ] Ids herdados do Admin, sem serviço duplicado.
