# EPS 2026.1 - Primeiro Desafio

## Relatório de Prontidão Técnica: Onboarding SecOps
**Disciplina:** Engenharia de Produto de Software (FGA0316) - 2026.1
**Aluno:** Vinícius Mendes Martins | **Matrícula:** 21/1063265

## 1. Configuração do Ambiente (Zero Trust & Isolamento)
Conforme as diretrizes de Soberania Técnica, as seguintes configurações foram aplicadas:
- [x] **Python 3.12:** Instalado e verificado.
- [x] **Poetry:** Configurado para criar `.venv` dentro do projeto (`virtualenvs.in-project true`).
- [x] **Determinismo:** Arquivos `pyproject.toml` e `poetry.lock` gerados com sucesso.
### Relatório bandit:

### 2.1. Auditoria Estática (Bandit)

```sh
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.12.3
Run started:2026-04-02 00:56:09.740487+00:00

Test results:
	No issues identified.

Code scanned:
	Total lines of code: 0
	Total lines skipped (#nosec): 0

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 0
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 0
Files skipped (0):
```

### 2.2. Verificação de Dependências (Safety)

```sh
 REPORT 

  Safety v3.7.0 is scanning for Vulnerabilities...
  Scanning dependencies in your environment:

  -> /home/yaba/Sandbox/eps_2026_1/.venv/lib/python3.12/site-packages

  Using open-source vulnerability database
  Found and scanned 47 packages
  Timestamp 2026-04-01 22:00:16
  0 vulnerabilities reported
  0 vulnerabilities ignored
+============================================================================================================================================================================================================================================+

 No known security vulnerabilities reported. 

```

### 2.3. Qualidade e Conformidade (Ruff)
```sh
All checks passed!
```

## 3. Evidência de Integração Contínua (CI)
O pipeline automatizado foi executado com sucesso no GitHub Actions:
- **Link da Action de Sucesso:** [CI/CD SecOps Pipeline](https://github.com/yabamiah/EPS-2026.1/actions/runs/23878636868/job/69627034181)

## 4. Declaração de Soberania Técnica (CISSP Domain 8)
Eu, Vinícius Mendes Martins, declaro que auditei manualmente as ferramentas e dependências deste projeto. Confirmo que o código gerado via IA (GitHub Copilot) passou pela minha revisão humana (*Human-in-the-loop*), garantindo que não há vazamento de segredos ou falhas lógicas críticas antes da migração para o ecossistema da PCDF.


Data de Entrega: 01/04/2026

**Observações**:
- Um ação que acho importante se ter em um projeto para garantir a qualidade, seria o Pytest-Cov, para gerar um relatório de cobertura (coverage) e configurar para falhar o CI caso a cobertura de testes cair abaixo de um limite.
- Outra ação que poderia ajudar, seria adicionar o Mypy para análise estática, onde ele vai escanear seu código e impedir que você passe uma string para uma função que esperava um inteiro, evitando bugs lógicos em tempo de execução.
- E o mais importante, Pre-commit Hooks, ele intercepta o seu comando git commit no seu terminal local e roda o Ruff e o Bandit automaticamente. Se houver erro, o commit é cancelado antes mesmo de ir para o GitHub, economizando tempo.
