# Database (T2W)
Le but de cette base de données est de stocker les sources et les articles publiés par ces dernières. Il faut aussi que chaque article soit rattachés à une catégorie, un sujet principal (si existe) et à des tags.

Par la suite, on aimerai que plusieurs utilisateurs puisse se connecter à ce service de veille techno, il faut donc une table pour stocker les utilisateurs et une autre pour stocker les favoris (`is_fav`)et si un article à été lu ou non (`is_read`).

## MCD
![sc_mcd](./screenshots/mcd01.png)<br>
*Screeshot 01 : MCD_01 bdd, Looping*

## MLD
```txt
SOURCES = (id_source (PK), source_name, freq, url_source);
CATEGORIES = (id_category (PK), label);
TAGS = (id_tag (PK), label);
TOPICS = (id_topic (PK), title, description, created_at);
USERS = (id_user (PK), username);
ARTICLES = (id_article (PK), title, fetched_at, description, content, published_date, url, id_topic (FK)*, id_source (FK));
classed = (PK (id_category (FK), id_article (FK)));
associated = (PK (id_article (FK), id_tag (FK)));
interaction = (PK (id_article (FK), id_user (FK)), is_read, is_fav);

*nullable
```

> **Remarque** : <br>
> On note ici que `id_topic` peu être **null**, car comme dit plus haut, un article peut ne pas faire parti d'un sujet spécifique.