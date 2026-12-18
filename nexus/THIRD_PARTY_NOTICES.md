# Third-party notices

## Lucide icons

`apps/web/src/shared/icons.tsx` copies icon geometry from
[Lucide](https://lucide.dev). No Lucide package is installed.

ISC License

Copyright (c) for portions of Lucide are held by Cole Bemis 2013-2022 as part of
Feather (MIT). All other copyright (c) for Lucide are held by Lucide Contributors 2022.

Permission to use, copy, modify, and/or distribute this software for any purpose
with or without fee is hereby granted, provided that the above copyright notice
and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND
FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS
OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF
THIS SOFTWARE.

### Feather portions

The MIT License (MIT)

Copyright (c) 2013-2023 Cole Bemis

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Container images

PHINs Nexus is proprietary (see `LICENSE`). The published images include the
components below under their own licences. Where a component ships its licence
text, the image keeps it at the path shown.

### Core image (`phins-nexus-server:0.1.0`)

| Component                                                             | Licence        | Licence text in the image                               |
| --------------------------------------------------------------------- | -------------- | ------------------------------------------------------- |
| Node.js 24.22.1                                                       | MIT and others | `/usr/local/share/doc/node/LICENSE`                     |
| Debian 12 (bookworm) slim base                                        | various        | `/usr/share/doc/*/copyright`                            |
| jose 6.2.13                                                           | MIT            | `/app/node_modules/jose/LICENSE.md`                     |
| smol-toml 1.9.1                                                       | BSD-3-Clause   | `/app/node_modules/smol-toml/LICENSE`                   |
| saxes 6.0.0                                                           | ISC            | below                                                   |
| xmlchars 2.2.0                                                        | MIT            | `/app/node_modules/saxes/node_modules/xmlchars/LICENSE` |
| TypeScript 6.0.3                                                      | Apache-2.0     | `/app/node_modules/typescript/LICENSE.txt`              |
| React, React DOM 19.3.1, scheduler 0.28.0 (Console bundle)            | MIT            | below                                                   |
| openid-client 6.8.8, oauth4webapi 3.8.8, jose 6.2.13 (Console bundle) | MIT            | below                                                   |

#### MIT License — Console bundle

Copyright (c) Meta Platforms, Inc. and affiliates (React, React DOM, scheduler).
Copyright (c) 2016 Filip Skokan (openid-client). Copyright (c) 2022 Filip Skokan
(oauth4webapi). Copyright (c) 2018 Filip Skokan (jose).

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

#### ISC License — saxes

saxes is by Louis-Dominique Dubeau and contributors, derived from sax by
Isaac Z. Schlueter and contributors. Its package declares the ISC licence but
ships no licence file.

Permission to use, copy, modify, and/or distribute this software for any purpose
with or without fee is hereby granted, provided that the above copyright notice
and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND
FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS
OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF
THIS SOFTWARE.

### Media image (`phins-nexus-server:0.1.0-media`)

The media image adds these programs. Nexus runs them as separate processes; it
does not link to them.

| Component                                                             | Licence                             | Licence text in the image                        |
| --------------------------------------------------------------------- | ----------------------------------- | ------------------------------------------------ |
| whisper.cpp `whisper-cli`, commit `d1be6fde` (as `nexus-whisper-cli`) | MIT                                 | `/usr/local/share/doc/nexus-whisper-cli/LICENSE` |
| Poppler utilities                                                     | GPL-2.0 or GPL-3.0                  | `/usr/share/doc/poppler-utils/copyright`         |
| Tesseract OCR with English and Vietnamese data                        | Apache-2.0                          | `/usr/share/doc/tesseract-ocr/copyright`         |
| FFmpeg 5.1 (Debian build)                                             | GPL-2.0-or-later, LGPL-2.1-or-later | `/usr/share/doc/ffmpeg/copyright`                |
| Python 3.11                                                           | PSF-2.0                             | `/usr/share/doc/python3/copyright`               |

These are unmodified Debian 12 packages. Their complete corresponding source is
available from the Debian archive (<https://sources.debian.org/>,
<https://snapshot.debian.org/>). PHINs will also provide it on request for three
years after each image is published.

No speech model is included. Operators supply their own model under its licence.

## npm package `@phins/nexus-mcp`

The package bundles the PHINs Nexus SDK and these components, each with its
licence text in `node_modules/<name>/LICENSE`:

| Component                          | Licence    |
| ---------------------------------- | ---------- |
| @modelcontextprotocol/server 2.5.0 | Apache-2.0 |
| @modelcontextprotocol/core 2.5.0   | Apache-2.0 |
| @opentelemetry/api 1.9.1           | Apache-2.0 |
| zod 4.6.7                          | MIT        |
