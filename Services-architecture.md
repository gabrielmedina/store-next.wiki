We use 2 services to store data:

1. [GraphCMS](https://graphcms.com/)
2. [Algolia](https://www.algolia.com/)

## GraphCMS

Used to store data. GraphCMS is the Headless CMS allowing you to build digital experiences the way you envisioned them - with all your backends, frontends, and services, working together in harmony.

## Algolia

Used to store searchable data. Algolia empowers Builders with the Search and Recommendation services they need to build world-class experiences.

## How it works

GraphCMS is the unit point to create/update/delete a data. He has the responsibility to co## mmunicate others system to keep your records fresh. 

We use GraphCMS Hooks to sinalize when a data changes for the Next.js API and the API will handle to push the data to others services.

<img width="1168" alt="services-architecture" src="https://user-images.githubusercontent.com/2979365/178341869-0724ad12-f1dc-4955-8d52-4b6537597ada.png">