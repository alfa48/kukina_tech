<p align="center">
  <img src="brand/logo.svg" alt="Kukina Tech" width="260">
</p>

# Kukina Tech

Site institucional da Kukina Tech, empresa especializada em websites responsivos, aplicativos mobile e desktop, sistemas de gestão e APIs RESTful.

**Site:** https://alfa48.github.io/kukina_tech/

## Identidade visual

Minimalista e profissional: poucas cores, uma fonte e artes próprias em SVG.

| Elemento | Valor |
|---|---|
| Azul-marinho (texto e fundos escuros) | `#0B1B3A` |
| Azul de destaque (botões e links) | `#2F6BFF` |
| Texto | `#3B4660` |
| Fundo alternativo | `#F6F8FC` |
| Bordas | `#E3E8F2` |
| Fonte | [Inter](https://fonts.google.com/specimen/Inter) (400–700) |

### Arquivos da marca

| Arquivo | Uso |
|---|---|
| [`brand/logo.svg`](brand/logo.svg) | Logo completo (símbolo + nome) |
| [`brand/logo-mark.svg`](brand/logo-mark.svg) | Só o símbolo "K", para avatares e espaços pequenos |
| [`favicon.svg`](favicon.svg) | Ícone da aba do navegador |
| [`brand/hero.svg`](brand/hero.svg) | Ilustração do topo do site |

## Estrutura

```
index.html        página única
css/styles.css    estilos (cores em variáveis no :root)
brand/            logo e ilustrações
favicon.svg
```

## Rodar localmente

Site estático, sem build:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Publicação

Publicado pelo GitHub Pages a partir da branch `main`. Cada push atualiza o site.
