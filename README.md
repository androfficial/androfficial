## Hi, I’m Andrii

I like figuring out when an interface should wait. A table cell should change the moment you click it. A streaming reply can be easier to read if the UI holds a few words back.

### A few details in the code

- **[Pacing a streaming AI reply](https://github.com/androfficial/vue-ai-chat/blob/43e7e78e22b236b3e16462f921ae5c3fe358e0fa/src/composables/useStreamBuffer.ts#L56-L122)**. In AI Chat, a Vue composable slows down at punctuation and speeds up as the buffer fills.
- **[Undoing an optimistic update](https://github.com/androfficial/react-attendance-journal/blob/30585b825ed11ce8e1b95e62ab2124c5679b910a/src/components/StudentsTable.tsx#L40-L88)**. Attendance Journal saves a snapshot of the React Query cache before marking an absence. If the request fails, it restores the previous value.
- **[Finding a meeting time across time zones](https://github.com/androfficial/react-time-bridge/blob/5cb13a212729f0d4852881548edda32a0c9783a2/src/utils/meeting-utils.ts#L161-L212)**. Time Bridge compares 24 possible start times across the group and suggests the best three. [Try the planner](https://react-time-bridge.vercel.app/).

[Portfolio](https://androfficial.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/andrii-nkn/) · [Telegram](https://t.me/MistrixOreo)
