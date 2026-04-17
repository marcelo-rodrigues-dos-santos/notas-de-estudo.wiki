## Python

- Imprimir na tela: print("")
- Formatação de string: print(f"{variavel}")
- Operadores matemáticos: +, -, *, /, %, // (floor division)
- Funções matemáticas: len(), sum(), max(), min()
- Operadores lógicos: and, or, not
- Casting: int(), float(), str(), list()
- Listas [ ] : .remove(valor), .pop(indice), .append(valor), .extend(lista), .insert(indice, valor), .count(valor), .sort(), .index(valor)
- Dicionários { }: dic_var = {"chave": valor}, .pop("chave")
- Tuplas ( ):
- Funções: def nome_funcao():
- Instalar bibliotecas: (na pasta do projeto) -> pip install *biblioteca*

### Bibliotecas - Automação

- **PyAutoGui** (Automação de interface - mouse e teclado)
```
import pyautogui
import time

pyautogui.PAUSE = 1 (tempo)
pyautogui.press("")
pyautogui.write("")
pyautogui.click("")
pyautogui.position()
```
- **Pandas** (Manipulação e análise de dados)
```
import pandas

var = pandas.read_excel("arquivo")   # armazena em uma variável a base de dados
```
- *PyWin32* (Manipulação do SO Windows)