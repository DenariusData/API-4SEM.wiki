1. Abrir o Telegram no celular
2. Pesquisar por: @Gestor_01_bot
3. Clicar em INICIAR ou enviar /start
4. Enviar qualquer mensagem (ex: "oi", "teste", etc.)
5. Abra o link abaixo para extrair o ID

[Link Telegram](https://api.telegram.org/bot8431856660:AAF1cpYBSPDHbm3Tndgt_QcBv5iiU0B_qFU/getUpdates)

Vai aparecer um JSON.

```
{
    "update_id": 123456789,
    "message": {
        "message_id": 123,
        "from": {
            "id": 1234567890, ← ESTE É O CHAT ID!
            "first_name": "João",
            "username": "joaosilva"
        },
        "chat": {
            "id": 1234567890, ← CONFIRME AQUI TAMBÉM
            "first_name": "João",
            "type": "private"
        },
        "text": "oi"
    }
}
```

6. Copie o número do campo "chat"."id"
7. Acrescente o numero do chat_id no arquivo `application-telegram.properties` do backend

```
telegram.bot.token=8431856660:AAF1cpYBSPDHbm3Tndgt_QcBv5iiU0B_qFU
telegram.bot.username=Gestor_01_bot
telegram.chat.ids=1234567890,0987654321 ← ADICIONE ",SEU_TOKEN_AQUI" SEU TOKEN!
```