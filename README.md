# Document AI Pipeline

> **Em construção / In progress** — definição técnica e roadmap; código será publicado incrementalmente. / Technical definition and roadmap; code will be published incrementally.

**PT** — Pipeline que extrai dados estruturados de documentos (PDF/imagem) combinando OCR e LLM, com confiança por campo e revisão humana.
**EN** — Pipeline that extracts structured data from documents (PDF/image) combining OCR and LLM, with per-field confidence and human review.

Java 21 · Spring Boot · Python/FastAPI · PostgreSQL · Docker · OpenAPI

## Problema · Problem

**PT** — OCR erra e LLM alucina campos; o usuário precisa saber o quanto confiar em cada campo extraído. Extração aqui é processo mensurável, não uma chamada única a uma API de IA.
**EN** — OCR makes mistakes and LLMs hallucinate fields; users need to know how much to trust each extracted field. Extraction here is a measurable process, not a single AI API call.

## Arquitetura planejada · Planned architecture

- Upload e registro via Spring Boot; processamento assíncrono em etapas / Upload via Spring Boot; staged async processing (OCR → LLM → validação/validation)
- Saída do LLM validada contra schema estrito; campo inválido vai para revisão / LLM output checked against a strict schema; invalid fields go to review
- Confiança e origem por campo (OCR, LLM ou revisão manual) / Per-field confidence and source
- Fila de revisão humana retroalimentando a medição de precisão / Human review queue feeding accuracy measurement
- Serviços separados: negócio/persistência no Java, OCR/LLM isolados no FastAPI / Business logic in Java, OCR/LLM isolated in FastAPI

## Roadmap

- [ ] Upload, registro e estados do documento / Upload and document states
- [ ] Serviço de OCR / OCR service
- [ ] Extração com LLM + validação por schema / LLM extraction + schema validation
- [ ] Revisão humana e scores de confiança / Human review and confidence scores
- [ ] Relatório de precisão por campo / Per-field accuracy report

Arthur Henrique — [LinkedIn](https://www.linkedin.com/in/arthur-henrique-lopes/) · [arthurhenrique.tech](https://arthurhenrique.tech/)
