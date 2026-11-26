# Roteiro para o CMS da X-VIA

Para quem vai fazer o CMS da X-VIA publicar a carta no gov.br (PBI "Publicar serviço novo do CMS na API do gov.br").
O Admin da EDS já faz isso hoje. Este é o mínimo para repetir.

## O que repetir

1. **Credencial do Serpro.** Usuário, senha e URL da API do estaleiro (as mesmas variáveis
   `GOVBR_SERVICE_*` do Admin). A SGD já repassou as credenciais de homologação à X-VIA.
2. **De-para de categoria.** Cada categoria do CMS precisa do código da categoria do gov.br (`idCategoria`). Sem
   ele, o serviço não vai. No Admin, isso fica no tema.
3. **Guardar o id que volta.** Um campo no serviço (`id_servico_govbr`) e outro na etapa (`id_etapa_govbr`). Sem
   o id, não dá para editar nem despublicar depois.
4. **Disparar ao publicar ou salvar**, numa fila, para não travar o gestor:
   - serviço publicado e sem id → **inserir**;
   - com id → **editar**;
   - despublicado ou sem categoria → **despublicar**.
5. **Etapas depois do serviço.** Só enviar etapa quando o serviço já tiver id.
6. **Mostrar o erro.** O Admin só grava no log. No CMS, vale avisar quem publicou que o envio ao gov.br falhou.

## O que falta decidir

| Ponto | Por quê | Onde |
|---|---|---|
| Etapa × canal | O gov.br agrupa por etapa; o portal novo, por canal. Precisa de uma regra de conversão | #1372623 |
| Serviços que já estão no gov.br | Os ids atuais estão no banco do Admin. Para não duplicar, o CMS precisa herdar esses ids na migração | a definir |
| Quem mantém o de-para de categoria | O código da categoria do gov.br não existe no CMS hoje | a definir |

## Checklist de pronto

- [ ] Credencial do Serpro configurada no ambiente do CMS.
- [ ] Categoria do CMS com o código do gov.br.
- [ ] Serviço publicado aparece no gov.br e o id fica salvo.
- [ ] Editar a carta atualiza o gov.br. Despublicar tira do gov.br.
- [ ] Etapas aparecem na ordem certa.
- [ ] Erro de envio aparece para quem publicou.
- [ ] Os ids que vieram do Admin foram herdados, sem serviço duplicado.
