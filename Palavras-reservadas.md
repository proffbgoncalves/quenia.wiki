Palavras da linguagem e o equivalente aproximado em Arduino C++. A fonte é o [QuenyaLexer.g4](https://github.com/proffbgoncalves/quenia/blob/main/CompiladorQuenya/src/main/antlr4/br/edu/compiladores/quenya/QuenyaLexer.g4).

## Estrutura

| Quenya | Significado |
| :--- | :--- |
| `tamna` | declaração de recursos |
| `yesta` | `setup` |
| `carda` | `loop` |
| `tanca` | `const` |
| `carma` | função |
| `entulessë` | `return` |

## Tipos

| Quenya | Significado |
| :--- | :--- |
| `nótë` | `int32_t` |
| `toldo` | `uint8_t` |
| `naitië` | `bool` |
| `lutu` | ponto flutuante |
| `tyellë` | nível digital |
| `lúmë` | duração ou instante |
| `quetië` | texto |
| `téma_tengwa` | byte opcional |
| `alla` | `void` |

## Valores

| Quenya | Significado |
| :--- | :--- |
| `naitë` | `true` |
| `ui` | `false` |
| `orwa` | `HIGH` |
| `undu` | `LOW` |

## Controle

| Quenya | Significado |
| :--- | :--- |
| `qui` | `if` |
| `hyana` | `else` |
| `cilmë` | `switch` |
| `ve` | `case` |
| `yallumë` | `while` |
| `carë` | `do` |
| `ter` | `for` |
| `enquet` | repetição contada |
| `hauta` | `break` |
| `lelya` | `continue` |

## Lógica e bits

| Quenya | Significado |
| :--- | :--- |
| `ar` | e |
| `hya` | ou |
| `lá` | não |
| `ar_tengwa` | `&` |
| `hya_tengwa` | `\|` |
| `er_tengwa` | `^` |
| `lá_tengwa` | `~` |
| `hyarya_tengwa` | `<<` |
| `forya_tengwa` | `>>` |

## Placa e serial

| Quenya | Significado |
| :--- | :--- |
| `á` | antecede uma ação |
| `ana` | destino de uma ação |
| `tec` | `digitalWrite` |
| `mahta` | `analogWrite` |
| `henta` | `digitalRead` |
| `tyav` | `analogRead` |
| `har` | `delay` |
| `sí` | `millis` |
| `téma` | `Serial.begin` |
| `quet` | `Serial.print` |
| `quet_metta` | imprime com quebra de linha |
| `quet_tengwa` | `Serial.write` |
| `téma_henta` | `Serial.read` |

## Pinos

| Quenya | Significado |
| :--- | :--- |
| `tengwë` | pino digital |
| `ovéa` | pino analógico |
| `tengwë_mina` | `INPUT` |
| `tengwë_mina_amba` | `INPUT_PULLUP` |
| `tengwë_et` | `OUTPUT` |
| `ovéa_tengwë_mina` | entrada analógica |
| `falma_tengwë_et` | saída PWM |
