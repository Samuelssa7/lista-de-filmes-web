# 🎬 Moviews

Aplicação web para buscar filmes e séries em tempo real, consumindo a API do [TMDB (The Movie Database)](https://www.themoviedb.org/). Além dos dados básicos, mostra classificação indicativa e em quais serviços de streaming o título está disponível no Brasil.

🔗 **Acesse online:** https://samuelssa7.github.io/moviews/

## Funcionalidades

- Busca simultânea de filmes e séries por nome
- Exibição de capa, sinopse, ano de lançamento e nota média
- Classificação indicativa (padrão Brasil)
- Ícones dos serviços de streaming disponíveis no Brasil (Netflix, Prime Video, Disney+, etc.)

## Tecnologias

- HTML5 e CSS3 (variáveis CSS para o tema)
- JavaScript (ES6+), com `async/await` para as chamadas à API
- Bootstrap 5.3 para o layout responsivo
- API do TMDB como fonte de dados

## Como rodar localmente

Este projeto não tem dependências de build — é só abrir o `index.html` no navegador:

```bash
git clone https://github.com/Samuelssa7/moviews.git
cd moviews
```

Depois é só abrir o arquivo `index.html` diretamente no navegador (ou usar a extensão "Live Server" do VS Code para evitar problemas de CORS).

> A chave de API do TMDB usada é uma chave pública de demonstração. Para uso próprio, gere sua chave gratuita em [themoviedb.org](https://www.themoviedb.org/settings/api) e substitua a constante `API_KEY` em `script.js`.

## Possíveis melhorias futuras

- Mover a chave de API para uma variável de ambiente
- Adicionar paginação nos resultados
- Criar página de detalhes para cada filme/série
