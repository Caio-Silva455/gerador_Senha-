# Gerador de Senha Segura

Script simples em Python para geração de senhas aleatórias criptograficamente seguras, utilizando o módulo `secrets` da biblioteca padrão.

## Descrição

O script gera uma senha de tamanho configurável combinando letras (maiúsculas e minúsculas), dígitos e caracteres de pontuação, garantindo aleatoriedade adequada para uso em contextos de segurança (diferente do módulo `random`, que não é seguro para esse fim).

## Requisitos

- Python 3.6+ (utiliza apenas bibliotecas padrão, sem dependências externas)

## Estrutura do projeto

```
gerador_senha/
└── index.py
```

## Como executar

```bash
python index.py
```

Saída esperada (exemplo):

```
Sua nova senha segura é: ?]dv/-oOWiz8adr>
```

## Funcionamento

```python
def gerar_senha(tamanho=16):
    caracteres = string.ascii_letters + string.digits + string.punctuation
    senha = ''.join(secrets.choice(caracteres) for _ in range(tamanho))
    return senha
```

- **`tamanho`**: parâmetro opcional que define o comprimento da senha (padrão: 16 caracteres).
- **`caracteres`**: pool de caracteres possíveis, composto por:
  - `string.ascii_letters` → `a-z`, `A-Z`
  - `string.digits` → `0-9`
  - `string.punctuation` → símbolos especiais (`!@#$%^&*()...`)
- **`secrets.choice()`**: seleciona cada caractere de forma criptograficamente segura, evitando o viés e a previsibilidade do módulo `random`.

## Uso como módulo

O script também pode ser importado e reutilizado em outros projetos:

```python
from index import gerar_senha

senha = gerar_senha(24)  # senha de 24 caracteres
```

## Possíveis melhorias (roadmap)

- [ ] Adicionar argumentos via CLI (`argparse`) para definir tamanho e complexidade
- [ ] Permitir exclusão de caracteres ambíguos (`l`, `1`, `O`, `0`)
- [ ] Adicionar opção de gerar múltiplas senhas de uma vez
- [ ] Adicionar testes unitários (`pytest`) para validar tamanho e composição da senha
- [ ] Empacotar como pacote instalável via `pip` (`setup.py` / `pyproject.toml`)

## Segurança

Este gerador utiliza `secrets`, módulo recomendado pela documentação oficial do Python para geração de tokens e senhas, pois é resistente a ataques de previsão estatística — ao contrário do módulo `random`, que é determinístico (baseado em PRNG) e inadequado para uso criptográfico.

## Licença

Defina a licença do projeto (ex: MIT, GPL-3.0) conforme necessário.