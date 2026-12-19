# QA Manual & API Testing Portfolio

This repository contains my Postman REST API test collection (`QA_Portfolio_REST_API.postman_collection.json`, Collection Format v2.1.0) covering CRUD operations, query parameter filtering, and negative testing against JSONPlaceholder (`https://jsonplaceholder.typicode.com`).

## Collection Runner Summary
- **Requests:** 6
- **Assertions:** 13 passed, 0 failed, 0 errors
- **Duration:** 2s 521ms (Avg. response time: 246 ms)

## Endpoints Covered
| Request | Method & Endpoint | Expected Status | Assertions |
| :--- | :--- | :---: | :---: |
| Fetch Single Post | `GET /posts/1` | 200 | 4 (status, JSON header, `id` = 1, `< 1000ms`) |
| Create Post | `POST /posts` | 201 | 2 (status, `id` = 101, title matches) |
| Update Post | `PUT /posts/1` | 200 | 2 (status, updated title matches) |
| Remove Post | `DELETE /posts/1` | 200 | 2 (status, empty `{}` body) |
| Filter Posts by userId | `GET /posts?userId=1` | 200 | 2 (status, non-empty array, all `userId` = 1) |
| Non-Existent Post (404) | `GET /posts/9999` | 404 | 1 (status) |

*Note: JSONPlaceholder simulates `POST`, `PUT`, and `DELETE` requests rather than persisting changes to a database.*

## How to Run Locally
1. Open Postman and click **Import**.
2. Select `QA_Portfolio_REST_API.postman_collection.json`.
3. Open the collection menu (`...`) → **Run** → **Start run**.

## Execution Screenshots
![Runner Results Part 1](runner_results_part1.png)
![Runner Results Part 2](runner_results_part2.png)
