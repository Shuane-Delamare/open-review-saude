# open-review-saude

Plataforma open-source para avaliação anônima e verificada de serviços de saúde (SUS, planos de saúde e particular) — cobrindo consultas, exames e procedimentos.

## O Problema
Avaliações de serviços médicos hoje sofrem com dois extremos: notas falsas (compradas ou de retaliação) e remoção de críticas legítimas. O paciente fica sem dados confiáveis para escolher onde ser atendido.

## A Proposta
Garantir **duas coisas ao mesmo tempo**:
1. **Prova de uso real:** Só avalia quem comprovar que passou pelo atendimento.
2. **Anonimato real:** Nenhum dado pessoal do paciente é armazenado ou vinculado à nota.

## Princípios do MVP
- **Critérios objetivos:** Avaliações feitas por notas em critérios pré-definidos (sem campo de texto livre na v1, para evitar ataques pessoais e focar em dados comparáveis).
- **Zero retenção de documentos:** O comprovante de atendimento é validado e descartado imediatamente.
- **Código aberto (AGPL-3.0):** Qualquer pessoa pode auditar como a privacidade funciona e garantir que avaliações não são manipuladas.

## Status Atual
🚧 **Fase 0 (Arquitetura e Definição)** — Estruturando o fluxo de validação sem armazenamento de dados sensíveis e os critérios de avaliação.

## Documentação
- [Arquitetura de Privacidade](PRIVACY_ARCHITECTURE.md)
- [Como Contribuir](CONTRIBUTING.md)
