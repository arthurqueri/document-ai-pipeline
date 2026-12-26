# Document AI Pipeline

> **Status: em construção** — definição técnica e roadmap. O código será publicado incrementalmente; nada aqui é apresentado como sistema já entregue.

Pipeline de processamento de documentos que combina OCR e LLM para extrair dados estruturados de arquivos (PDFs e imagens), com fila de processamento assíncrono e medição de precisão da extração.

Este projeto nasce da experiência prática com integração de LLM/OCR em chatbot e automação, onde a precisão da extração foi um indicador acompanhado de perto.

## Problema

Extrair dados de documentos reais é um problema de confiabilidade: o OCR erra, o LLM alucina campos e o usuário precisa saber **o quanto** confiar em cada campo extraído. O pipeline trata extração como processo mensurável, não como chamada única a uma API de IA.

## Arquitetura planejada

- **Upload e registro** do documento via API Spring Boot, com armazenamento do arquivo original
- **Processamento assíncrono**: documento entra em fila e é processado em etapas (OCR → extração com LLM → validação)
- **Validação por schema**: saída do LLM é conferida contra um schema estrito; campos inválidos vão para revisão
- **Confiança por campo**: cada campo extraído carrega score e origem (OCR, LLM ou revisão manual)
- **Revisão humana**: fila de itens de baixa confiança para correção, que retroalimenta a medição de precisão

## Stack

| Camada | Tecnologia |
|---|---|
| API | Java 21, Spring Boot, Spring Security |
| Serviço de IA | Python, FastAPI (OCR + integração LLM) |
| Banco | PostgreSQL, Flyway |
| Testes | JUnit 5, Mockito, testes de contrato entre serviços |
| Infra local | Docker Compose |
| Documentação | OpenAPI / Swagger |

## Decisões técnicas

- Serviços separados por responsabilidade: regra de negócio e persistência no Java; OCR/LLM isolados no serviço Python, trocáveis sem tocar na API
- Extração idempotente por documento e versão do pipeline, para reprocessar sem duplicar resultados
- Precisão medida em conjunto de documentos de referência, comparada a cada mudança de prompt/modelo
- Nenhum dado de documento real no repositório: apenas amostras sintéticas

## Roadmap

- [ ] Upload, registro e estados do documento
- [ ] Serviço FastAPI de OCR
- [ ] Extração estruturada com LLM e validação por schema
- [ ] Fila de revisão e scores de confiança
- [ ] Relatório de precisão por campo
- [ ] CI dos dois serviços

## Autor

Arthur Henrique — Desenvolvedor Java Pleno · [LinkedIn](https://www.linkedin.com/in/arthur-henrique-lopes/) · [arthurhenrique.tech](https://arthurhenrique.tech/)
