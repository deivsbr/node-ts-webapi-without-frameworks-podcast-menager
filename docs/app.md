# Nome do Aplicativo
Podcast Manager

# Descrição
Um app ao estilo netflix, aonde possa centralizar diferentes episódios de podcast 
separados por categoria

# Domínio
Podcasts feito em vídeo

# Features
    - Listar os episódios do podcast em sessões de categorias
     - [saúde, bodybuilder, mentalidade, humor]
    - Filtrar episódios por nome de podcast

## Como 

#### Feature: 
    Listar os episódios podcasts em sessões de categorias

### Como vou implementar:
    Vou retornar em uma api rest o nome do podcast, nome do episódio, imagem de capa, link.

GET: retorna lista de episódios

response: 


```js
[
    {
    podcastName: "flow",
    episode: "CBUM - Flow #319",
    cover: "https://i.ytimg.com/vi/65bkXUmVMW4/hqdefault.jpg?sqp=-oaymwFBCPYBEIoBSFryq4qpAzMIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB8AEB-AG2CIACgA-KAgwIABABGFUgXihlMA8=&rs=AOn4CLBBgRBcUGyOS1Vo3YZp47WTgaFimA",
    link: "https://www.youtube.com/watch?v=65bkXUmVMW4",
    categories: ["saúde", "bodybuilder"]
},

    {
    podcastName: "flow",
    episode: "RUBENS BARRICHELLO - Flow #339",
    cover: "https://i.ytimg.com/vi/4KDGTdiOV4I/maxresdefault.jpg",
    link: "https://www.youtube.com/watch?v=64KDGTdiOV4I",
    categories: ["esporte", "corrida"]
},
]
```

