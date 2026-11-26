# AS IS — Como funciona (para o analista)

O gestor do órgão cuida da carta no **Admin** (Administração de Serviços). O envio para o gov.br acontece sozinho,
nos bastidores, cada vez que ele salva. Este é o caminho, tela a tela.

## Passo 1 — A categoria precisa ter o código do gov.br

Toda carta pertence a uma **categoria** (no código, "tema"). Em **Gerenciar → Categorias**, cada categoria tem o
campo **Categoria gov.br**, que liga a categoria do MS a uma categoria do portal gov.br.

![Tela Gerenciar Categoria com o campo Categoria gov.br](assets/prints/01-categoria-govbr.jpg)

!!! warning "Sem esse campo, a carta não vai"
    Se a categoria não tiver a Categoria gov.br (caso de categoria antiga, de antes do campo ser obrigatório),
    nenhuma carta dela é enviada. Se a categoria perder o código, as cartas que já estavam no gov.br saem de lá
    (são despublicadas) na próxima vez que forem salvas.

## Passo 2 — O gestor cadastra ou edita a carta

Em **Gerenciar → Serviços**, o gestor abre a carta e preenche o formulário: nome, público, nome popular,
categoria, órgão, setor, descrição e palavras-chave.

![Lista de serviços no Admin](assets/prints/02-lista-servicos.jpg)

![Formulário Gerenciar Serviço](assets/prints/03-editar-servico.jpg)

**Ao clicar em Salvar**, o Admin decide sozinho o que fazer no gov.br:

| A carta está… | O que acontece no gov.br |
|---|---|
| Ativa e nunca foi enviada | É **criada** lá, e o gov.br devolve um número (id) |
| Ativa e já foi enviada | É **atualizada** |
| Inativa, ou a categoria perdeu o código do gov.br | É **despublicada** |

O que vai para o gov.br:
- o **nome** da carta, com a sigla do órgão e do setor;
- a **descrição**, as **palavras-chave**, o **nome popular** e o **público**;
- o **link** da carta no ms.gov.br;
- o **telefone** do órgão.

## Passo 3 — As etapas vão depois da carta

Na carta, aba **Etapas**, cada etapa tem ordem, título, canal de prestação e conteúdo. Depois que a carta tem o id
do gov.br, cada etapa salva também vai para lá e recebe o próprio id (coluna **ID gov.br**).

![Etapas da carta com a coluna ID gov.br](assets/prints/04-etapas-id-govbr.jpg)

![Formulário Gerenciar Etapa do Serviço](assets/prints/05-cadastrar-etapa.jpg)

Etapa apagada no Admin é apagada no gov.br.

## O que o gestor não vê

- **Se o envio falhar** (gov.br fora do ar, senha do Serpro errada), a carta é salva normalmente no Admin. O erro
  fica só no registro técnico (log). Ninguém é avisado, e o Admin não tenta de novo sozinho: só no próximo salvar.
- **Etapa salva antes da carta ter id** não vai. Ela só vai quando for salva de novo, depois que a carta já estiver
  no gov.br.

## Perguntas comuns

**A carta não aparece no gov.br. Por quê?** Confira, nesta ordem: a carta está ativa? A categoria tem Categoria
gov.br? Se as duas estão certas, peça a quem cuida do sistema para olhar o log do envio.

**Mudei a categoria da carta. E aí?** No próximo salvar, a carta é atualizada no gov.br com a categoria nova.

**Preciso fazer algo para sincronizar?** Não. Basta salvar.
