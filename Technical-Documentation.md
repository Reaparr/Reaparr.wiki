Technical Documentation


##Front-end

**Possible Problems:**

Weird warnings appear when running 'npm dev' such as `export 'PlexAccountDTO' was not found in '@dto/mainApi'`

Add `import type { PlexAccountDTO } from '@dto/mainApi';` - [Source](
https://medium.com/javascript-in-plain-english/leveraging-type-only-imports-and-exports-with-typescript-3-8-5c1be8bd17fb)