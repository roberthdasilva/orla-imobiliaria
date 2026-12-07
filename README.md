# Orla — Lugares para viver

Site de portfólio de uma imobiliária fictícia, com imagens originais geradas por IA.

## Recursos

- Páginas de apresentação, experiência e três empreendimentos conceituais.
- Galeria com filtros e ampliação de imagens.
- Abertura animada inspirada na FIND, adaptada à marca Orla.
- Design mobile com navegação inferior, galerias por deslize e imagens responsivas.
- Formulário com validação e download de resumo em JSON, sem envio de dados.
- Navegação acessível e suporte a movimento reduzido.

## Tecnologias

HTML, CSS e JavaScript. Sem dependências ou etapa de build.

## Executar localmente

```sh
python -m http.server 4173 --directory dist
```

Acesse http://localhost:4173.

## Vercel

Importe o repositório e use o preset Other. A pasta de saída é dist, definida em vercel.json. Não é necessário comando de build.

## Conteúdo ilustrativo

Marca, imóveis, preços e metragens são fictícios. Imagens geradas por IA, otimizadas para WebP. O formulário não transmite ou armazena os dados no servidor; o download é produzido localmente no navegador.

## Referências visuais

- https://pyzhevsky.estate/
- https://www.findrealestate.com/
- https://azimuteresidencial.com.br/
