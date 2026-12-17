# Calculadora-explicadora v0.1-beta

Calculadora em Python com CustomTkinter que mostra o passo a passo de cada conta.

## Recursos

- Soma, subtração, multiplicação, divisão, potência e raiz quadrada
- Parênteses e porcentagem (`200+10%` = 220)
- Explicação de cada passo
- Prévia do resultado e histórico
- Atalhos: Enter calcula, Esc limpa
- Tema claro e escuro

## Como rodar

Precisa do Python 3 com Tkinter. Abra o terminal na pasta do projeto.

### Windows (CMD)

```bat
py -m pip install -r requirements.txt
py calculadora.py
```

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python calculadora.py
```

Se faltar o `tkinter` (Homebrew): `brew install python-tk`

### Linux (Ubuntu, Debian, Mint)

```bash
sudo apt install python3 python3-venv python3-tk
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python calculadora.py
```
## Status

Versão beta: pode ter erros. Se encontrar algum, abra uma issue.
