# 🏦 Banking API — Pipeline DevSecOps

[![Banking API CI Pipeline](https://github.com/Joaovac08/banking-api-devops/actions/workflows/ci.yml/badge.svg)](https://github.com/Joaovac08/banking-api-devops/actions/workflows/ci.yml)

API REST bancária desenvolvida em **Java 17 + Spring Boot 3** com pipeline de CI/CD completo.

## 🔄 Pipeline de CI (GitHub Actions)
O pipeline é executado a cada Push ou Pull Request na branch `main` e executa:
- Build e testes automatizados via Maven (`mvn clean verify`).
- Geração de relatório de cobertura de testes (JaCoCo).
- O merge para a `main` só é permitido se o pipeline passar (Branch Protection).

## 🛠️ Stack
- **Linguagem:** Java 17
- **Framework:** Spring Boot 3.2
- **Build:** Maven
- **CI/CD:** GitHub Actions
- **Segurança:** Trivy
