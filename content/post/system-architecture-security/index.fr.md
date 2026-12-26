---
title: "Sécurité de la construction de systèmes : concevoir une architecture robuste"
description: "Conception d'infrastructure basée sur la programmation défensive et le zéro confiance."
date: 2026-10-01T21:58:09+09:00
slug: system-architecture-security
categories:
  - technology
  - security
tags:
  - tech
  - security
  - architecture
  - software-development
image: eyecatch.jpg
---

Dans la conception de systèmes modernes, la sécurité n'est pas quelque chose que l'on ajoute après coup, mais un élément central qui doit être intégré dès les premières phases de la conception. Cet article approfondit les meilleures pratiques pour construire une architecture robuste, en se basant sur les concepts de programmation défensive et de "zéro confiance", depuis la ségrégation réseau avec des VPC, la défense en périphérie avec des WAF, le principe du moindre privilège (PoLP) via l'IAM, jusqu'au chiffrement des données à l'aide de KMS.

## 1. Concept fondamental de l'architecture Zéro Confiance

La confiance zéro n’accorde aucune confiance implicite sur la seule base de l’emplacement réseau. L’authentification et l’autorisation tiennent compte du sujet, du terminal, de la ressource et du contexte. L’évaluation continue dépend de la mise en œuvre.

## 2. Ségrégation réseau et défense en profondeur

### Ségrégation logique via VPC (Virtual Private Cloud)

Séparez les sous-réseaux et routes par rôle et limitez le trafic avec les groupes de sécurité. Un ALB public reçoit les requêtes. Un NAT public permet les sorties des sous-réseaux privés. Limitez l’accès à la base aux applications nécessaires.

### Défense en périphérie via WAF (Web Application Firewall)

Associez AWS WAF à une ressource prise en charge comme ALB ou CloudFront. Il évalue les requêtes HTTP(S) selon les règles configurées. Les règles de débit aident à limiter les requêtes excessives. La sécurité applicative et la protection DDoS demandent d’autres mesures.

## 3. IAM et principe du moindre privilège (PoLP)

Utilisez des identifiants temporaires via les rôles IAM et évitez les clés durables dans le code. Autorisez GetObject et PutObject uniquement sur le préfixe S3 nécessaire. Vérifiez les politiques de confiance et de permissions.

## 4. Protection des données : Data at Rest et Data in Transit

Pour préserver la confidentialité et l'intégrité des données, un chiffrement approprié doit être appliqué à la fois au repos (Data at Rest) et en transit (Data in Transit).

### Data at Rest (Chiffrement des données au repos)

Configurez le chiffrement au repos selon le service et les besoins. Le chiffrement par enveloppe protège les données avec une clé de données, elle-même protégée par une clé KMS. La rotation KMS et le remplacement des clés de données sont distincts.

### Data in Transit (Chiffrement des données en transit)

Protégez le trafic par TLS et vérifiez les certificats. Privilégiez TLS 1.3 si disponible et utilisez TLS 1.2 sécurisé au besoin. Chiffrez aussi le trafic interne au VPC selon les besoins.

## 5. Visualisation de l'architecture

```mermaid
flowchart TD
    Client["Client"]
    WAF["AWS WAF"]
    subgraph VPC["VPC"]
        ALB["Application Load Balancer"]
        App["Application / private subnet"]
        DB["Database / restricted subnet"]
        ALB -->|Route| App
        App -->|TLS| DB
    end
    Client -->|HTTPS| ALB
    WAF -.->|Web ACL association| ALB
    App -->|Temporary credentials| STS["AWS STS / IAM role"]
    App -->|Key operations| KMS["AWS KMS"]
```

## 6. Application stricte de la programmation défensive

En plus des paramètres de sécurité de l'infrastructure, le code de l'application lui-même doit suivre les principes de la programmation défensive.

1.  **Validation des entrées** : Toutes les entrées provenant de l'extérieur (saisies des utilisateurs, réponses d'API, lectures de fichiers) doivent être traitées comme non fiables et soumises à une validation stricte sur la base d'une liste blanche.
2.  **Valeurs par défaut sécurisées** : Les configurations du système et les valeurs initiales des variables doivent démarrer dans l'état le plus sûr (accès refusé, fonctionnalité désactivée, etc.), et les permissions ne sont étendues que lorsqu'elles sont explicitement autorisées.
3.  **Gestion appropriée des erreurs** : Les messages d'erreur ne doivent jamais inclure de traces d'appels (stack traces) ou d'informations permettant de deviner la structure interne (comme les informations sur le schéma de la base de données). L'utilisateur doit recevoir un message d'erreur générique, tandis que les journaux détaillés ne sont enregistrés que sur une plateforme de journalisation centralisée et sécurisée.

En complément de la validation, utilisez des requêtes SQL paramétrées et un encodage HTML adapté au contexte. N’enregistrez pas de secrets.

## Résumé

Une architecture système robuste ne s'obtient pas simplement en introduisant un seul outil de sécurité. Elle ne se concrétise qu'en combinant une défense en profondeur (Defense in Depth) impliquant le contrôle du réseau via VPC, la défense périmétrique via WAF, l'application stricte du moindre privilège via IAM, le chiffrement des données via KMS, et enfin la programmation défensive.

[AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html)
