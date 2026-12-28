# Site do Aedes Vigilance

Site estático em Jekyll, montado pelo próprio GitHub Pages. Não é preciso instalar nada.

## Publicar

1. Na organização `aedes-vigilance`, crie um repositório público com o nome `aedes-vigilance.github.io`.
2. Envie todo o conteúdo desta pasta para a raiz do repositório, na branch `main`.
3. Em Settings > Pages, escolha "Deploy from a branch", `main` e `/ (root)`.

O site fica em https://aedes-vigilance.github.io. Se o endereço mudar, troque `url` em `_config.yml`.

## Atualizar

Edite os arquivos pelo site do GitHub. As páginas em português e inglês são refeitas a cada alteração.

| O que mudar | Arquivo |
| --- | --- |
| Pessoas | `_data/equipe.yml` |
| Publicações | `_data/publicacoes.yml` |
| Orientações | `_data/formacao.yml` |
| Notícias | `_data/noticias.yml` |
| Vídeos | `_data/videos.yml` |
| Instituições e apoio | `_data/instituicoes.yml` |
| Demais textos | `_data/textos/pt.yml` e `_data/textos/en.yml` |

Para adicionar uma pessoa, copie este bloco para o fim de `_data/equipe.yml`:

```yaml
- nome: Nome Completo
  instituicao: UFRGS
  grupo: integrante
  papel: { pt: Doutorado, en: PhD student }
  link: https://exemplo.br
```

`grupo` pode ser `integrante` ou `colaborador`. `papel` e `link` são opcionais.
