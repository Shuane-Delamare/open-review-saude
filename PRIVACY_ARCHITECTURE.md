# Arquitetura de Privacidade (Rascunho v0.1)

A confiança neste projeto depende de uma premissa: **o sistema não deve saber quem você é, mesmo em caso de vazamento de dados ou ordem judicial.**

## Fluxo planejado de validação (Zero Retenção)
1. **Envio:** O usuário envia um comprovante de atendimento (guia, receita, nota fiscal ou comprovante do convênio/SUS).
2. **Extração em memória:** O sistema lê apenas os metadados mínimos necessários:
   - Identificador do profissional/serviço (ex: CRM + UF ou CNES).
   - Data do atendimento.
   - Geração de um *hash* criptográfico único do documento (para impedir que o mesmo comprovante seja usado duas vezes).
3. **Descarte imediato:** O arquivo original e qualquer dado pessoal do paciente (nome, CPF, diagnóstico) são descartados da memória antes de qualquer gravação em banco de dados.
4. **Registro:** Apenas as notas nos critérios pré-definidos, o identificador do serviço e o *hash* anônimo são salvos.

> **Nota:** Esta arquitetura está em fase de desenho. Sugestões técnicas para fortalecer o anonimato (como processamento client-side ou provas de conhecimento zero) são bem-vindas nas Issues.
