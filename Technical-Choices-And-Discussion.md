### Important things

- Never trust the client. Data that's sent form the client may be spoofed. Send id's to the server and lookup the data e.g a current price for a book, etc.

- Keep Sagas as free from business logic as practical. They should primarily handle control/flow logic.

- Dependency injection - but no container!