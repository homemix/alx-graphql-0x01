# 🚀 Rick & Morty GraphQL Project

This project demonstrates how to query the **Rick & Morty GraphQL API** and use the results inside a **Next.js + TypeScript + Apollo Client** application.

---

## 🧪 Episode Query (GraphQL)

Query used to fetch a specific episode by its **ID**, returning details such as the name, air date, and episode code.

### 📌 Sample Query
```graphql
query getEpisodeDetails($episodeId: ID!) {
  episode(id: $episodeId) {
    id
    name
    air_date
    episode
  }
}
