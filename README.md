# GSC Sistemas — site institucional

Site da GSC Sistemas, estúdio de desenvolvimento web e automação em Goiânia, GO. O objetivo é permitir que um pequeno negócio conheça os serviços, avalie exemplos de projetos e solicite orçamento sem precisar preencher um cadastro.

**[Acessar o site](https://gsc-sistemas.vercel.app/) · [Portfólio](https://gsc-sistemas.vercel.app/#portfolio)**

## O que foi desenvolvido

- Catálogo de serviços com preços de referência e carrinho persistente no navegador.
- Solicitação de orçamento pelo WhatsApp com os itens selecionados e uma estimativa inicial.
- Portfólio com um projeto publicado para uma prestadora de serviços e demonstrações separadas por segmento.
- Prévia interativa de serviços e simulação de agendamento e atendimento.
- Layout responsivo, navegação por teclado, tratamento de preferências de movimento reduzido e metadados para compartilhamento e busca.

A simulação de agendamento não envia mensagens reais. O carrinho não processa pagamentos: o cliente solicita orçamento e a contratação é combinada diretamente com a GSC.

## Decisões técnicas

O site usa HTML, CSS e JavaScript puro, sem dependências de runtime ou etapa de compilação. A lógica do carrinho utiliza `localStorage` e confere os serviços selecionados com o catálogo atual. Os links de orçamento são montados com mensagens codificadas, e a publicação está configurada para a Vercel.

| Arquivo | Finalidade |
| --- | --- |
| `index.html` | Interface, estilos, catálogo e interações |
| `hero.jpg`, `og.jpg` | Imagens da página e do compartilhamento |
| `robots.txt`, `sitemap.xml` | Orientação de indexação |
| `vercel.json` | Configuração de URLs e cabeçalhos HTTP |

## Executar localmente

Não é necessário instalar dependências JavaScript.

```sh
python -m http.server 8000
```

Acesse `http://localhost:8000`. Em um ambiente com Python 3 disponível como `python3`, use `python3 -m http.server 8000`.

### Roteiro para verificar

1. Abrir o catálogo, adicionar e remover um serviço e recarregar a página para conferir a persistência.
2. Abrir o orçamento e verificar se a mensagem contém os serviços escolhidos, sem enviá-la.
3. Navegar pelas demonstrações e verificar o fluxo simulado de agendamento.
4. Testar em uma janela estreita, por teclado e com movimento reduzido.

## Outras informações

O repositório é do site institucional, não dos projetos de clientes. Os exemplos de portfólio são demonstrações, salvo os que o próprio site identifica como projeto publicado.

Desenvolvimento: **GSC Sistemas**.
