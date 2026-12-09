# Pizzaria Marim · demonstração

Versão estática de demonstração do sistema da Pizzaria Marim (base: flux-template), para ver o cardápio e o painel da equipe sem servidor.

- Cardápio: https://kinhoob.github.io/marim-previa/
- Delivery: https://kinhoob.github.io/marim-previa/unidades/marim/delivery/
- Painel da equipe: https://kinhoob.github.io/marim-previa/unidades/marim/admin/ (botão "Entrar na demonstração")

Tudo aqui é simulado. Os pedidos, clientes, valores de caixa e despesas do painel são fictícios. Pedidos feitos
no cardápio aparecem no painel do mesmo aparelho e navegador, mas nada é enviado para a internet.
O botão "Reiniciar demo" na faixa vermelha volta aos dados iniciais.

Identidade real da pizzaria (logo, cores, fotos, nome dos sabores e contatos) veio do Instagram
[@pizzariamarim](https://www.instagram.com/pizzariamarim/). Os preços do cardápio são ilustrativos,
à espera do cardápio oficial. O app de verdade (Node.js + SQLite) roda a partir do flux-template.
`demo-api.js` troca o servidor por dados de exemplo no navegador. Os QR Codes das mesas apontam para esta demonstração.
