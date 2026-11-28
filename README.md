# Atelier 3 : OWASP A02:2025 — Security Misconfiguration

Compte rendu et implémentation pratique du durcissement (*Security Hardening*) d'une application Spring Boot face aux vulnérabilités **OWASP A02:2025 (Security Misconfiguration)**.

- **Établissement :** Université Hassan II de Casablanca — ENSET Mohammedia
- **Filière :** Systèmes Distribués et Intelligence Artificielle (SDIA)
- **Module :** Sécurité des Systèmes Distribués
- **Réalisé par :** MAKHLOUK Anass
- **Encadré par :** Pr. Abdelmajid BOUSSELHAM
- **Année Universitaire :** 2026 - 2027
- **Rapport complet :** [Rapport_Atelier3_MAKHLOUK_Anass.pdf](./Rapport_Atelier3_MAKHLOUK_Anass.pdf)

---

## Environnement technique

- **Java :** 21
- **Framework :** Spring Boot 4.2.0 (`spring-boot-starter-webmvc`, `spring-boot-starter-actuator`, `spring-boot-starter-security`)
- **Build :** Apache Maven (`./mvnw`)
- **Outils de test :** Postman, `curl`, Google Chrome

---

## Architecture du projet

- `src/main/java/ma/enset/security_a02/DemoController.java` : expose `GET /api/hello` (`200 OK`) et `GET /api/error-demo` (lève une `IllegalStateException` pour tester la gestion des erreurs).
- `src/main/resources/application.properties` : configuration du serveur (`127.0.0.1:8080`), masquage des erreurs (`spring.web.error.*`) et restriction d'Actuator.
- `src/main/java/ma/enset/security_a02/CorsConfig.java` : configuration CORS restreinte à l'origine `http://localhost:5173`.
- `src/main/java/ma/enset/security_a02/SecurityConfig.java` : filtre Spring Security appliquant le principe du moindre privilège (`permitAll()` sur `/api/**` et `/actuator/health`, `denyAll()` sur le reste).

---

## Synthèse du mini-audit de sécurité

| Élément audité | Problème observé | Correction appliquée |
|---|---|---|
| **Messages d’erreur** | Divulgation de la stack trace, du type d'exception et du message interne sur `/api/error-demo` (`HTTP 500`). | Désactivation via `spring.web.error.include-message=never`, `include-stacktrace=never` et `include-exception=false`. |
| **Spring Boot Actuator** | Exposition des endpoints `health` (avec détails système), `info`, `beans` et `mappings` sans restriction. | Limitation à `management.endpoints.web.exposure.include=health` et `show-details=never`. |
| **En-têtes HTTP** | Absence des en-têtes de protection (`X-Content-Type-Options`, `X-Frame-Options`, `Cache-Control`). | Intégration de Spring Security injectant automatiquement `nosniff`, `DENY` et `no-cache, no-store, max-age=0, must-revalidate`. |
| **Configuration CORS** | Politique permissive `allowedOrigins("*")` acceptant toute origine externe. | Restriction explicite à `http://localhost:5173` dans `CorsConfig.java` (`403 Invalid CORS request` pour les autres origines). |
| **Contrôle des accès** | Endpoints accessibles sans filtrage global avant l'ajout de Spring Security. | Ajout de `SecurityConfig.java` autorisant uniquement `/api/**` et `/actuator/health`, et bloquant le reste (`anyRequest().denyAll()`). |

---

## Lancer et tester l'application

```bash
./mvnw spring-boot:run
```

Tests rapides avec `curl` :

```bash
# Vérifier l'endpoint public et les en-têtes de sécurité
curl -i http://localhost:8080/api/hello

# Vérifier le statut Actuator autorisé
curl -i http://localhost:8080/actuator/health

# Vérifier le refus sur un endpoint non autorisé (403 Forbidden)
curl -i http://localhost:8080/actuator/beans

# Tester CORS depuis une origine autorisée (200) vs non autorisée (403)
curl -i -X OPTIONS http://localhost:8080/api/hello -H "Origin: http://localhost:5173" -H "Access-Control-Request-Method: GET"
curl -i -X OPTIONS http://localhost:8080/api/hello -H "Origin: https://example.org" -H "Access-Control-Request-Method: GET"
```
