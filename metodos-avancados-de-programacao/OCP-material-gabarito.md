▶ **Gabarito** (toggle)

1. Abrir a classe e adicionar mais um `else if (tipo.equals("TRANSPORTADORA"))`.
2. Não. Ela **não está fechada para modificação**, porque cada novo tipo de frete obriga a editá-la. E **não está aberta para extensão**, porque não há como adicionar um comportamento novo sem mexer nela. Além disso, um erro de digitação em `"SEDEX"` só seria descoberto em tempo de execução.
3. Criar uma abstração para o frete:

```java
public interface Frete {
    double calcula(double peso);
}

public class Sedex implements Frete {
    @Override
    public double calcula(double peso) { return 20 + peso * 2.5; }
}

public class Pac implements Frete {
    @Override
    public double calcula(double peso) { return 12 + peso * 1.5; }
}

public class Retirada implements Frete {
    @Override
    public double calcula(double peso) { return 0; }
}

public class CalculadoraDeFrete {
    public double calcula(Frete frete, double peso) {
        return frete.calcula(peso);
    }
}
```

4. Adicionar a transportadora é só criar uma classe nova:

```java
public class Transportadora implements Frete {
    @Override
    public double calcula(double peso) { return 30 + peso * 1.0; }
}

public class Main {
    public static void main(String[] args) {
        CalculadoraDeFrete calc = new CalculadoraDeFrete();
        System.out.println(calc.calcula(new Transportadora(), 10)); // 40.0
    }
}
```