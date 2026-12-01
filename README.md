# Arquitetura de venda de ingressos (alto pico de acesso)

![Arquitetura](arq-igor-cardoso.png)

## Fluxo

1. **Borda (CDN + WAF + Load Balancer):** páginas estáticas em cache, anti-bot e rate limit absorvem o volume de acessos.
2. **Sala de espera virtual (FIFO):** a posição na fila é definida pelo horário de chegada no servidor, não pela velocidade da conexão. A página de espera é leve, então quem tem internet lenta não perde a vez. Um controlador libera lotes de acordo com o estoque e a capacidade do checkout.
3. **Compra (só quem foi admitido):** o serviço de reserva segura o ingresso por um tempo limitado (TTL). O estoque fica no Redis com decremento atômico, então nunca se vende acima do limite. O pagamento é idempotente.
4. **Pedidos assíncronos:** fila (Kafka/SQS) e workers com autoscaling absorvem picos e confirmam a venda.
5. **Dados:** o PostgreSQL é a fonte da verdade, com `UPDATE` condicional e constraint de unicidade como garantia final contra overselling.
6. **Pós-venda:** o QR code só é emitido após o pagamento confirmado, seguido de notificação por e-mail/push.

Se o pagamento falha ou a reserva expira, o ingresso volta ao estoque e fica disponível para quem está na fila.

## Arquivos

- `arquitetura-ingressos.excalidraw`: fonte editável do diagrama.
- `arquitetura-ingressos.svg`, `arq-igor-cardoso.png`, `arq-igor-cardosodark.png`: exports do diagrama.
