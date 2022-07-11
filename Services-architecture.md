We use 2 services to store data:

1. [GraphCMS](https://graphcms.com/)
2. [Algolia](https://www.algolia.com/)

## GraphCMS

Used to store data. GraphCMS is the Headless CMS allowing you to build digital experiences the way you envisioned them - with all your backends, frontends, and services, working together in harmony.

## Algolia

Used to store searchable data. Algolia empowers Builders with the Search and Recommendation services they need to build world-class experiences.

## How it works

GraphCMS is the unique point to create/update/delete a data. He has the responsibility to communicate others system to keep your records fresh.

We use GraphCMS Hooks to sinalize when a data changes for the Next.js API and the API will handle to push the data to others services.

<img width="1168" alt="services-architecture" src="https://user-images.githubusercontent.com/2979365/178344001-c84da751-dda7-46b6-9b6b-a4ec06bcd4ef.png">