## USAGE

| Method          | Docs                                |
| --------------- | ----------------------------------- |
| sendMessage     | [sendMessage.md](#sendMessage.md)   |
| sendPhoto       | [sendPhoto.md](#sendPhoto.md)       |
| forwardMessage  | [forwardMessage](#forwardMessage)   |
| forwardMessages | [forwardMessages](#forwardMessages) |
| sendAudio       | [sendAudio ](#sendAudio)            |
| sendDocument    | [sendDocument ](#sendDocument)      |

### sendMessage

## [sendMessage](https://core.telegram.org/bots/api#sendmessage) Examples

- ### sendMessage

```ts
await bot.sendMessage(env, { chat_id, text: "Hi" });
```

- ### sendMessage with [markdownV2](https://core.telegram.org/bots/api#markdownv2-style)

```ts
await bot.sendMessage(env, {
  chat_id,
  text: `\`Inline code Example with MarkdownV2\``,
  options: { parse_mode: "MarkdownV2" },
});
```

- ### sendMessage with [Inline Keyboard](https://core.telegram.org/bots/features#inline-keyboards)

```ts
await bot.sendMessage(env, {
  chat_id,
  text: "Message With Inline Keyboard",
  options: {
    reply_markup: {
      inline_keyboard: [
        [{ text: "Demo Button", callback_data: "demo_button_click" }],
        [{ text: "Another Button", url: "https://t.me" }],
      ],
    },
  },
});
```

### sendPhoto

### forwardMessage



### forwardMessages



### sendAudio 



### sendDocument 


