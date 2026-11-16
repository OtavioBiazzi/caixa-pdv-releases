# Caixa PDV - versões

Aqui ficam só os instaladores e as notas de cada versão do Caixa PDV.
O aplicativo procura atualização neste repositório (Configurações → Atualizações).

- **Caixa PDV Setup X.exe**: instalador (use este).
- **Caixa PDV X.exe**: versão portátil, sem instalar.

## Mensagens para quem usa o app

O arquivo `avisos.json` mostra avisos no canto da tela de quem usa o app (cada aviso aparece uma vez em cada computador). Formato:

```json
{
  "mensagens": [
    {
      "id": "aviso-2026-11-20",
      "titulo": "Versão nova amanhã",
      "texto": "Amanhã sai a **0.4.29**. Atualize o servidor e os clientes juntos.",
      "data": "2026-11-20",
      "desde": "2026-11-20",
      "ate": "2026-11-25",
      "versaoMin": "0.4.28",
      "versaoMax": "0.4.28"
    }
  ]
}
```

`id` e `titulo` são obrigatórios; `desde`, `ate`, `versaoMin` e `versaoMax` são opcionais e limitam quando e para quem o aviso aparece. O texto aceita **negrito** e tópicos com `- `.
