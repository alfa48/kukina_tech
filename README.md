<p align="center">
  <img src="brand/logo-k.svg" alt="Kukina Tech" width="120">
</p>

# Kukina Tech

Site institucional da Kukina Tech, empresa especializada em websites responsivos, aplicações móveis e para computador, sistemas de gestão e APIs RESTful.

**Site:** https://alfa48.github.io/kukina_tech/

## Identidade visual

Estúdio de engenharia: azul-marinho profundo, grelha de desenho técnico e o "K" com as suas linhas de construção, que se desenha sozinho no topo do site.

| Elemento | Valor |
|---|---|
| Azul-marinho (texto e fundos escuros) | `#0B1B3A` |
| Azul de destaque (botões e links) | `#2F6BFF` |
| Texto | `#3B4660` |
| Fundo alternativo | `#F6F8FC` |
| Bordas | `#E3E8F2` |
| Fonte principal (também no nome "Kukina Tech") | [Inter](https://fonts.google.com/specimen/Inter) (400–700) |
| Fonte de destaque (palavras em itálico nos títulos) | [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) |
| Fundo escuro (topo, compromissos, contacto) | `#08142B` |

### Ficheiros da marca

| Ficheiro | Uso |
|---|---|
| [`brand/logo-k.svg`](brand/logo-k.svg) | Símbolo "K" em estilo desenho técnico, com as linhas de construção |
| [`brand/logo-k-small.svg`](brand/logo-k-small.svg) | "K" sem linhas, para tamanhos pequenos (aba, rodapé) |
| [`brand/logo/`](brand/logo/) | Kit do logo em SVG e PNG (fundo transparente): horizontal, vertical, símbolo, símbolo simples e ícone de aplicação, com versões negativas para fundo escuro. Visão geral em [`kukina-apresentacao.png`](brand/logo/kukina-apresentacao.png) |

## Estrutura

```
index.html        página única
css/styles.css    estilos (cores em variáveis no :root)
brand/            logo, favicon e ilustrações
```

## Executar localmente

Site estático, sem compilação:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Publicação

Publicado pelo GitHub Pages a partir do ramo `main`. Cada push atualiza o site.
