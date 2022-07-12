We use 2 services to store data:

1. [Hygraph](https://hygraph.com/)
2. [Algolia](https://www.algolia.com/)

## Hygraph

Used to store data. Hygraph is the Headless CMS allowing you to build digital experiences the way you envisioned them - with all your backends, frontends, and services, working together in harmony.

## Algolia

Used to store searchable data. Algolia empowers Builders with the Search and Recommendation services they need to build world-class experiences.

## How it works

Hygraph is the unique point to create/update/delete a data. He has the responsibility to communicate others system to keep your records fresh.

We use Hygraph Hooks to sinalize when a data changes for the Next.js API and the API will handle to push the data to others services.

<img width="1168" alt="services" src="https://user-images.githubusercontent.com/2979365/178527061-0bde0391-798e-448d-896b-15ceea198f29.png">