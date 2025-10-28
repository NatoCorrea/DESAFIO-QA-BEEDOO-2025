# DESAFIO-QA-BEEDOO-2025

# Desafio Técnico — QA Jr

Avaliação exploratória, funcional e de usabilidade da plataforma:
- Nome do sistema: [creative-sherbet-a51eac.netlify.app](https://creative-sherbet-a51eac.netlify.app/)
- Versão do sistema: xxx.xxx

## Autor
- Responsável: Renato Corrêa
- Data de criação: 27/10/2025

---

## Objetivo
Avaliar a plataforma [creative-sherbet-a51eac.netlify.app](https://creative-sherbet-a51eac.netlify.app/) e produzir um relatório apontando problemas encontrados, sugestões de melhorias e riscos, com foco em qualidade do produto.

## Escopo
- Tipo de teste: Exploratório, Funcional, Usabilidade
- Nível de teste: Sistema
- Técnica: Caixa Preta
- Estratégia: Manual, baseada em cenários

## Ambiente de Teste
- Navegador: Google Chrome 141.0.7390.76
- Sistema operacional: Windows 10 Pro 22H2
- Arquitetura: 64 bits
- Plataforma sob teste: [creative-sherbet-a51eac.netlify.app](https://creative-sherbet-a51eac.netlify.app/)

---

## Funcionalidades Avaliadas

### Cadastro de Curso
Como usuário, desejo cadastrar cursos para gestão do catálogo.

Cenários:
1. Cadastrar um curso com todos os campos preenchidos.
2. Tentar cadastrar um curso com nome em branco.
3. Tentar cadastrar um curso com descrição em branco.
4. Tentar cadastrar um curso com instrutor em branco.
5. Tentar cadastrar um curso com URL em branco.
6. Tentar cadastrar um curso com URL inválida.
7. Tentar cadastrar um curso sem data de início e sem data de fim.
8. Tentar cadastrar um curso com data de fim menor que a data de início.
9. Tentar cadastrar um curso com número de vagas em branco.
10. Tentar cadastrar um curso com número de vagas negativo.
11. Tentar cadastrar um curso com tipo de curso indefinido.
12. Tentar cadastrar um curso do tipo Presencial sem endereço.
13. Tentar cadastrar um curso do tipo Online sem link de inscrição.

### Exclusão de Curso
Como usuário, desejo excluir cursos para manter o catálogo atualizado.

Cenários:
1. Deletar um curso existente.

---

## Critérios de Aceite (gerais)
- Mensagens de validação devem ser claras e posicionadas junto ao campo inválido.
- Campos obrigatórios devem ser identificados.
- Datas devem respeitar ordem cronológica.
- URLs devem seguir formato válido com protocolo.
- Ação de sucesso deve apresentar feedback ao usuário e atualizar a lista.
- A exclusão deve requerer confirmação e refletir imediatamente na UI.

---

## Como Reproduzir os Testes
1. Acessar a aplicação: [creative-sherbet-a51eac.netlify.app](https://creative-sherbet-a51eac.netlify.app/)
2. Utilizar o Google Chrome 141.0.7390.76 (Windows 10 Pro 22H2, 64 bits).
3. Executar os cenários listados acima.
4. Registrar resultados e evidências (print, vídeo, console, network).

---

## Casos de Teste e Evidências
- Planilha de casos e anotações: [Google Docs/Planilhas](https://docs.google.com/spreadsheets/d/1XKnJJD-urSVb2MiE6hq3UOsH_x3PHtxUwbVvb6cK8Q0/edit?usp=sharing)
- Evidências visuais: [Google Drive/Evidências](https://drive.google.com/drive/folders/1i9uaLLaRjTPJUvm8VBkyiZzfQjl9nXvK?usp=drive_link)

---

## Riscos e Sugestões 
- Risco: Validações insuficientes podem permitir cadastros incoerentes.
- Impacto: Dados inconsistentes e falhas na experiência do usuário.
- Sugestão: Implementar validações de front e back-end, testes automatizados de regressão e mensagens de erro padronizadas.

---


## Critérios de Conclusão
- Todos os cenários executados com resultado documentado.
- Lista de defeitos priorizada com steps claros para reprodução.
- Recomendações de melhoria entregues.

---

## Licença
Este repositório é de uso para fins de avaliação técnica.
