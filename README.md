# Testes Automatizados — Regras de Checkout

Projeto de estudo de testes automatizados em Python, com foco na validação das regras de negócio de um checkout de e-commerce.

A função principal calcula o valor final de uma compra considerando cupons de desconto, frete padrão, frete grátis e benefícios para clientes VIP. A suíte de testes utiliza **Pytest** e inclui cenários válidos, entradas inválidas e análise de valores próximos ao limite de frete grátis.

[![Testes automatizados](https://github.com/ricardodiass/testes-automatizados/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/ricardodiass/testes-automatizados/actions/workflows/test.yml)

## Objetivos do projeto

- Aplicar testes automatizados a regras de negócio.
- Validar cálculos de descontos e frete.
- Verificar o comportamento para cupons válidos, expirados e inválidos.
- Cobrir valores de compra inválidos.
- Testar limites e combinações de regras com testes parametrizados.
- Executar a suíte automaticamente por meio do GitHub Actions.

## Regras de negócio implementadas

A função `calcular_valor_final()`, localizada em `src/checkout.py`, aplica as regras abaixo:

### Cupons de desconto

| Cupom | Desconto | Comportamento |
|---|---:|---|
| `VERAO10` | 10% | Válido |
| `FESTA20` | 20% | Válido |
| `BLACK30` | 30% | Válido |
| `INVERNO20` | — | Expirado; gera `ValueError` |
| Qualquer outro | — | Inválido; gera `ValueError` |

A comparação dos cupons ignora espaços no início/fim e diferenças entre letras maiúsculas e minúsculas.

### Frete

O frete é calculado sobre o subtotal após a aplicação do desconto:

- **Frete grátis:** subtotal com desconto maior ou igual a R$ 200,00.
- **Cliente VIP:** frete grátis, independentemente do valor da compra.
- **Demais compras:** frete fixo de R$ 20,00.
- **Valor inválido:** compras com valor menor ou igual a zero geram `ValueError`.

O resultado final é arredondado para duas casas decimais.

## Exemplos de cálculo

| Compra | Cupom | Cliente VIP | Resultado |
|---:|---|---|---:|
| R$ 100,00 | — | Não | R$ 120,00 |
| R$ 100,00 | `VERAO10` | Não | R$ 110,00 |
| R$ 100,00 | `FESTA20` | Não | R$ 100,00 |
| R$ 250,00 | — | Não | R$ 250,00 |
| R$ 50,00 | — | Sim | R$ 50,00 |
| R$ 100,00 | `BLACK30` | Não | R$ 90,00 |

## Tecnologias

| Tecnologia | Utilização |
|---|---|
| Python 3.12 | Linguagem do projeto e ambiente de CI |
| Pytest | Execução dos testes automatizados |
| pytest-cov | Geração de relatório de cobertura |
| GitHub Actions | Integração contínua |

## Estrutura do projeto

```text
.
├── .github/
│   └── workflows/
│       └── test.yml
├── src/
│   ├── __init__.py
│   └── checkout.py
├── tests/
│   ├── __init__.py
│   └── test_checkout.py
└── requirements.txt
```

- `src/checkout.py`: implementação das regras de cálculo do checkout.
- `tests/test_checkout.py`: testes unitários e cenários parametrizados.
- `.github/workflows/test.yml`: workflow de integração contínua.
- `requirements.txt`: dependências necessárias para executar os testes.

## Pré-requisitos

- Python 3.12 ou superior.
- pip.
- Git.

## Instalação

Clone o repositório:

```bash
git clone https://github.com/ricardodiass/testes-automatizados.git
cd testes-automatizados
```

Crie e ative um ambiente virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Instale as dependências:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Executar os testes

Execute toda a suíte:

```bash
pytest -v
```

Para executar somente os testes do checkout:

```bash
pytest -v tests/test_checkout.py
```

O projeto possui testes unitários para as regras individuais e um teste parametrizado com seis combinações de valores, cupons e condição VIP.

### Cobertura de testes

Gere o relatório de cobertura no terminal:

```bash
pytest --cov=src --cov-report=term-missing tests/
```

Para gerar também um relatório HTML:

```bash
pytest --cov=src --cov-report=html tests/
```

O relatório HTML será criado no diretório `htmlcov/`.

## Exemplo de utilização

A função pode ser utilizada diretamente em outro módulo Python:

```python
from src.checkout import calcular_valor_final

total = calcular_valor_final(
    valor_compra=100.00,
    cupom="VERAO10",
    e_vip=False
)

print(f"Total da compra: R$ {total:.2f}")
# Total da compra: R$ 110.00
```

A função também pode ser chamada sem cupom ou com o indicador de cliente VIP:

```python
from src.checkout import calcular_valor_final

total_sem_cupom = calcular_valor_final(250.00)
total_cliente_vip = calcular_valor_final(50.00, e_vip=True)
```

## Cenários cobertos

A suíte verifica:

- Compra sem desconto com cobrança de frete.
- Aplicação dos cupons `VERAO10`, `FESTA20` e `BLACK30`.
- Frete grátis a partir do limite de R$ 200,00 após o desconto.
- Frete grátis para clientes VIP.
- Rejeição de cupom expirado.
- Rejeição de cupom inexistente.
- Rejeição de valor de compra igual a zero.
- Normalização de cupom em letras minúsculas.
- Valores imediatamente abaixo, no limite e acima do limite de frete grátis.
- Combinações entre desconto e condição VIP.

Os testes parametrizados facilitam a validação de várias combinações sem duplicar a implementação dos casos.

## Integração contínua

O workflow do GitHub Actions está definido em `.github/workflows/test.yml` e é executado em:

- Pushes para a branch `main`.
- Pull requests direcionados à branch `main`.

O pipeline:

1. Faz checkout do repositório.
2. Configura o Python 3.12.
3. Atualiza o pip e instala as dependências.
4. Executa os testes com Pytest e gera um relatório de cobertura no terminal.

É possível acompanhar as execuções na aba **Actions** do repositório.

## Melhorias futuras

- Ampliar a cobertura para entradas nulas, tipos inválidos e arredondamentos.
- Adicionar testes para valores-limite de cada cupom.
- Avaliar o uso de `Decimal` para cálculos financeiros.
- Adicionar análise estática e formatação ao workflow.
- Publicar o relatório de cobertura como artefato do GitHub Actions.

## Autor

**Ricardo Germano Dias**

- GitHub: [@ricardodiass](https://github.com/ricardodiass)
