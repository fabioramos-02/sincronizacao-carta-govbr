# Sincronização da carta com o gov.br

Guia da **SETDIG — Secretaria-Executiva de Transformação Digital** (SGD) sobre como o Admin do Portal Único (EDS,
repositório `k0802-admin`) envia a carta de serviço ao portal de serviços estaduais do gov.br. É para o analista de
negócio, para o dev e para quem vai levar a integração ao CMS da X-VIA.

Publicado em <https://fabioramos-02.github.io/sincronizacao-carta-govbr/>. A apresentação está em
`docs/apresentacao/index.html`.

Demanda no TFS: task 1372624, no PBI 1368460.

## Como rodar

```bash
pip install -r requirements.txt
python -m mkdocs serve -a 127.0.0.1:8002
python -m mkdocs build --strict   # antes de publicar
```

O push no `master` publica pelo GitHub Actions (`.github/workflows/gh-pages.yml`).

## Regra deste repositório

Repositório público: nada de senha, token, URL de homologação ou dado pessoal no texto, nos trechos de código ou nos
prints.
