# telegram-client-module-cpp
C++ Telegram user-client module for chat I/O, conversation export, automation, and AI-agent integrations.
Not a Telegram Bot API wrapper.

## Overview

`telegram-client-module-cpp` is a C++ module for working with Telegram through a user-client API.

It is intended for applications that need to:

- read chats and messages;
- send messages;
- parse dialogs;
- export conversation history;
- integrate Telegram with CLI tools;
- connect Telegram chats to AI-agent workflows;
- use Telegram as part of an event-driven C++ application.

The module is designed to be usable as a standalone component or together with [`event-hub-cpp`](https://github.com/NewYaroslav/event-hub-cpp).

## Features

Planned / supported functionality:

- Telegram user-client integration
- Chat and dialog reading
- Message sending
- Conversation export
- Event-based message handling
- CLI-friendly usage
- AI-agent integration scenarios

## Dependencies

This project uses [TDLib](https://github.com/tdlib/td) as the Telegram client backend.

TDLib is licensed separately under the Boost Software License 1.0.

## License

This project is licensed under the MIT License.

Third-party dependencies are licensed separately. See their corresponding license files for details.
