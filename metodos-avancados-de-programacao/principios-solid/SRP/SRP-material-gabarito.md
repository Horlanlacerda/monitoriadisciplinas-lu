▶ **Gabarito** 

1. Regra de cálculo do total (vendas), forma de persistência (banco), formato da nota (fiscal/layout) e forma de envio de e-mail (infraestrutura): **4 motivos**.
2. Sim, viola o SRP. Ainda é pequena demais para ser chamada de God Class, mas está no caminho: cada nova necessidade (ex.: enviar SMS) seria colocada aqui.
3. Uma divisão possível:

```java
public class Pedido {                 // regra de negócio do pedido
    private List<Item> itens = new ArrayList<>();
    public double calculaTotal() { ... }
}

public class PedidoDao {              // persistência
    public void salva(Pedido p) { ... }
}

public class GeradorDeNotaPdf {       // geração do documento
    public String gera(Pedido p) { ... }
}

public class EnviadorDeEmail {        // comunicação
    public void enviaConfirmacao(Pedido p, String email) { ... }
}
```