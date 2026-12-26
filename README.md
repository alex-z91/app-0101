# Rifa Solidária — Riandro

Landing page da campanha solidária para aquisição de uma cadeira de rodas adaptada para corrida.

- Prêmio: tênis Actvitta Speed Carbon
- Cartela: números de 01 a 100
- Valor: R$ 20,00 por número
- Meta bruta: R$ 2.000,00
- Pix: Edna Magalhães Uchoa

## Implantação

Subdomínio planejado: rifasolidaria.alexcoder.space.

O sistema de reservas e pagamentos deve permanecer **desativado** até validação do regulamento e das exigências legais. Não salve dados de participantes ou comprovantes no filesystem efêmero de hospedagem gratuita.

## Sorteio e estatísticas

O painel administrativo inclui estatísticas de pagamentos confirmados e um sorteio único por número pago. O resultado é gravado no PostgreSQL com o número sorteado, o nome participante e a quantidade de números elegíveis. O painel não mostra telefones nessa tela.

O sorteio fica bloqueado por padrão. Defina `DRAW_ENABLED=1` no serviço somente depois da validação do regulamento e da autorização da campanha. Com `DRAW_ENABLED=0` ou ausente, a tela permanece disponível para conferência, mas não realiza o sorteio.

## Infraestrutura

Python + Flask (Render). Use disco persistente ou banco externo e armazenamento privado de comprovantes antes de habilitar a operação comercial.

**Importante**: a criação deste repositório não equivale à autorização do sorteio.
