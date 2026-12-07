Os exemplos abaixo são aceitos pelo parser atual. A análise semântica (etapa 4) ainda não existe, então tipos e nomes não são conferidos.

## Estrutura de um programa

A ordem é fixa: `tamna` (pinos e recursos), constantes e variáveis globais, funções, `yesta` (executa uma vez) e `carda` (repete). `á` antecede uma ação e `lúmë(1, 1)` é um segundo.

```text
tamna {
    tengwë_et led = tengwë(13): undu;
}

yesta {
    téma 9600;
}

carda {
    á tec orwa ana led;
    á har lúmë(1, 1);
    á tec undu ana led;
    á har lúmë(1, 1);
}
```

## Variáveis, decisão e impressão

`tanca` declara constante, `toldo` é um inteiro de 8 bits sem sinal, `qui` e `hyana` são `if` e `else`.

```text
tamna {}
tanca toldo limite = 3;
yesta {
    téma 9600;
}
carda {
    toldo valor = 2;
    qui valor < limite {
        á quet_metta "menor";
    } hyana {
        á quet_metta "maior ou igual";
    }
}
```

## Funções e repetição

`carma` declara função (`alla` quando não retorna) e `entulessë` retorna. Há quatro repetições: `ter`, `yallumë`, `carë ... yallumë` e `enquet`.

```text
tamna {}
carma toldo somar(toldo primeiro, toldo segundo) {
    entulessë primeiro + segundo;
}
yesta {}
carda {
    ter (toldo i = 0; i < 3; i = i + 1) {
        á quet_metta somar(i, 1);
    }
}
```
