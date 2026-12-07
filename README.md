<div align="center">

# Orla Imobiliária

**Lugares para viver**

Um portfólio imobiliário conceitual que aproxima arquitetura, natureza e diferentes formas de morar no Ceará.

[**Explorar o site ↗**](https://orla-imobiliaria.vercel.app/) · [Empreendimentos](#empreendimentos) · [Rodar localmente](#rodar-localmente)

`HTML` · `CSS` · `JavaScript` · `Vercel`

<img src="./dist/assets/casa-800.webp" alt="Casa contemporânea de pedra e madeira, com piscina, palmeiras e vista para o mar" width="800">

<sub>Casa das Marés, Flecheiras · Perspectiva conceitual gerada por IA</sub>

</div>

## Sobre o projeto

A Orla é uma imobiliária fictícia criada como projeto de portfólio. O site apresenta três empreendimentos conceituais em uma experiência que começa pela arquitetura e pela paisagem, passa pelos detalhes de cada imóvel e termina em um formulário demonstrativo de orçamento.

## Empreendimentos

| Projeto | Localização | Conceito |
| --- | --- | --- |
| [Casa das Marés](https://orla-imobiliaria.vercel.app/casa-das-mares) | Flecheiras, Ceará | Uma casa aberta à brisa, com pedra natural, madeira e vista para o mar. |
| [Jardim do Sol](https://orla-imobiliaria.vercel.app/jardim-do-sol) | Meireles, Fortaleza | Apartamentos com varandas ajardinadas que trazem verde para a rotina urbana. |
| [Alto do Parque](https://orla-imobiliaria.vercel.app/alto-do-parque) | Cocó, Fortaleza | Apartamentos com ambientes amplos e uma relação próxima com a natureza. |

## Destaques

- **Catálogo interativo:** filtre casas e apartamentos e explore os detalhes de cada empreendimento.
- **Galerias ampliáveis:** veja as perspectivas arquitetônicas em tela ampliada. No celular, a navegação inclui gestos de deslize.
- **Experiência responsiva:** abertura animada, navegação inferior no celular e imagens WebP em diferentes tamanhos.
- **Acessibilidade:** link para pular ao conteúdo, controles por teclado e respeito à preferência por movimento reduzido.
- **Orçamento demonstrativo:** o navegador valida o formulário e gera um resumo em JSON para download, sem enviar os dados a um servidor.

## Rodar localmente

Pré-requisito: **Python 3**. O projeto é estático: não precisa de npm, dependências de build nem banco de dados.

```bash
git clone https://github.com/roberthdasilva/orla-imobiliaria.git
cd orla-imobiliaria
python -m http.server 4173 --directory dist
```

Abra [localhost:4173](http://localhost:4173). No Windows, se o comando `python` não for reconhecido, tente `py -3 -m http.server 4173 --directory dist`.

## Estrutura do projeto

```text
orla-imobiliaria/
├── dist/
│   ├── index.html          # Página inicial
│   ├── projetos.html       # Catálogo de empreendimentos
│   ├── orcamento.html      # Formulário demonstrativo
│   └── assets/             # Imagens WebP, estilos e scripts
├── vercel.json             # Configuração de publicação
└── README.md
```

O catálogo de empreendimentos fica em [`dist/assets/app.js`](./dist/assets/app.js).

## Publicação

Na Vercel, importe o repositório usando o preset **Other**, sem comando de build. O arquivo [`vercel.json`](./vercel.json) define `dist` como diretório de saída e ativa URLs sem a extensão `.html`.

## Referências visuais

[Pyzhevsky Estate](https://pyzhevsky.estate/) · [FIND Real Estate](https://www.findrealestate.com/) · [Azimute Residencial](https://azimuteresidencial.com.br/)

---

**Nota:** a marca, os imóveis, os preços e as metragens são fictícios. As imagens são perspectivas conceituais geradas por IA e não representam plantas, fotos ou documentação técnica de imóveis reais.
