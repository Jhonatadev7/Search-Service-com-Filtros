# 🔍 Search Service com Filtros Avançados

Motor de busca com full-text search, filtros dinâmicos, ordenação e paginação cursor-based.

## 🛠 Tecnologias
- Java 21 + Spring Boot 3.2
- PostgreSQL (full-text search com LIKE)
- Spring Data JPA com JPQL dinâmico
- Lombok

## 📋 Funcionalidades
- Busca full-text por nome e descrição
- Filtros dinâmicos: categoria, faixa de preço, rating mínimo
- Ordenação por: preço, rating, nome, data
- Paginação cursor-based (eficiente para grandes volumes)

## 🚀 Como rodar

```bash
docker-compose up -d
./mvnw spring-boot:run
```

## 📡 Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/search` | Busca com filtros |
| POST | `/api/search/products` | Adiciona produto |

### Exemplos de busca
```bash
# Busca simples
GET /api/search?query=notebook

# Com filtros
GET /api/search?category=electronics&minPrice=100&maxPrice=2000&sortBy=price&sortDir=asc

# Com cursor (próxima página)
GET /api/search?query=notebook&cursor={lastProductId}&pageSize=10
```

---
> Projeto desenvolvido por **Jhonata Breno** — Estudante de ADS | Backend Developer
